# Research: sources/linux/fs/resctrl/Kconfig

## Purpose
This Kconfig file exposes configuration options for the CPU Resource Control filesystem, a mountable interface for monitoring and controlling hardware resource allocation such as cache and memory bandwidth.

## Important APIs/data structures
The key configuration symbols are `RESCTRL_FS`, `RESCTRL_FS_PSEUDO_LOCK`, and `RESCTRL_RMID_DEPENDS_ON_CLOSID`. `RESCTRL_FS` is user-visible, depends on `ARCH_HAS_CPU_RESCTRL`, selects `KERNFS`, and selects `PROC_CPU_RESCTRL` when procfs is enabled. The other symbols are internal booleans depending on `RESCTRL_FS`.

## Control flow
Kconfig evaluation enables `RESCTRL_FS` only on architectures advertising CPU resource-control support. If enabled, the build can include core resctrl filesystem objects. Architecture or feature code can enable pseudo-lock support and RMID/CLOSID allocator behavior through the dependent symbols.

## Dependencies
The configuration depends on architecture support, kernfs, optional procfs integration, and architecture-specific resource-control backends. The help text points users to `Documentation/filesystems/resctrl.rst`.

## Integration points
The matching Makefile uses these symbols to include `rdtgroup.o`, `ctrlmondata.o`, `monitor.o`, and optionally `pseudo_lock.o`. Architecture code sets up hardware capabilities consumed by the resctrl filesystem implementation.

## Risks
Wrong dependencies can expose a mountable filesystem on unsupported hardware or hide it on supported systems. Internal options must be coordinated with architecture RMID/CLOSID semantics and pseudo-lock implementation support.

## Test/build signals
Build signals are Kconfig visibility under supported architectures and selected objects in `fs/resctrl/Makefile`. Runtime signals include mounting resctrl, inspecting groups/monitors, procfs resource-control entries when enabled, and architecture tests for RMID/CLOSID allocation behavior.
