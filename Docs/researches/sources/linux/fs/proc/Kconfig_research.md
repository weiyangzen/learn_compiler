# Research: sources/linux/fs/proc/Kconfig

## Purpose
`Kconfig` defines procfs build-time configuration options. It controls whether `/proc` exists and whether optional proc interfaces such as `/proc/kcore`, `/proc/vmcore`, `/proc/sys`, page-monitoring files, child pid listing, and architecture-specific status hooks are compiled.

## Important APIs/Data Structures
This file does not define C APIs. Its important symbols are `PROC_FS`, `PROC_KCORE`, `PROC_VMCORE`, `PROC_VMCORE_DEVICE_DUMP`, `NEED_PROC_VMCORE_DEVICE_RAM`, `PROC_VMCORE_DEVICE_RAM`, `PROC_SYSCTL`, `PROC_PAGE_MONITOR`, `PROC_CHILDREN`, `PROC_PID_ARCH_STATUS`, and `PROC_CPU_RESCTRL`.

## Control Flow
Kconfig evaluation starts with `PROC_FS`, which defaults to enabled and gates nearly all other proc functionality. Dependent options add specialized files or subsystems: crash dump exposure needs `CRASH_DUMP`, sysctl selects `SYSCTL`, page monitoring depends on `MMU`, and `/proc/<pid>/task/<tid>/children` is opt-in. The default choices shape which objects the proc Makefile later includes.

## Dependencies
Dependencies include architecture support (`!ARM` for `PROC_KCORE`), `MMU`, `CRASH_DUMP`, `VIRTIO_MEM`, `SYSCTL`, and procfs itself. Some options are internal selection points for architectures or drivers rather than user-visible menu entries.

## Integration Points
The file feeds `fs/proc/Makefile` conditionals and C preprocessor guards in proc implementation files. For this source subset, `CONFIG_PROC_CHILDREN` controls the children seq file in `array.c`, `CONFIG_PROC_SYSCTL` controls proc sysctl code outside this subset, `CONFIG_PROC_PAGE_MONITOR` affects entries in `base.c`, and `CONFIG_BOOT_CONFIG` in the Makefile selects `bootconfig.o`.

## Risks
Configuration changes alter userspace ABI surface. Disabling `PROC_FS` or `PROC_SYSCTL` can break userspace tools that assume `/proc` or `/proc/sys`. Enabling crash or memory inspection files can expose sensitive kernel/process data if permissions or dependent code are wrong. Optional entries must stay aligned with the Makefile and `#ifdef` guarded pid-entry tables.

## Test/Build Signals
Build signals are generated kernel configurations with combinations of `PROC_FS`, `MMU`, `CRASH_DUMP`, `CONFIG_PROC_PAGE_MONITOR`, and `CONFIG_PROC_CHILDREN`. Runtime signals are presence or absence of configured proc files and successful boot/mount of procfs under the selected configuration.
