# Research: sources/linux/include/uapi/linux/pkt_sched.h

## Purpose
Defines the userspace netlink ABI for Linux traffic-control queue disciplines, class parameters, rate specifications, and qdisc statistics.

## Important APIs/Data Structures
Core structures include `tc_stats`, `tc_estimator`, handle macros `TC_H_*`, `tc_ratespec`, `tc_sizespec`, and qdisc-specific option/stat structs for FIFO, prio, multiq, plug, TBF, SFQ, RED, GRED, CHOKE, HTB, HFSC, netem, DRR, MQPRIO, SFB, QFQ, CODEL, FQ_CODEL, FQ, HHF, PIE, CBS, ETF, TAPRIO, CAKE, and other schedulers.

Source inventory: 0 struct declarations, 0 named or anonymous enum declarations, 0 macro definitions, and 0 ioctl-style command encodings. Representative structs: `tc_stats`, `tc_estimator`, `tc_ratespec`, `tc_sizespec`, `tc_fifo_qopt`, `tc_skbprio_qopt`, `tc_prio_qopt`, `tc_multiq_qopt`, `tc_plug_qopt`, `tc_tbf_qopt`, `tc_sfq_qopt`, `tc_sfqred_stats`. Representative enums: `tc_link_layer`, `tc_dualpi2_drop_overload`, `tc_dualpi2_drop_early`, `tc_dualpi2_ecn_mask`, `tc_dualpi2_split_gso`. Representative macros: `_UAPI__LINUX_PKT_SCHED_H`, `TC_PRIO_BESTEFFORT`, `TC_PRIO_FILLER`, `TC_PRIO_BULK`, `TC_PRIO_INTERACTIVE_BULK`, `TC_PRIO_INTERACTIVE`, `TC_PRIO_CONTROL`, `TC_PRIO_MAX`, `TC_H_MAJ_MASK`, `TC_H_MIN_MASK`, `TC_H_MAJ`, `TC_H_MIN`, `TC_H_MAKE`, `TC_H_UNSPEC`, `TC_H_ROOT`, `TC_H_INGRESS`.

## Control Flow
Userspace sends qdisc/class options through rtnetlink; the selected qdisc parses its `TCA_*` attribute family, computes rate tables or queue parameters, and later reports generic and private statistics using these structures.

## Dependencies
Includes `linux/const.h` and `linux/types.h`; several structures also depend on fixed-width integer layout and on handle conventions shared with classifiers. Direct includes: `linux/const.h`, `linux/types.h`. Include guard: `_UAPI__LINUX_PKT_SCHED_H`.

## Integration Points
Used by iproute2 `tc qdisc` and `tc class`, rtnetlink, qdisc implementations, network namespace setup, and drivers implementing mqprio/taprio/CBS/ETF style hardware scheduling.

## Risks
This is a dense ABI surface. Enum numbering, struct padding, rate units, handle major/minor encoding, and scheduler-specific option semantics must remain compatible with old iproute2 and with drivers that offload qdisc configuration.

## Test/Build Signals
Build signals include UAPI install and iproute2 compile coverage. Runtime signals include qdisc add/change/dump tests, netlink round-trip checks for each `TCA_*_MAX` family, and packet scheduler selftests for stats and offload behavior.
