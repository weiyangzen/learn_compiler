# Research: sources/linux/drivers/net/ethernet/microchip/sparx5/sparx5_tc.c

## Purpose
Dispatches Linux TC setup operations for Sparx5 netdevs. It connects clsact block callbacks to matchall/flower handlers and qdisc offloads to QoS scheduler helpers.

## Important APIs/Data Structures
The exported local API is `sparx5_port_setup_tc()`, installed as `.ndo_setup_tc`. It uses a static `sparx5_block_cb_list`, TC setup types, flow block callbacks, and qdisc offload structures for mqprio, TBF, and ETS.

## Control Flow
`sparx5_port_setup_tc()` switches on setup type. Block setup chooses ingress or egress callback based on binder type and registers it through `flow_block_cb_setup_simple()`. Block callbacks dispatch `TC_SETUP_CLSMATCHALL` to `sparx5_tc_matchall()` and `TC_SETUP_CLSFLOWER` to `sparx5_tc_flower()`. Qdisc setup maps mqprio to netdev TC queue setup, TBF to root or queue scheduler element shaping, and ETS to root-port DWRR configuration with validation.

## Dependencies
Depends on `net/pkt_cls.h`, `net/pkt_sched.h`, `sparx5_tc.h`, `sparx5_main.h`, and `sparx5_qos.h`.

## Integration Points
Called from `sparx5_netdev.c` through netdev ops. Delegates classifier work to `sparx5_tc_matchall.c` and `sparx5_tc_flower.c`; delegates qdisc work to `sparx5_qos.c`.

## Risks
Only clsact ingress/egress binders are supported. TBF parent decoding assumes root means layer 2 port SE and non-root maps `TC_H_MIN(parent) - 1` to a queue. ETS supports only root, eight bands, reverse priority map, and nonzero weights for DWRR bands.

## Test/Build Signals
Runtime tests include installing ingress/egress flower and matchall filters, mqprio with exactly `SPX5_PRIOS` classes, TBF at root and queue parents, and ETS with supported band maps. Unsupported cases should return `-EOPNOTSUPP` or `-EINVAL`.
