# Research: sources/linux/net/llc/Makefile

## Purpose
This Makefile builds the Linux IEEE 802.2 LLC core and optional LLC type 2 socket/protocol implementation.

## Important APIs/data structures
`obj-$(CONFIG_LLC) += llc.o` builds the core from `llc_core.o`, `llc_input.o`, and `llc_output.o`. `obj-$(CONFIG_LLC2) += llc2.o` builds LLC2 from interface, connection state, SAP, PDU, socket, and station objects. Optional additions are `llc_proc.o` under `CONFIG_PROC_FS` and `sysctl_net_llc.o` under `CONFIG_SYSCTL`.

## Control flow
Kbuild emits the core LLC object when `CONFIG_LLC` is selected and emits the LLC2 composite when `CONFIG_LLC2` is selected. Optional proc and sysctl files are appended only when their global subsystems are enabled.

## Dependencies
Dependencies are defined by `net/llc/Kconfig` and optional procfs/sysctl configuration. The source list assumes all internal LLC2 state-machine and socket objects are linked together.

## Integration points
This file ties PF_LLC socket support (`af_llc.o`) to the LLC2 state machine (`llc_c_*`, `llc_s_*`, `llc_conn.o`), SAP handling, PDU handling, and station management. It also connects diagnostics and tunables through optional procfs/sysctl objects.

## Risks
Omitting one LLC2 object can leave state-machine action or event references unresolved. Optional proc/sysctl objects must stay tied to their global configs. Renaming composites changes module artifacts expected by userspace and module autoloading.

## Test/build signals
Build signals include successful core-only LLC builds, LLC2 built-in and modular builds, and procfs/sysctl on/off combinations. Expected artifacts are `llc.o` and, when enabled, `llc2.o` or `llc2.ko`.
