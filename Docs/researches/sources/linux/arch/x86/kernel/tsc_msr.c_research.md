# Research: sources/linux/arch/x86/kernel/tsc_msr.c

## Purpose
This file provides MSR-based CPU/TSC frequency discovery for specific Intel Atom-family SoCs where standard timer calibration is unavailable or inaccurate.

## Important APIs/data structures
- `struct muldiv`: expresses PLL-style reference clock multiplication/division.
- `struct freq_desc`: per-SoC description of how to interpret `MSR_FSB_FREQ` and bus ratio data.
- `tsc_msr_cpu_ids[]`: CPU match table binding Intel VFM identifiers to `freq_desc` models.
- `cpu_khz_from_msr()`: the single exported entry point consumed by broader TSC calibration logic.

## Control flow
- `cpu_khz_from_msr()` first matches the current CPU against `tsc_msr_cpu_ids`.
- It selects bus ratio bits from either `MSR_PLATFORM_INFO` or `MSR_IA32_PERF_STATUS` depending on the SoC descriptor.
- It reads `MSR_FSB_FREQ`, masks out an index, and resolves that index through either `muldiv[]` or fixed `freqs[]`.
- It computes both the bus/reference clock (`freq`) and full CPU/TSC frequency (`res`), updates `lapic_timer_period` when local APIC support is built, then force-sets `X86_FEATURE_TSC_KNOWN_FREQ` and `X86_FEATURE_TSC_RELIABLE`.

## Dependencies
- MSR access helpers, CPU family matching (`x86_match_cpu()`), Intel family IDs, APIC timing state, and x86 TSC feature-cap setup helpers.
- It is tightly coupled to Intel SoC-specific frequency encodings documented in comments and encoded in the static tables.

## Integration points
- `tsc.c` calls `cpu_khz_from_msr()` as an early calibration fallback after CPUID-based discovery.
- The function also seeds `lapic_timer_period`, so APIC timer calibration can be skipped or simplified on supported platforms.
- Feature bits set here influence later logic in `tsc.c`, especially the choice to skip refined calibration and disable watchdog requirements.

## Risks
- The implementation is intentionally table-driven and SoC-specific; unsupported or newly revised MSR encodings return zero.
- Static frequency models approximate crystal and PLL chains, so correctness depends on those assumptions matching shipping silicon.
- The file marks TSC reliable unconditionally for matched Atom SoCs, so a wrong match would suppress watchdog validation elsewhere.

## Test/build signals
- Runtime error signal: `pr_err("Error MSR_FSB_FREQ index %d is unknown\n", index)` is the main failure indicator.
- Success path is indirectly visible through later `tsc.c` logs showing detected MHz and by `X86_FEATURE_TSC_KNOWN_FREQ`/`TSC_RELIABLE` behavior.
- The small API surface and CPU ID table make this code easy to exercise through architecture-specific boot tests on matching CPUs.
