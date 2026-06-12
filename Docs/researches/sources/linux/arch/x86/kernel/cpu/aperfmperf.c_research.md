# Research: sources/linux/arch/x86/kernel/cpu/aperfmperf.c

## Purpose
This file implements APERF/MPERF-based CPU frequency sampling for x86, supporting both `/sys/.../cpufreq/scaling_cur_freq`-style current-frequency estimates and scheduler frequency invariance / hybrid capacity scaling on systems that expose the relevant counters.

## Important APIs/Data Structures
- `struct aperfmperf` and per-CPU `cpu_samples`: store last APERF/MPERF readings plus delta samples protected by a seqcount.
- Sampling/setup functions: `init_counter_refs()`, `arch_scale_freq_tick()`, `arch_freq_get_on_cpu()`, `bp_init_aperfmperf()`, `ap_init_aperfmperf()`.
- Frequency invariance state: `arch_scale_freq_key`, `arch_turbo_freq_ratio`, `arch_max_freq_ratio`, `arch_freq_scale`.
- Ratio derivation helpers: `turbo_disabled()`, `slv_set_max_freq_ratio()`, `knl_set_max_freq_ratio()`, `skx_set_max_freq_ratio()`, `core_set_max_freq_ratio()`, `intel_set_max_freq_ratio()`.
- Hybrid scaling support: `arch_enable_hybrid_capacity_scale()`, `arch_set_cpu_capacity()`, `arch_scale_cpu_capacity()` and `struct arch_hybrid_cpu_scale`.

## Control Flow
Early boot runs `bp_init_aperfmperf()` as an `early_initcall`. If the CPU advertises `X86_FEATURE_APERFMPERF`, it snapshots the initial counter references and, on Intel x86_64 SMP systems, tries to derive a scheduler max-frequency ratio from base and turbo MSRs. If that succeeds, `freq_invariance_enable()` turns on the static key and registers a syscore resume hook that refreshes counter references after suspend.

At runtime, periodic scheduler code calls `arch_scale_freq_tick()`. That reads current APERF/MPERF MSRs, computes deltas against the stored reference, updates the per-CPU sample record under seqcount protection, and calls the internal `scale_freq_tick()` to convert the sample into `arch_freq_scale`. On hybrid systems, `arch_enable_hybrid_capacity_scale()` allocates per-CPU capacity/frequency-ratio state, and `arch_set_cpu_capacity()` fills it so the scheduler can scale capacities relative to the system maximum.

Consumers that need an approximate instantaneous KHz value call `arch_freq_get_on_cpu(cpu)`. It reads the last sample locklessly with seqcount retry, rejects stale or zero-MPERF data, and returns `cpu_khz * acnt / mcnt`; if the sample is invalid it falls back to `cpufreq_quick_get()` or `cpu_khz`.

## Dependencies
- x86 MSR access, CPU model matching, and Intel family definitions.
- Scheduler topology/isolation and static-branch infrastructure.
- cpufreq quick-query APIs.
- Syscore registration for suspend/resume reinitialization.

## Integration Points
- Exports `arch_set_max_freq_ratio()` and `arch_scale_cpu_capacity()` for scheduler/capacity users.
- Exports per-CPU `arch_freq_scale` used by scheduler frequency invariance logic.
- Hooks into early boot and AP bring-up through `early_initcall(bp_init_aperfmperf)` and `ap_init_aperfmperf()`.
- Consumes CPU model data to derive Intel-specific turbo/base ratio heuristics.

## Risks
- The invariance logic is heuristic, especially around turbo ratio selection; wrong ratios distort scheduler load accounting rather than hard-failing.
- Some hypervisors expose APERF/MPERF but return zero MSRs; the code explicitly guards against this, but residual platform variance remains.
- Overflow or nonsensical samples trigger a global disable path, which is safe but means scheduling loses invariance.
- Stale samples on idle or isolated CPUs intentionally fall back to cpufreq or base KHz and may be less precise.

## Test/Build Signals
- Build signal is successful compilation of x86_64/SMP-gated invariance code and generic sampling code.
- Boot logs show whether frequency invariance or hybrid capacity scaling was enabled and the computed max/base ratio.
- Runtime validation includes sane `arch_freq_scale` updates, correct `arch_freq_get_on_cpu()` values, and no “frequency invariance went wobbly” warnings.
