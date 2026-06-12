# Research: sources/linux/net/netfilter/ipvs/Makefile

## Purpose
This Makefile maps IPVS Kconfig selections to kernel objects. It builds the core `ip_vs` aggregate module/object, optional protocol handlers, optional netfilter conntrack integration, scheduler modules, application helpers, and persistence engines.

## Important APIs/Data Structures
`ip_vs_proto-objs-y` accumulates protocol handler objects according to `CONFIG_IP_VS_PROTO_TCP`, `UDP`, `AH_ESP`, and `SCTP`. `ip_vs-extra_objs-y` adds `ip_vs_nfct.o` when `CONFIG_IP_VS_NFCT` is enabled. `ip_vs-objs` defines the core linked object list: connection, core, control, scheduler, transmit, app, sync, estimator, protocol, persistence engine, selected protocol objects, and extras. `obj-$(CONFIG_...)` lines map schedulers/helpers to modules.

## Control Flow
Kbuild expands config-conditioned object variables, links selected objects into `ip_vs.o` when `CONFIG_IP_VS` is enabled, and builds each scheduler/helper/persistence engine as its own object according to its config symbol.

## Dependencies
The Makefile depends directly on the symbols defined in the adjacent IPVS Kconfig and on the named source files existing in the same directory.

## Integration Points
It is the build bridge between Kconfig and source. `ip_vs_conn.o` and `ip_vs_app.o` are always part of the core IPVS object when IPVS is built; scheduler files such as `ip_vs_rr.o` and helper files such as `ip_vs_ftp.o` are independently selected.

## Risks
Adding a new scheduler, protocol, helper, or core file requires updating both Kconfig and this Makefile. Missing an object in `ip_vs-objs` can produce unresolved references; adding a protocol object without its config guard can break minimal builds.

## Test/Build Signals
Build signals include `make M=net/netfilter/ipvs`, allmodconfig, tiny configs with only IPVS core, and configs enabling each scheduler/helper. Link failures are the primary indicator of stale object lists.
