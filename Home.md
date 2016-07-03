Welcome to the xiecheng_user_lost_prob wiki!
## ## 赛题背景：
携程作为中国领先的综合性旅行服务公司，每天向超过2.5亿会员提供全方位的旅行服务，在这海量的网站访问量中，我们可分析用户的行为数据来挖掘潜在的信息资源。其中，客户流失率是考量业务成绩的一个非常关键的指标。此次竞赛的目的是为了深入了解用户画像及行为偏好，找到最优算法，挖掘出影响用户流失的关键因素，从而更好地完善产品设计、提升用户体验！
## ## 赛题介绍：
请分析影响客户流失的关键因素，并通过算法预测客户访问的转化结果。
## ## 数据说明：
下载赛题前需先完成报名及实名认证。
本次比赛提供2个数据集，分别为训练集userlostprob_train.txt和测试集userlostprob_test.txt。训练集为2016.05.15-2016.05.21期间一周的访问数据，测试集为2016.05.22-2016.05.28期间一周的访问数据。字段解释如下，测试集不提供目标变量label，需选手自行预测。备注：为保护客户隐私，不提供uid等信息。此外，我们提供的数据经过了脱敏，和实际商品的订单量、浏览量、转化率等有一些差距，但是不会影响这个问题的可解性。 

|	字段	|	解释	|
|	-------------	|	:-------------:|	-----:|
|	sampleid	|	样本id	|
|	label	|	目标变量	|
|	d	|	访问日期	|
|	arrival	|	入住日期	|
|	iforderpv_24h	|	24小时内是否访问订单填写页	|
|	decisionhabit_user	|	决策习惯：以用户为单位观察决策习惯	|
|	historyvisit_7ordernum	|	近7天用户历史订单数	|
|	historyvisit_totalordernum	|	近1年用户历史订单数	|
|	hotelcr	|	当前酒店历史cr	|
|	ordercanceledprecent	|	用户一年内取消订单率	|
|	landhalfhours	|	24小时内登陆时长	|
|	ordercanncelednum	|	用户一年内取消订单数	|
|	commentnums	|	当前酒店点评数	|
|	starprefer	|	星级偏好	|
|	novoters	|	当前酒店评分人数	|
|	consuming_capacity	|	消费能力指数	|
|	historyvisit_avghotelnum	|	近3个月用户历史日均访问酒店数	|
|	cancelrate	|	当前酒店历史取消率	|
|	historyvisit_visit_detailpagenum	|	7天内访问酒店详情页数	|
|	delta_price1	|	用户偏好价格-24小时浏览最多酒店价格	|
|	price_sensitive	|	价格敏感指数	|
|	hoteluv	|	当前酒店历史uv	|
|	businessrate_pre	|	24小时历史浏览次数最多酒店商务属性指数	|
|	ordernum_oneyear	|	用户年订单数	|
|	cr_pre	|	24小时历史浏览次数最多酒店历史cr	|
|	avgprice	|	平均价格	|
|	lowestprice	|	当前酒店可定最低价	|
|	firstorder_bu	|	首单bu	|
|	customereval_pre2	|	24小时历史浏览酒店客户评分均值	|
|	delta_price2	|	用户偏好价格-24小时浏览酒店平均价格	|
|	commentnums_pre	|	24小时历史浏览次数最多酒店点评数	|
|	customer_value_profit	|	客户价值_近1年	|
|	commentnums_pre2	|	24小时历史浏览酒店点评数均值	|
|	cancelrate_pre	|	24小时内已访问次数最多酒店历史取消率	|
|	novoters_pre2	|	24小时历史浏览酒店评分人数均值	|
|	novoters_pre	|	24小时历史浏览次数最多酒店评分人数	|
|	ctrip_profits	|	客户价值	|
|	deltaprice_pre2_t1	|	24小时内已访问酒店价格与对手价差均值，t+1	|
|	lowestprice_pre	|	24小时内已访问次数最多酒店可订最低价	|
|	uv_pre	|	24小时历史浏览次数最多酒店历史uv	|
|	uv_pre2	|	24小时历史浏览酒店历史uv均值	|
|	lowestprice_pre2	|	24小时内已访问酒店可订最低价均值	|
|	lasthtlordergap	|	一年内距离上次下单时长	|
|	businessrate_pre2	|	24小时内已访问酒店商务属性指数均值	|
|	cityuvs	|	昨日访问当前城市同入住日期的app uv数字	|
|	cityorders	|	昨日提交当前城市同入住日期的app订单数	|
|	lastpvgap	|	一年内距上次访问时长	|
|	cr	|	用户转化率	|
|	sid	|	会话id，sid=1可认为是新访	|
|	visitnum_oneyear	|	年访问次数	|
|	h	|	访问时间点	|


## ## 评估标准：
本次大赛成绩系统测评采用经典的精确度(precision)、召回率(recall)评估指标。预测的目标样本为流失样本(即label=0)。准确率：（预测为流失且实际发生流失的样本数量）/（预测为流失的样本数量）；召回率：（预测为流失且实际发生流失的样本数量）/（实际流失的样本数量）。评分指标为97%准确率下的召回率。最终解释权归大赛组委会。
## ## 交稿说明：
请提供每个样本的预测结果（每个样本的流失概率值，0-1之间），格式要求为UTF-8编码格式的txt文件，命名规则为prediction_playername_date，date要求为yyyymmdd形式，例如20160620。top3名选手后续需提供实现代码及说明PPT，要求代码为python/R/Java/C格式。

