# Research: sources/linux/include/net/pkt_sched.h

## Purpose
Declares core packet scheduler APIs, qdisc registration/lookup/watchdog helpers, packet scheduling time conversions, default FIFO qdiscs, and qdisc offload structures.

## Important APIs/Data Structures
`struct qdisc_walker`, `qdisc_priv`, `psched_time_t` conversions, `struct qdisc_watchdog`, qdisc register/default/hash/lookup APIs, rate table APIs, `qdisc_run`, `tc_taprio_qopt_offload`, and stats helpers.

Source inventory: 20 structs, 3 enums, 0 callback typedefs, 10 macros, and 34 function declarations or inline helpers. Representative structs: `qdisc_walker`, `Qdisc`, `qdisc_watchdog`, `hrtimer`, `netlink_ext_ack`, `qdisc_rate_table`, `nlattr`, `net_device`, plus 12 more. Representative enums: `tc_setup_type`, `tc_taprio_qopt_cmd`. Representative macros: `DEFAULT_TX_QUEUE_LEN`, `STAB_SIZE_LOG_MAX`, `qdisc_priv`, `PSCHED_SHIFT`, `PSCHED_TICKS2NS`, `PSCHED_NS2TICKS`, `PSCHED_TICKS_PER_SEC`, `PSCHED_PASTPERFECT`, `NET_SCH_ALIAS_PREFIX`, `MODULE_ALIAS_NET_SCH`. Representative functions/helpers: `psched_get_time`, `PSCHED_NS2TICKS`, `qdisc_watchdog_init_clockid`, `qdisc_watchdog_init`, `qdisc_watchdog_schedule_range_ns`, `qdisc_watchdog_schedule_ns`, `qdisc_watchdog_schedule`, `qdisc_watchdog_cancel`, `fifo_set_limit`, `fifo_create_dflt`, plus 24 more.

## Control Flow
Qdiscs register ops, are looked up by handle, enqueue/dequeue packets, schedule watchdog timers for future transmit eligibility, run through `__qdisc_run`, and optionally pass offload descriptions to drivers.

## Dependencies
The header includes `<linux/jiffies.h>`, `<linux/ktime.h>`, `<linux/if_vlan.h>`, `<linux/netdevice.h>`, `<net/sch_generic.h>`, `<net/net_namespace.h>`, `<uapi/linux/pkt_sched.h>`. Its include guard is `__NET_PKT_SCHED_H`. Conditional build behavior is present through `CONFIG_`, `IS_ENABLED`, `#if `.

## Integration Points
Foundation for traffic-control qdiscs, netdevice TX scheduling, taprio/ETF/CBS/mqprio offloads, rtnetlink TCA policy, and qdisc stats dumping.

## Risks
Time conversion shifts, watchdog clock IDs, qdisc lock class handling, and offload struct lifetime are correctness and performance sensitive.

## Test/Build Signals
Useful signals are successful compilation of translation units that include `sources/linux/include/net/pkt_sched.h`, sparse or compiler warnings around the inline helpers and packed structures, and subsystem-specific build coverage for any config-gated branches. For ABI-style headers, additional confidence comes from netlink, packet-format, or driver tests that exercise the declared constants and structures without changing their numeric values or layout.
