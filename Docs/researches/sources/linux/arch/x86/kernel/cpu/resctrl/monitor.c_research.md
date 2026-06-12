# Research: sources/linux/arch/x86/kernel/cpu/resctrl/monitor.c

## Purpose
This file implements x86 resctrl monitoring semantics, especially L3 occupancy/MBM reads, RMID reset logic, SNC-aware RMID translation, MBM correction/overflow handling, and AMD assignable bandwidth counter management.

## Important APIs/data structures
- Global monitor state:
  - `bool rdt_mon_capable`
  - SNC configuration state and MBM correction-factor cache.
- Read/reset interfaces:
  - `resctrl_arch_rmid_read()`
  - `resctrl_arch_reset_rmid()`
  - `resctrl_arch_reset_rmid_all()`
  - `resctrl_arch_cntr_read()`
  - `resctrl_arch_reset_cntr()`
- Configuration helpers:
  - `rdt_get_l3_mon_config()`
  - `intel_rdt_mbm_apply_quirk()`
  - `resctrl_arch_mbm_cntr_assign_set()`
  - `resctrl_arch_config_cntr()`
- Domain hook:
  - `arch_mon_domain_online()`

## Control flow
Monitor reads go through `resctrl_arch_rmid_read()`. Package-scoped telemetry reads are delegated to Intel AET; L3 reads program `IA32_QM_EVTSEL`, fetch `IA32_QM_CTR`, translate logical RMIDs to physical RMIDs when SNC is enabled, and then convert raw counts into bytes or corrected MBM totals using per-RMID `arch_mbm_state`.

Initialization computes RMID counts, occupancy scale, MBM counter width, and reallocation thresholds from CPU data. It also discovers BMEC/ABMC configuration support and, when ABMC is usable together with regular MBM events, marks counters assignable and initializes default enabled state.

AMD ABMC enable/disable toggles `MSR_IA32_L3_QOS_EXT_CFG` on all CPUs in all monitor domains and resets cached MBM state. Counter assignment programs `MSR_IA32_L3_QOS_ABMC_CFG` for a chosen counter/event/RMID pair.

## Dependencies
- Resource metadata from `core.c` and `internal.h`.
- x86 MSRs for QM, SNC, and ABMC configuration.
- Generic resctrl event enablement and event classification helpers.
- Topology helpers for SNC and NUMA/package interpretation.

## Integration points
- Serves generic resctrl monitor reads and resets.
- Coordinates with `core.c` for domain creation and capability detection.
- Works with Intel AET for package telemetry and with AMD-specific MBM assignable counters.

## Risks
- RMID translation in SNC mode is correctness-critical; wrong mapping yields plausible but wrong data.
- MBM values are stateful and rely on overflow accounting, prior reads, and reset behavior.
- Feature combinations are constrained: assignable counters assume a fallback/default MBM mode exists.
- Cross-domain MSR updates for ABMC state are expensive and hotplug-sensitive.

## Test/build signals
- Built with `CONFIG_X86_CPU_RESCTRL`.
- Runtime signals include successful occupancy/MBM reads from resctrl FS, sensible SNC boot logs, and expected AMD assignable-counter behavior when enabled.
