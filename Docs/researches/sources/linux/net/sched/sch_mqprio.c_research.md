# Research: sources/linux/net/sched/sch_mqprio.c

## Purpose

`sch_mqprio.c` implements the classful multiqueue priority qdisc. It maps packet priorities to traffic classes and traffic classes to TX queue ranges, supports hardware offload and queue preemption configuration, and exposes both hardware traffic-class and per-TX-queue classes.

## Important APIs/Data Structures

- `struct mqprio_sched` stores child qdiscs, mode, shaper, hardware offload state, option flags, min/max rates, and frame-preemption values.
- Netlink policies parse `TCA_MQPRIO_MODE`, `TCA_MQPRIO_SHAPER`, min/max rate nests, and `TCA_MQPRIO_TC_ENTRY` frame-preemption entries.
- Core callbacks are `mqprio_init()`, `mqprio_attach()`, `mqprio_destroy()`, `mqprio_dump()`, `mqprio_graft()`, and class stats/dump/walk helpers.
- Shared validation and reconstruction functions come from `sch_mqprio_lib.c`.

## Control Flow

Initialization requires root placement and a multiqueue device, validates `struct tc_mqprio_qopt`, parses extended netlink attributes in hardware mode, preallocates one default qdisc per TX queue, and then either enables hardware offload or applies software traffic-class queue mappings with `netdev_set_num_tc()` and `netdev_set_tc_queue()`. Priority-to-TC mappings are always installed on the device.

Offload setup packages qopt, optional mode/shaper/rate flags, and preemptible TC bits, then calls `ndo_setup_tc(TC_SETUP_QDISC_MQPRIO, ...)`. Destroy disables hardware offload when active or clears software traffic classes.

Class operations distinguish queue classes below `TC_H_MIN_PRIORITY` from synthetic hardware traffic-class nodes at and above that value. Stats for a hardware TC aggregate all qdiscs in that TC queue range; stats for a queue class report that individual queue's qdisc.

## Dependencies

- Shared mqprio helpers in `sch_mqprio_lib.h`.
- Multiqueue netdevice traffic-class APIs: `netdev_set_num_tc()`, `netdev_set_tc_queue()`, `netdev_set_prio_tc_map()`, `netdev_get_num_tc()`, and `netdev_txq_to_tc()`.
- Hardware offload via `ndo_setup_tc(TC_SETUP_QDISC_MQPRIO, ...)` and `qdisc_offload_query_caps()`.
- Frame preemption capability via `ethtool_dev_mm_supported()`.
- Reuses `mq_change_real_num_tx` in qdisc ops.

## Integration Points

- Registers qdisc id `mqprio`.
- Integrates with userspace `tc mqprio` options including hardware offload, DCB/channel modes, bandwidth-rate shaper rates, and per-TC express/preemptible frame-preemption settings.
- Grafts child qdiscs directly onto device TX queues, similar to `mq`.
- Reports reconstructed qopt from current netdevice traffic-class state.

## Risks

- Extended attributes are accepted only when `qopt->hw` is set; userspace must not send rate or frame-preemption nests for software-only mode.
- Hardware drivers may override queue counts or reject mode/shaper/rate combinations, so extack handling is important.
- TC class ids use two regions with different meanings; walkers and stats must keep queue and hardware-TC classes distinct.
- The listed snapshot contains duplicated `mqprio_parse_tc_entry()` and duplicated `nla_put_failure:` labels in local code, which are build risks for this corpus copy.
- Preemptible traffic classes require MAC Merge support; accepting them without `ethtool_dev_mm_supported()` would misconfigure the device.

## Test/Build Signals

- Build should link against `sch_mqprio_lib.c` and scheduler multiqueue helpers.
- Software-mode tests can configure priority-to-TC and queue ranges and verify `tc class show` queue/TC hierarchy.
- Hardware-mode tests need a driver implementing `TC_SETUP_QDISC_MQPRIO`; extack should explain unsupported offload or preemption.
- Dump tests should confirm mode, shaper, min/max rates, frame-preemption entries, and reconstructed qopt.
