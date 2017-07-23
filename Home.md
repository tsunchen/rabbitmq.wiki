Welcome to the rabbitmq wiki!

[2017-06-22]:
ampq实验目的达成：
1. send VS receive 一对一传送与接受；
2. task_feeder VS task_digester 一传输对多员接受，接受员平分任务，如果一名接受员挂了，其他活的接受员分担任务；
3. fanout_send VS fanout_receive 一传输对多员接受，接受员同时接受相同任务；
4. emit_log_direct VS catch_log_direct 传输员根据情况分派相应的接受员；