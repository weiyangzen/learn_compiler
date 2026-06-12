# Research: sources/linux/arch/s390/kernel/topology.c

## Purpose
- Maintains s390 CPU topology and dispatching state, translates STSI topology information into scheduler masks and per-CPU metadata, and exposes polarization/dedication controls through sysctl and sysfs.

## Important APIs and Data Structures
- `struct cpu_topology_s390 cpu_topology[NR_CPUS]`: exported per-CPU topology state including thread/core/book/drawer masks and IDs.
- `topology_init_early()` and `topology_init()`: early topology discovery plus later timer/sysctl/sysfs setup.
- `tl_to_masks()` and `update_cpu_masks()`: convert STSI 15.1.x entries into mask lists and scheduler-visible masks.
- `topology_set_cpu_management()` / `set_polarization()`: switch horizontal vs. vertical CPU management via the `PTF` instruction.

## Control Flow
- Early init chooses a mode (`HW`, `PACKAGE`, or `SINGLE`), optionally allocates persistent topology storage from memblock, reads the initial STSI topology block, and allocates linked-list mask nodes for sockets/books/drawers.
- `__arch_update_cpu_topology()` refreshes topology from firmware when available, rebuilds CPU masks, updates simple fallback polarization on non-topology machines, and enables/disable hiperdispatch as needed.
- A deferrable timer polls `PTF_CHECK`; on expected or detected change it schedules `rebuild_sched_domains()` work.
- Sysfs exposes per-CPU `polarization` and optional `dedicated`; root attributes and `/proc/sys/s390/{topology,polarization}` allow runtime mode changes.

## Dependencies
- STSI topology level 15.1.x, `PTF` CPU-management instruction, scheduler topology APIs, CPU hotplug state, hiperdispatch support, and `smp.c` polarization/capacity helpers.

## Integration Points
- Scheduler domain construction uses `s390_topology` levels and `cpu_topology[]` masks.
- `smp.c` calls `update_cpu_masks()` during CPU on/offline and invokes topology-change heuristics after configuration changes.
- `sysinfo.c` can feed topology data through `store_topology()` for reporting.

## Risks
- Firmware topology parsing is structural; malformed nesting or mask interpretation corrupts scheduler grouping and capacity accounting.
- Runtime mode transitions must synchronize with CPU hotplug and scheduler-domain rebuilds or the system can observe stale masks.
- PTF-based dispatching control is platform-dependent and may return busy/error conditions.

## Test/Build Signals
- Boot logs print the machine topology magnitudes/nesting, and `/sys/devices/system/cpu/*/polarization` plus optional `dedicated` should reflect firmware state.
- Scheduler behavior, cpumask groupings, and dispatching sysfs writes provide practical validation of topology refresh and polarization control.
