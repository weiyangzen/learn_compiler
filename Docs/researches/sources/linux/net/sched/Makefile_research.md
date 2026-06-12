# Research: sources/linux/net/sched/Makefile

## Purpose
This Makefile maps traffic-control Kconfig symbols to net/sched object files. It is the build wiring for qdiscs, classifiers, ematches, and actions.

## Important APIs/Data Structures
- Always-built objects are `sch_generic.o` and `sch_mq.o`.
- `obj-$(CONFIG_NET_CLS_ACT) += act_api.o` enables the common action framework.
- Action object mappings include `act_gact.o`, `act_bpf.o`, `act_connmark.o`, `act_csum.o`, `act_ct.o`, `act_ctinfo.o`, `act_gate.o`, and `act_ife.o`.
- IFE metadata helpers are separately gated by `CONFIG_NET_IFE_SKBMARK`, `CONFIG_NET_IFE_SKBPRIO`, and `CONFIG_NET_IFE_SKBTCINDEX`.

## Control Flow
Kernel build logic evaluates each `obj-$(CONFIG_...)` assignment. Built-in `y` compiles into net/sched, module `m` produces modules, and unset symbols omit objects. Some base scheduler objects compile independently of `NET_SCHED`; most feature objects follow the Kconfig gates.

## Dependencies
Dependencies are indirect through Kconfig. This file assumes symbols are already valid and only performs object inclusion.

## Integration Points
It connects Kconfig selections to the source files in this work item. Module aliases and `module_init()` definitions inside the action files become reachable only when this Makefile includes the matching object.

## Risks
Mismatched symbol/object names silently omit features or compile the wrong code. Shared dependencies, such as `act_api.o` for all actions, must remain present when action modules are enabled.

## Test/Build Signals
Build signals include verifying that each enabled `CONFIG_NET_ACT_*` produces the expected object/module and that disabled options omit it. `make M=net/sched`-style builds are useful for action-only changes.
