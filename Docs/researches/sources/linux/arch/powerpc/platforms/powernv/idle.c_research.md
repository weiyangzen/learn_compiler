# Research: sources/linux/arch/powerpc/platforms/powernv/idle.c

## Purpose
This file implements PowerNV idle-state management across POWER7, POWER8, POWER9, POWER10, and newer ISA 3.0 stop-state capable CPUs. It parses OPAL-advertised idle states, selects default and hotplug-offline states, handles deep state save/restore and timebase resynchronization, and exposes the resulting behavior through `ppc_md.power_save`.

## Important APIs/Data Structures
- Global idle-state inventory: `supported_cpuidle_states`, `pnv_idle_states`, `nr_pnv_idle_states`.
- Default/deepest stop state selectors: `pnv_default_stop_val`, `pnv_default_stop_mask`, `pnv_deepest_stop_psscr_val`, `pnv_deepest_stop_psscr_mask`.
- Initialization path: `pnv_init_idle_states()`, `pnv_parse_cpuidle_dt()`, `pnv_probe_idle_states()`, and `pnv_arch300_idle_init()`.
- CPU-family idle engines:
  - `power7_idle_insn()`, `power7_idle_type()`, `power7_idle()`
  - `power9_idle_stop()`
  - `power10_idle_stop()`
  - `arch300_idle_type()` and `arch300_idle()`
- Hotplug and deep-state support: `pnv_save_sprs_for_deep_states()`, `pnv_program_cpu_hotplug_lpcr()`, and `pnv_cpu_offline()`.
- Synchronization helpers for core/thread idle state: `atomic_start_thread_idle()`, `atomic_stop_thread_idle()`, `atomic_lock_thread_idle()`, and `atomic_unlock_and_stop_thread_idle()`.

## Control Flow
- `pnv_init_idle_states()` initializes PACA idle bookkeeping, parses `/ibm,opal/power-mgt`, probes/validates supported states, and then installs the right idle entrypoints depending on CPU generation and OPAL flags.
- Device-tree parsing (`pnv_parse_cpuidle_dt()`) reads per-state flags, latencies, residencies, names, and on ISA 3.0 systems the `psscr` values and masks.
- ISA 3.0 initialization (`pnv_arch300_idle_init()`):
  - Validates PSSCR value/mask pairs.
  - Identifies the default lossless stop state for normal idle.
  - Identifies the deepest supported state for CPU hotplug.
  - Tracks the first stop level that loses timebase or full context.
  - Installs `arch300_idle` as `ppc_md.power_save` when a valid default exists.
- POWER7/8 path:
  - `power7_idle_insn()` coordinates per-thread/core state, applies the fastsleep workaround, optionally snapshots shared and thread SPRs for winkle, executes the ISA 2.06 idle instruction, and restores lost state on wakeup.
  - `power7_idle_type()` wraps the entry with IRQ and runlatch management.
- POWER9/10 path:
  - `power9_idle_stop()` and `power10_idle_stop()` program stop behavior with PSSCR, save only the state required for the requested loss level, execute the stop instruction, restore AMR/IAMR/UAMOR and deeper shared/thread SPRs when state loss occurs, and resynchronize the timebase if necessary.
  - POWER9 also carries KVM-related workarounds (`requested_psscr`, `dont_stop`) and PMU/MMCR workarounds for specific chip levels.
- CPU hotplug path `pnv_cpu_offline()` chooses the deepest known state, a POWER7 fallback idle type, or a busy-wait snooze loop when no safe deep state remains.

## Dependencies
- OPAL idle configuration and stop-API calls such as `opal_config_cpu_idle_state()`, `opal_slw_set_reg()`, and `opal_resync_timebase()`.
- PACA/per-CPU structures, runlatch control, IRQ idle entry helpers, and PowerPC SPR accessors.
- Device-tree idle-state descriptions under `/ibm,opal/power-mgt`.
- KVM HV integration for some POWER9 stop-state workarounds.

## Integration Points
- Installs `ppc_md.power_save`, affecting the architecture-wide idle loop.
- Supplies supported idle-state flags to other code via `pnv_get_supported_cpuidle_states()`.
- Programs OPAL stop-API state for deep hotplug stop and full-context-loss recovery.
- Exposes a sysfs knob for the POWER7 fastsleep workaround when required by firmware.

## Risks
- Deep idle correctness depends on subtle per-generation save/restore rules; a missing SPR or incorrect loss-level assumption can corrupt resume state.
- The file embeds numerous CPU-version and firmware-version workarounds, especially for POWER7 fastsleep and POWER9 stop-state behavior.
- If OPAL stop-API cannot restore full context, the code disables deep states and degrades hotplug behavior, which is safe but changes performance/power expectations.
- Thread/core coordination is lock- and bitfield-heavy; bugs here can break wakeup sequencing under SMT.

## Test/Build Signals
- Built unconditionally for PowerNV, but many branches depend on CPU features and configs like `CONFIG_HOTPLUG_CPU` and `CONFIG_KVM_BOOK3S_HV_POSSIBLE`.
- Registered through `machine_subsys_initcall(powernv, pnv_init_idle_states)`.
- Runtime signals include boot logs naming default/deepest stop states, sysfs presence for the fastsleep workaround, and successful idle/hotplug behavior on supported CPUs.

