# Research: sources/linux/arch/powerpc/kernel/smp.c

## Purpose
Implements the central SMP runtime for PowerPC: CPU bringup and hotplug, IPI registration and dispatch, NMI-IPI coordination, topology mask construction, and scheduler topology export.

## Important APIs/data structures
- Global SMP control:
  `struct smp_ops_t *smp_ops`, `cpu_callin_map[]`, `secondary_current`, `current_set[]`.
- Per-CPU topology masks:
  `cpu_sibling_map`, `cpu_smallcore_map`, `cpu_l2_cache_map`, `cpu_core_map`, `cpu_coregroup_map`, plus thread-group L1/L2/L3 masks.
- IPI helpers:
  `smp_request_message_ipi()`, `arch_smp_send_reschedule()`, `arch_send_call_function_*()`, `smp_ipi_demux_relaxed()`.
- NMI-IPI infrastructure:
  `smp_handle_nmi_ipi()`, `smp_send_nmi_ipi()`, `smp_send_safe_nmi_ipi()`.
- CPU lifecycle:
  `smp_prepare_cpus()`, `smp_prepare_boot_cpu()`, `__cpu_up()`, `start_secondary()`, `smp_cpus_done()`.
- Hotplug support:
  `generic_cpu_disable()`, `generic_cpu_die()`, `generic_set_cpu_dead()`, `__cpu_disable()`, `__cpu_die()`, `arch_cpu_idle_dead()`.
- Topology parsers:
  `parse_thread_groups()`, `init_thread_group_cache_map()`, `add_cpu_to_masks()`, `build_sched_topology()`.

## Control flow
- Boot setup:
  `smp_prepare_cpus()` allocates topology masks, initializes the boot CPU relationships, probes platform SMP ops, and sets SMT scheduler width.
- Secondary bringup:
  `__cpu_up()` validates the target CPU, prepares its idle thread, calls platform `prepare_cpu()` and `kick_cpu()`, waits on `cpu_callin_map`, optionally performs timebase handoff, then waits until the CPU marks itself online.
- Secondary execution:
  `start_secondary()` initializes MM context, per-CPU timing, topology masks, and online state, enables interrupts and ftrace, and enters the idle loop.
- IPI dispatch:
  message IPIs go either through platform `message_pass()` or muxed per-CPU message bytes, then reach call-function, reschedule, broadcast tick, or NMI handlers.
- NMI flow:
  `__smp_send_nmi_ipi()` serializes outstanding NMI operations, sets a pending CPU mask, triggers IPIs, and waits for each CPU to acknowledge in `smp_handle_nmi_ipi()`.
- Hotplug/offline:
  CPU disable removes the CPU from topology masks and platform state; the dead CPU eventually re-enters bringup through `start_secondary_resume()`.

## Dependencies
- Generic SMP/scheduler subsystems: `generic_smp_call_function_interrupt()`, `scheduler_ipi()`, `set_sched_topology()`, cpuhotplug state.
- Platform hooks in `smp_ops` for probing, kick, message passing, timebase sync, and hotplug.
- PowerPC-specific structures and helpers: PACA, device tree CPU metadata, NUMA lookup tables, timebase init, ftrace per-CPU enable/disable.
- KVM, crash, debugger, and clockevent broadcast hooks through conditional handlers.

## Integration points
- Core bridge between platform firmware/interrupt-controller code and generic Linux SMP code.
- Supplies CPU topology masks consumed by scheduler domains, sysfs, cacheinfo, and NUMA placement.
- Coordinates with `smp-tbsync.c` via `smp_ops->{give,take}_timebase`.
- Interacts with crash handling, debugger IPIs, KVM host actions, and per-CPU time initialization.

## Risks
- Bringup uses hand-rolled wait loops and memory barriers; failures produce stuck CPUs or asymmetric online state.
- Topology assembly depends on device tree properties such as `ibm,thread-groups`; malformed firmware data can yield inconsistent masks.
- NMI-IPIs are explicitly described as not fully recoverable and are only suitable for crash/debug/stop paths.
- Hotplug correctness depends on interrupt migration, mask teardown, and platform CPU offline callbacks all agreeing on ordering.

## Test/build signals
- Build signals:
  extensive configuration branching for `CONFIG_HOTPLUG_CPU`, `CONFIG_NMI_IPI`, `CONFIG_PPC_SMP_MUXED_IPI`, `CONFIG_GENERIC_CLOCKEVENTS_BROADCAST`, `CONFIG_NUMA`, `CONFIG_SCHED_SMT`, and KVM/crash features.
- Runtime signals:
  warnings on bad IRQ registration, inconsistent cache siblings, and CPUs that fail to die or start.
- Useful validation:
  multi-core boot, SMT-limited boot (`smt_enabled_at_boot`), CPU hotplug/offline/online cycles, scheduler topology dumps, debugger/crash stop paths, and muxed IPI delivery.
