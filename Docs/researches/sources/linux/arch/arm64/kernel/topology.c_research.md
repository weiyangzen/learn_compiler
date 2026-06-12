# Research: sources/linux/arch/arm64/kernel/topology.c

## Purpose
- Implements arm64 topology-related frequency invariance support using AMU counters and ACPI CPPC FFH accessors.
- Maintains per-CPU frequency scaling data used by scheduler capacity logic.

## Important APIs/Data Structures
- `arch_max_freq_scale`, `arch_freq_scale`, and `struct amu_cntr_sample` hold the core/reference counter-derived scaling state.
- `update_freq_counters_refs`, `freq_inv_set_max_ratio`, `arch_freq_get_on_cpu`, and `arch_cpu_idle_enter` are the main runtime interfaces.
- `amu_sfd` registers the AMU-backed frequency scale source with generic topology code.
- `cpc_ffh_supported`, `cpc_read_ffh`, and `cpc_write_ffh` expose AMU counters through ACPI CPPC FFH.

## Control Flow
- Frequency invariance setup is driven by cpufreq policy creation via `init_amu_fie_callback`, which validates all CPUs in the policy and enables AMU as the scale source.
- `amu_scale_freq_tick` samples AMU core and constant counters, computes a capped scale factor, and updates `arch_freq_scale`.
- `arch_cpu_idle_enter` opportunistically refreshes scale state for supported housekeeping CPUs before idle.
- `arch_freq_get_on_cpu` returns a reconstructed frequency, falling back to another CPU in the policy domain if the target CPU has stale or no tick updates.
- CPU hotplug callback `cpuhp_topology_online` either extends AMU usage to a new CPU or clears the policy-wide source if the new CPU cannot provide valid counters.

## Dependencies
- Depends on AMU architectural features, arch timer rate as the reference frequency, cpufreq policy notifications, scheduler topology hooks, CPU hotplug, and optional ACPI CPPC support.

## Integration Points
- Integrates with generic scheduler frequency invariance through `topology_set_scale_freq_source`.
- Exposes AMU counters to ACPI CPPC FFH readers, allowing firmware-governed performance code to reuse the same hardware counters.
- Relies on `arch_timer_get_rate()` and cpufreq policy grouping to normalize per-CPU counter data.

## Risks
- Counter validity is dynamic: disabled AMU counters, errata, or counter resets can silently invalidate scaling and force fallback behavior.
- Mixing CPUs with and without working AMU counters inside one cpufreq policy causes the file to intentionally clear the policy-wide AMU scale source.
- Remote FFH counter reads are unsafe with IRQs disabled, so call-site context matters.

## Test/Build Signals
- `core_initcall(init_amu_fie)` is the main enablement signal for AMU-based frequency invariance.
- Debug messages under `pr_fmt("AMU: ...")` provide targeted boot/runtime observability.
- The heavy `CONFIG_ARM64_AMU_EXTN` and `CONFIG_ACPI_CPPC_LIB` branching makes configuration coverage important.
