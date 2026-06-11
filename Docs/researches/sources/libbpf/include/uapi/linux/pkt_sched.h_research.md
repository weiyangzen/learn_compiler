# Research: sources/libbpf/include/uapi/linux/pkt_sched.h

Source group: `group-004752-8a1abef71386`
Grouped report: `Docs/researches/groups/group-004752-8a1abef71386_research.md`

## `sources/libbpf/include/uapi/linux/pkt_sched.h`
Purpose: traffic-control scheduler/qdisc UAPI definitions, including generic handles, rate specs, queue stats, and configuration/xstats structs for many qdiscs.

Important symbols/configuration: handle macros `TC_H_*`, priorities `TC_PRIO_*`, `struct tc_stats`, `tc_estimator`, `tc_ratespec`, `tc_sizespec`, then per-qdisc schemas and enums for FIFO, prio, multiq, tbf, sfq, red, gred, choke, htb, hfsc, netem, drr, mqprio, sfb, qfq, codel, fq_codel, fq, hhf, pie, fq_pie, cbs, etf, cake, taprio, ets, and dualpi2.

Dependencies/integration: includes `<linux/const.h>` and `<linux/types.h>`. It is a base dependency of `pkt_cls.h` and of any userspace tc control-plane tooling.

Risks/study notes: units vary heavily across structs and are documented in comments, so consumers cannot safely infer them. This file is ABI catalog material rather than executable logic; focus on handle encoding, qdisc-specific attribute enums, and which structs are paired with which `TCA_*` attribute.
