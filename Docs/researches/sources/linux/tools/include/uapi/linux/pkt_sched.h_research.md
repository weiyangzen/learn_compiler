# Research: sources/linux/tools/include/uapi/linux/pkt_sched.h

## Purpose
This header defines the traffic-control queueing discipline UAPI: qdisc handles, generic stats, rate specifications, and per-scheduler option/stat structures used over rtnetlink.

## Important APIs/Data Structures
Common definitions include `struct tc_stats`, `struct tc_estimator`, handle macros such as `TC_H_MAKE`, `TC_H_ROOT`, and `struct tc_ratespec`. Scheduler sections cover FIFO, skbprio, prio, multiq, plug, TBF, SFQ/SFQRED, RED/GRED/CHOKE, HTB, HFSC, netem, DRR, mqprio, SFB, QFQ, CoDel/FQ-CoDel, FQ, HHF, PIE, CBS, ETF, CAKE, and TAPRIO attributes and xstats.

## Control Flow
There is no code path in the header. User tools encode qdisc options as netlink attributes, the kernel validates them, applies scheduler-specific behavior, and later returns stats using the same ABI layouts.

## Dependencies
It includes `<linux/types.h>`. Some macros use `BIT()`-style constants from indirectly available kernel/UAPI helper context, so consumers generally include this as part of the Linux UAPI include tree.

## Integration Points
This file is paired with `rtnetlink.h` traffic-control message shells and with classifier/action definitions in `pkt_cls.h`. It is central to iproute2 `tc qdisc`, network emulation, traffic shaping, and time-aware scheduling tools.

## Risks
Many structs are wire formats; field widths, signedness, alignment, and enum numbering cannot be changed. Several schedulers have nested attributes and legacy 32-bit plus newer 64-bit rate fields, so tools must prefer explicit 64-bit attributes when present and preserve compatibility with older kernels.

## Test/Build Signals
Compile coverage comes from tc-capable tools. Runtime validation includes creating, changing, dumping, and deleting representative qdiscs, checking xstats decoding, and testing older-kernel rejection paths for newer attributes.
