# Research: sources/linux/net/sched/Kconfig

## Purpose
This Kconfig file defines Linux traffic-control scheduler, classifier, ematch, action, and default-qdisc configuration options. It controls which net/sched modules and built-ins are available.

## Important APIs/Data Structures
- `menuconfig NET_SCHED` gates QoS/fair-queueing support and selects `NET_SCH_FIFO`.
- Scheduler symbols include HTB, HFSC, PRIO, MULTIQ, RED, NETEM, TAPRIO, FQ, CAKE, PIE, ingress/clsact, BPF qdisc, and others.
- Classifier symbols include `NET_CLS_*`, `NET_EMATCH*`, and `NET_CLS_ACT`.
- Action symbols include `NET_ACT_GACT`, `NET_ACT_BPF`, `NET_ACT_CONNMARK`, `NET_ACT_CSUM`, `NET_ACT_CT`, `NET_ACT_CTINFO`, `NET_ACT_GATE`, and `NET_ACT_IFE`.
- `NET_SCH_DEFAULT` selects the default queuing discipline string.

## Control Flow
Kconfig control flow is dependency resolution: enabling `NET_SCHED` reveals scheduler/classification/action menus; individual options add dependencies or `select` related infrastructure. Default qdisc selection is a choice block that maps selected options to `DEFAULT_NET_SCH`.

## Dependencies
The file expresses dependencies on networking, BPF, netfilter/conntrack, INET, CGROUPS, CAN, TEXTSEARCH, SKB extensions, and helper symbols such as `NET_XGRESS`, `NF_FLOW_TABLE`, and `NET_IFE`.

## Integration Points
`sources/linux/net/sched/Makefile` consumes these symbols to compile the corresponding objects. Userspace integration is primarily through iproute2 `tc` features enabled by these kernel options.

## Risks
Missing dependencies can expose options that fail to build or produce unusable runtime actions. Incorrect `select` usage can force unexpected subsystems into configurations. Help text and module names must stay aligned with Makefile object names.

## Test/Build Signals
Build matrix signals include allmodconfig, allyesconfig, and focused configs for action modules in this work item. Kconfig validation should verify dependency prompts, module names, and `DEFAULT_NET_SCH` outputs.
