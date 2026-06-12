# Research: sources/linux/arch/powerpc/platforms/powernv/subcore.c

## Purpose
This file manages PowerNV POWER8 subcore split mode. It can keep a core unsplit or request 2-way or 4-way split operation, exposes the current mode through sysfs, and coordinates online and offline CPUs during transitions.

## Important APIs/Data Structures
- `subcores_per_core` is the platform-visible current mode.
- `new_split_mode` is the transient command visible even to offline CPUs.
- `struct split_state { u8 step; u8 master; }` tracks per-CPU progress through a split or unsplit transition.
- `set_subcores_per_core()` is the central mode-change entry point.
- `cpu_core_split_required()` lets offline CPUs notice and service a pending split request.

## Control Flow
The file documents the hardware model first: only transitions between unsplit and 2-way or 4-way split are legal. `subcore_init()` enables the machinery only on POWER8-family processors and only when `setup_max_cpus` is aligned to `threads_per_core`. It allocates an offline-CPU mask, forces the kernel's initial view to mode 1 through `set_subcores_per_core(1)`, and creates the `subcores_per_core` sysfs file on the CPU root bus device.

Mode changes come either from boot-time initialization or a sysfs write. `store_subcores_per_core()` validates user input and calls `set_subcores_per_core()`. That function resets all per-CPU `split_state`, marks the current CPU as master, takes the CPU hotplug read lock, and invokes `stop_machine_cpuslocked(cpu_update_split_mode, ...)`.

Inside the stop-machine callback, the master publishes `new_split_mode`, wakes offline CPUs, and every participating CPU calls `cpu_do_split()`. That helper unsplits first if necessary, then performs the requested split. The master waits for all present CPUs to report `SYNC_STEP_FINISHED`, clears `new_split_mode`, updates `subcores_per_core` and `threads_per_subcore`, and recomputes `subcore_sibling_mask` in every PACA.

## Dependencies
- Stop-machine infrastructure and CPU hotplug locking.
- POWER8 HID0 split/unsplit semantics and OPAL-assisted stop-state register update.
- KVM and idle support for split-safety checks and NAP behavior.

## Integration Points
- Exposes `cpu_core_split_required()` for the CPU-offline loop in `smp.c`.
- Updates PACA sibling masks used elsewhere in scheduler or topology code.
- Registers a PowerNV-specific `machine_device_initcall`.

## Risks
- The implementation explicitly assumes callers are serialized by boot or sysfs attribute locking; no extra mode-change lock exists.
- Split mode cannot be changed while KVM HV mode is active.
- The code depends on all threads in a core being present and able to participate, including offline threads woken via reschedule IPIs.

## Test/Build Signals
- Active only on specific POWER8-family PVRs.
- The public observable signal is the `subcores_per_core` sysfs attribute.
- Split modes other than `1`, `2`, and `4` are rejected, and mode `3` is explicitly forbidden by `BUG_ON`.
