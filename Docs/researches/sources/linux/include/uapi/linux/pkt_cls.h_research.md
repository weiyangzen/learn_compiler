# Research: sources/linux/include/uapi/linux/pkt_cls.h

## Purpose
Defines the userspace netlink ABI for traffic-control classifiers and actions.

## Important APIs/Data Structures
Important contracts include action attributes (`TCA_ACT_*`), action result codes (`TC_ACT_*`), police options, U32 selector structs, route/fw/flow/basic/cgroup/BPF attributes, flower match attributes, and tunnel metadata option enums. `struct tc_police`, `struct tcf_t`, `struct tc_u32_sel`, and the many `TCA_*_MAX` constants anchor netlink parsing.

Source inventory: 0 struct declarations, 0 named or anonymous enum declarations, 0 macro definitions, and 0 ioctl-style command encodings. Representative structs: `tc_police`, `tcf_t`, `tc_cnt`, `tc_u32_key`, `tc_u32_sel`, `tc_u32_mark`, `tc_u32_pcnt`, `tc_basic_pcnt`, `tc_matchall_pcnt`, `tcf_ematch_tree_hdr`, `tcf_ematch_hdr`. Representative enums: `tca_id`. Representative macros: `_UAPI__LINUX_PKT_CLS_H`, `TC_COOKIE_MAX_SIZE`, `TCA_ACT_FLAGS_NO_PERCPU_STATS`, `TCA_ACT_FLAGS_SKIP_HW`, `TCA_ACT_FLAGS_SKIP_SW`, `TCA_ACT_HW_STATS_IMMEDIATE`, `TCA_ACT_HW_STATS_DELAYED`, `TCA_ACT_MAX`, `TCA_OLD_COMPAT`, `TCA_ACT_MAX_PRIO`, `TCA_ACT_BIND`, `TCA_ACT_NOBIND`, `TCA_ACT_UNBIND`, `TCA_ACT_NOUNBIND`, `TCA_ACT_REPLACE`, `TCA_ACT_NOREPLACE`.

## Control Flow
`tc` and other rtnetlink clients encode classifier/action kind, options, flags, cookies, and match keys as nested attributes; kernel classifiers parse the matching enum family, install filters, then return action codes such as OK, SHOT, REDIRECT, TRAP, JUMP, or GOTO_CHAIN during packet classification.

## Dependencies
Includes `linux/types.h` and `linux/pkt_sched.h`, so it shares rate and qdisc structures with scheduler configuration. Direct includes: `linux/types.h`, `linux/pkt_sched.h`. Include guard: `_UAPI__LINUX_PKT_CLS_H`.

## Integration Points
Integrated with rtnetlink traffic-control commands, iproute2 `tc`, kernel classifier modules, action modules, switchdev and hardware offload paths, BPF classifiers, and flower tunnel matching.

## Risks
Numeric attribute stability is critical because netlink payloads are position-coded. Offload flags (`SKIP_HW`, `SKIP_SW`, `IN_HW`, `NOT_IN_HW`) can produce divergent software/hardware behavior, and flexible arrays such as U32 keys require strict length validation.

## Test/Build Signals
Useful signals are UAPI header selftests, iproute2 build compatibility, netlink policy tests for every classifier family, flower/BPF/U32 installation tests, and hardware-offload tests that verify flag reporting.
