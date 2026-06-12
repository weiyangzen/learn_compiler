# Research: sources/linux/arch/x86/kernel/acpi/cppc.c

## Purpose
This file provides x86-side ACPI CPPC support for FFH-backed performance controls, with AMD/Hygon-specific logic for preferred cores and scheduler frequency invariance.

## Important APIs/Data Structures
- Public entry points are `cpc_supported_by_cpu()`, `cpc_ffh_supported()`, `cpc_read_ffh()`, `cpc_write_ffh()`, `acpi_processor_init_invariance_cppc()`, `amd_get_highest_perf()`, `amd_detect_prefcore()`, and `amd_get_boost_ratio_numerator()`.
- `enum amd_pref_core` caches whether preferred-core support was detected.
- `boost_numerator` persists the chosen highest-performance baseline.
- `freq_invariance_lock` serializes one-time initialization of scheduler ratio state.

## Control Flow
- `cpc_supported_by_cpu()` is a vendor/model gate: several AMD family/model ranges are accepted even before generic `X86_FEATURE_CPPC` probing.
- FFH accessors read or rewrite MSR fields using `rdmsrq_safe_on_cpu()` and `wrmsrq_safe_on_cpu()`, masking according to `struct cpc_reg`.
- `acpi_processor_init_invariance_cppc()` performs a one-time AMD-only setup that computes a midpoint between nominal and boost performance and publishes it with `freq_invariance_set_perf_ratio()`.
- `amd_detect_prefcore()` scans online CPUs until it sees either one uniform highest-perf value or two distinct values, then caches the result.
- `amd_get_boost_ratio_numerator()` layers policy: no-prefcore systems use the observed highest perf, Zen4 model `0x70..0x7f` hardcodes `196`, heterogeneous AMD core types distinguish performance and efficiency cores, and the generic preferred-core path falls back to `166`.

## Dependencies
- ACPI CPPC interfaces from `acpi/cppc_acpi.h`.
- MSR helpers, `boot_cpu_data`, online CPU iteration, and topology core-type classification.
- Scheduler frequency invariance support through `freq_invariance_set_perf_ratio()`.

## Integration Points
- The ACPI processor and AMD pstate paths consume the exported highest-performance and preferred-core helpers.
- Scheduler capacity scaling indirectly depends on the invariance ratio seeded here.
- FFH register operations are the x86 backend that generic ACPI CPPC code calls into.

## Risks
- The model-range checks are policy-heavy and hardware-specific; stale assumptions would misclassify newer CPUs.
- Preferred-core detection samples online CPUs only and caches the result, so CPU hotplug or firmware inconsistencies could hide asymmetry.
- FFH access errors propagate directly; callers must be prepared for `-EINVAL` or MSR read/write failures.

## Test/Build Signals
- Exported symbols make this file externally visible to other AMD and ACPI code.
- `pr_debug()` paths expose failed CPPC/MSR reads and detection outcomes.
- Runtime behavior is configuration-sensitive to `X86_FEATURE_CPPC`, `X86_FEATURE_APERFMPERF`, `X86_FEATURE_ZEN4`, and `X86_FEATURE_AMD_HTR_CORES`.
