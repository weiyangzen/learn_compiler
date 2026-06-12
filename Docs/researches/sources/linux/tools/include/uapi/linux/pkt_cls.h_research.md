# Research: sources/linux/tools/include/uapi/linux/pkt_cls.h

## Purpose
This header defines traffic-control classifier and action UAPI constants for netlink messages used by `tc` and networking tools to classify packets and attach actions.

## Important APIs/Data Structures
Core action definitions include `TCA_ACT_*`, `TC_ACT_*`, extended actions such as `TC_ACT_JUMP` and `TC_ACT_GOTO_CHAIN`, and `struct tc_police`. Classifier sections define U32 selectors (`struct tc_u32_sel`, `struct tc_u32_key`), route4/fw/flow/basic/cgroup/BPF classifier attributes, flower match keys, Geneve option nesting, matchall attributes, and ematch tree structures (`struct tcf_ematch_tree_hdr`, `struct tcf_ematch_hdr`).

## Control Flow
There is no executable flow. Netlink clients construct nested attributes described here; kernel classifiers parse them and return action codes that control packet processing, reclassification, redirect, drop, or hardware trap behavior.

## Dependencies
It depends on `<linux/types.h>` for fixed-width and endian-qualified types and `<linux/pkt_sched.h>` for shared rate specifications used by policing.

## Integration Points
It integrates with `rtnetlink.h` traffic-control messages (`RTM_NEWTFILTER`, `RTM_NEWACTION`) and scheduler definitions in `pkt_sched.h`. It is a primary ABI contract for iproute2 `tc`, BPF classifier setup, flower offload, and driver hardware offload reporting.

## Risks
Attribute numbering is ABI-stable and must remain append-only. Flexible-array members require careful length validation. Hardware offload flags can diverge from software behavior if tools misinterpret `SKIP_HW`, `SKIP_SW`, `IN_HW`, and `NOT_IN_HW`.

## Test/Build Signals
Build signals come from compiling tc-related userspace tools. Runtime signals include `tc filter/action` netlink round trips, dump parsing, flower/BPF offload reporting, and rejection of malformed nested attributes.
