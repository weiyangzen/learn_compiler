# Research: sources/linux/arch/x86/kernel/cpu/resctrl/pseudo_lock.c

## Purpose
This file implements x86-specific support for resctrl pseudo-locking, i.e. loading selected kernel memory into a CAT-partitioned cache region and measuring whether it remains resident with low-latency access.

## Important APIs/data structures
- Platform capability:
  - `resctrl_arch_get_prefetch_disable_bits()`
- Pseudo-lock execution:
  - `resctrl_arch_pseudo_lock_fn()`
  - `resctrl_arch_measure_cycles_lat_fn()`
- Residency measurement:
  - `resctrl_arch_measure_l2_residency()`
  - `resctrl_arch_measure_l3_residency()`
  - internal `measure_residency_fn()`
- Local tracepoint-facing type:
  - `struct residency_counts`

## Control flow
Initialization logic determines whether the platform is on the validated allowlist and which `MSR_MISC_FEATURE_CONTROL` bits disable hardware prefetchers.

The core pseudo-lock routine flushes caches with `wbinvd`, disables interrupts and prefetchers, switches the current CPU to the region’s `closid`, then reads the target memory twice: first page-stride to warm page-walk structures, then cache-line-stride to populate the target cache region. It restores the original CLOSID and MSR state and wakes the waiting control thread.

Measurement paths either trace per-access latency using `rdtsc_ordered()` or build perf kernel counters for platform-specific L2/L3 hit/miss events, scan the pseudo-locked memory, and emit tracepoint summaries.

## Dependencies
- Generic resctrl pseudo-lock region structures from the resctrl core.
- x86 PQR MSR state, hardware prefetch MSRs, and perf raw event encoding.
- Tracepoint infrastructure via `pseudo_lock_trace.h`.
- perf kernel counter APIs.

## Integration points
- Invoked by higher-level resctrl pseudo-lock orchestration code to create and validate pseudo-locked regions.
- Emits trace data for diagnostics instead of returning rich measurement objects directly.

## Risks
- The code is intentionally fragile and platform-dependent: it relies on validated microarchitectures, prefetch behavior, and carefully constrained memory access patterns.
- KASAN changes register allocation and reduces pseudo-lock success likelihood.
- Measurement correctness depends on raw perf event encodings that are model-specific.

## Test/build signals
- Built only when pseudo-lock support is configured.
- Runtime signals are trace events for latency and residency, plus the practical success/failure of pseudo-lock region validation on supported CPUs.
