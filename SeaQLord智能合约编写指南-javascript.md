# SeaQLord智能合约编写指南
适用版本: v1.6.x  
适用语言: javascript ES4
### require依赖项
- 基本格式为[{"asset":"belewCoin","storage":"storage","address":"address"},{"asset":"belewCoin","storage":"storage2","address":"address2"},...]  
- asset项可不填或填空字符串，自动补充为tx当前操作的asset
- storage项**必填**，名称只能由数字及字母组成，特殊项为"_totalSupply": 返回asset当前总发行量，"balance_all": 返回asset所有持币地址及余额（用于生息），"balance_from"：from地址asset余额，"balance_to"：to地址asset余额
- address项可不填或填空字符串，将自动补充为“0x0”地址，指访问asset存储空间（1.4兼容），若填地址则访问asset-address空间的k-v存储，填“from”将自动解析为from地址，填“to”将自动解析为to地址，填”all“将返回全部地址的k-v对
- 自动依赖当前asset的balance_from,balance_to,_totalSupply
- **注意：**在storage中填的balance_all,balance_from,balance_to是保留字段，可以实现读取账户余额，但单写balance将被解析为k-v空间中balance键，**不建议使用k-v空间中balance键**

### payload规则

payload是依据require生成的传入svm虚拟机的依赖项，基本格式为{'tx':{'from':'0x0','to':...},'info':{'asset1':['item1'：'value1','item2':'value2'],'asset2':[]}}

- tx项是传入的tx，包括from, to, asset, amount, params, 其中params是一串**字符串**可以自定义传参，contract_method项代表引用的智能合约方法
- item项是解析后的键名，如访问asset存储空间（1.4兼容）则就是require中定义的键名，如访问asset-address存储空间则解析为键名_地址格式，其中地址为实际地址而非from,to。
- value即为读取到的键值，字符串格式，默认为空字符串
- 特殊情况：带有_all的读写如balance_all和stroge_all这样的格式的时候，value值为一个list,格式为[{'address':address,"value":value}]，在balance_all情况下是[{'address':address,"balance":value}]
- **balance是保留关键字（向前兼容性问题），不建议使用k-v空间中balance键**

### 智能合约

部署智能合约需要tx附加一个contract字段，含如下三个字段：type:py3或js，require:需要依赖的外部参数，格式为[{'asset':'asset','storage':'item'}], code：智能合约代码 

智能合约参考格式为
'''
function transfer(payload){
    return {'success':true,
    'block_transfer':true,
    'transfers':[{'from':payload['tx']['from'],
    'to': payload['tx']['to'],'amount': payload['info']['belewCoin']['_totalSupply']}], 
    'updates':[{'key':'test_flag','value': 'yibor!!'}] ,
    'tx_log':{'test':1},
    'new_tx':[{'from':payload['tx']['to'],'to': payload['tx']['from'], 'asset': 'test2', 'amount':100}]   
    };
    }
'''

其中Method与方法名对应

#### 默认依赖库

无

#### return值

- success: bool. **必填** True表示执行成功，如放回False可以在error字段填写错误说明
- error: string. 当success为Fasle时传入错误说明，存入tx的failure说明
- updates: list. 更新kv存储，list中每一个字典更新一个存储键值，key为键名（只能由字母数字组成），value为string键值，asset不填表示当前asset，address不填表示0x0(1.4中asset存储空间)
- tx_log: string或dict. 自定义输出，保存在块中的tx的contract项
- block_transfer: bool，默认False. 合约执行时**默认从from到to转移amount个asset**，因此只返回success: True时是缺省转账操作，当block_transfer置为True时将阻挡默认的transfer
- transfers: list. 每个对象发起一次转账（执行成功影响当前合约执行），需要from,to,asset,amount
- related：list. 每个对象更新一次关联方（即在按地址或asset查询相关tx时可以查询到），需要键type及target，type为address时target填写关联地址，type为asset时target填写关联asset
- newtx: list, 每个对象发起一次新的tx，from地址必须与当前from 相同，uuid会自动填充

