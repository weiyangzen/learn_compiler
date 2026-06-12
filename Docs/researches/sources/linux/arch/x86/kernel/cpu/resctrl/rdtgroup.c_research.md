# Research: sources/linux/arch/x86/kernel/cpu/resctrl/rdtgroup.c

## Purpose
This file provides x86 architecture hooks used by the generic resctrl grouping/filesystem layer for CLOSID/RMID synchronization, configurable MBM event programming, CDP enablement, and resource reset.

## Important APIs/data structures
- Static keys:
  - `rdt_enable_key`
  - `rdt_mon_enable_key`
  - `rdt_alloc_enable_key`
- Scheduler/MSR sync:
  - `resctrl_arch_sync_cpu_closid_rmid()`
- MBM event configuration:
  - `resctrl_arch_mon_event_config_read()`
  - `resctrl_arch_mon_event_config_write()`
- CDP control:
  - `resctrl_arch_set_cdp_enabled()`
  - `resctrl_arch_get_cdp_enabled()`
  - `rdt_domain_reconfigure_cdp()`
- Reset:
  - `resctrl_arch_reset_all_ctrls()`

## Control flow
Scheduler-related synchronization updates per-CPU default CLOSID/RMID state and then reuses `resctrl_arch_sched_in()` to program `IA32_PQR_ASSOC` if needed.

For configurable MBM events, helpers map a resctrl event ID to a hardware config register index and read/write `MSR_IA32_EVT_CFG_BASE + index`.

CDP enablement selects the right QOS CFG MSR (`L3` or `L2`), builds a CPU mask spanning one CPU per domain or all CPUs when the resource has per-CPU configuration, and updates the hardware state across all relevant CPUs. Resource reset restores all cached control values to the resource default and pushes them back to hardware domain by domain.

## Dependencies
- Generic resctrl task-scheduling hooks and resource objects.
- x86 MSR helpers and per-CPU `pqr_state` from the architecture backend.
- CPU-hotplug read locking expectations while walking domain lists.

## Integration points
- Used by generic resctrl FS code during group changes, CDP toggles, and event-configuration operations.
- Works closely with `core.c` resource definitions and `ctrlmondata.c` update logic.

## Risks
- CDP changes are global per resource and touch many CPUs; partial failure would be hard to reason about.
- Static keys are declared here but consumed across the broader resctrl subsystem, so semantics must remain aligned.
- Event-ID to config-index mapping is intentionally narrow and assumes only the two configurable MBM events.

## Test/build signals
- Build coverage is standard under `CONFIG_X86_CPU_RESCTRL`.
- Runtime validation comes from successful resctrl FS operations that toggle CDP, read/write MBM config, and reset schemas.
