# Research: sources/linux/net/appletalk/Makefile

## Purpose
`net/appletalk/Makefile` defines how the AppleTalk protocol module is assembled.

## Important APIs and Data Structures
The file builds `appletalk.o` from a composite object list. `appletalk-y` always includes `aarp.o` and `ddp.o`. `appletalk-$(CONFIG_PROC_FS)` adds `atalk_proc.o`, and `appletalk-$(CONFIG_SYSCTL)` adds `sysctl_net_atalk.o`.

## Control Flow
`obj-$(CONFIG_ATALK) += appletalk.o` places the composite object into the build when AppleTalk is selected. Kbuild then expands optional components based on procfs and sysctl configuration.

## Dependencies
The file depends on `CONFIG_ATALK`, `CONFIG_PROC_FS`, and `CONFIG_SYSCTL`. It also relies on source-level dependencies on LLC/SNAP and socket infrastructure.

## Integration Points
This Makefile ties the protocol core (`ddp.c`) and address resolution (`aarp.c`) into one module, while optional proc and sysctl support link into the same module so init/exit calls in `ddp.c` can reference them.

## Risks
The source code calls `atalk_proc_init()` and `atalk_register_sysctl()` conditionally only through compilation guards in headers and object inclusion expectations. Optional object mismatches would surface as link errors or missing runtime files.

## Test and Build Signals
Expected build signals are `appletalk.o` containing `aarp.o` and `ddp.o`, plus `/proc/net/atalk/*` support when procfs is enabled and `/proc/sys/net/appletalk/*` when sysctl is enabled.
