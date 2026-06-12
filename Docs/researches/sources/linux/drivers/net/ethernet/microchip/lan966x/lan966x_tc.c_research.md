# Research: sources/linux/drivers/net/ethernet/microchip/lan966x/lan966x_tc.c

## Purpose

`lan966x_tc.c` is the central Traffic Control offload dispatcher for LAN966x netdevices. It routes qdisc setup requests to feature-specific scheduler helpers and registers clsact block callbacks for matchall and flower filters on ingress or egress.

## Important APIs/Data Structures

- `lan966x_tc_setup()` is the exported netdev TC setup entry point.
- `lan966x_tc_setup_qdisc_mqprio()`, `lan966x_tc_setup_qdisc_taprio()`, `lan966x_tc_setup_qdisc_tbf()`, `lan966x_tc_setup_qdisc_cbs()`, and `lan966x_tc_setup_qdisc_ets()` dispatch qdisc-specific requests.
- `lan966x_tc_setup_block()` binds clsact ingress/egress blocks to LAN966x callbacks.
- `lan966x_tc_block_cb_ingress()` and `lan966x_tc_block_cb_egress()` call the shared callback with an ingress boolean.
- `lan966x_tc_block_cb_list` is the global callback list used by `flow_block_cb_setup_simple()`.

## Control Flow

`lan966x_tc_setup()` obtains `struct lan966x_port` from `netdev_priv(dev)` and switches on `enum tc_setup_type`. Qdisc setup types are directly mapped to the corresponding helper file. Unsupported setup types return `-EOPNOTSUPP`.

MQPRIO sets `mqprio->qopt.hw = TC_MQPRIO_HW_OFFLOAD_TCS`, then adds or removes LAN966x MQPRIO state based on `num_tc`. TAPRIO, TBF, and ETS inspect their command enum and route replace/destroy operations. CBS uses the enable flag.

For clsact blocks, `lan966x_tc_setup_block()` accepts ingress and egress binder types only. Ingress also records `port->tc.ingress_shared_block = f->block_shared`. It then registers the selected callback with `flow_block_cb_setup_simple()`, passing the port as callback private data.

The block callback accepts two classifier setup types: `TC_SETUP_CLSMATCHALL` and `TC_SETUP_CLSFLOWER`. It dispatches to `lan966x_tc_matchall()` or `lan966x_tc_flower()` and rejects any other classifier.

## Dependencies

- Kernel packet classifier/scheduler APIs from `<net/pkt_cls.h>` and `<net/pkt_sched.h>`.
- LAN966x qdisc/filter helpers from other driver files: MQPRIO, TAPRIO, TBF, CBS, ETS, matchall, and flower.
- Port TC state in `struct lan966x_port`.

## Integration Points

- The netdev operations table for LAN966x uses `lan966x_tc_setup()` as its TC offload hook.
- Flower and matchall offloads integrate with VCAP, mirroring, policing, and goto-chain support through their own files.
- Scheduler qdisc offloads share QSYS scheduler resources and must be used in combinations supported by the hardware and upper TC stack.
- The ingress shared-block flag is consumed by other LAN966x TC/VCAP paths to understand block sharing constraints.

## Risks

- This file is intentionally permissive only where a helper exists; new TC setup types need explicit dispatch or they fail with `-EOPNOTSUPP`.
- Binding a shared block records only ingress sharing in this file; egress shared-block behavior must be validated elsewhere if added.
- Qdisc helper commands differ by enum naming and semantics. Dispatch mistakes can call add on destroy or vice versa.
- Multiple qdisc offloads can target overlapping scheduler elements; this dispatcher does not arbitrate conflicts beyond helper return values.

## Test/Build Signals

- Build signal: all referenced helper functions and TC setup enums must be available for the target kernel snapshot.
- TC smoke tests should cover `mqprio`, `taprio`, `tbf`, `cbs`, `ets`, clsact flower, and clsact matchall offload attach/detach.
- Negative tests should request unsupported binder types and unsupported classifier/qdisc commands and expect `-EOPNOTSUPP`.
- Runtime debug should confirm the intended helper is invoked for each `tc` command and that block callbacks are unregistered cleanly.
