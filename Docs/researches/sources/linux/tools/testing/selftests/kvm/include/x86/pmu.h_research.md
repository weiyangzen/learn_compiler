# Research: sources/linux/tools/testing/selftests/kvm/include/x86/pmu.h

## Purpose
Defines x86 PMU event encodings, control bits, event-index enums, errata flags, and helper declarations for KVM PMU selftests.

## Important APIs/data structures
`RAW_EVENT()`, eventsel masks, RDPMC/fixed PMC flags, Intel/AMD event constants, `enum intel_pmu_architectural_events`, `enum amd_pmu_zen_events`, event arrays, `enum pmu_errata`, `pmu_errata_mask`, `kvm_init_pmu_errata()`, and `this_pmu_has_errata()`.

## Control flow
Tests initialize errata, query PMU capabilities, program event selectors, run workloads, and compare counter behavior.

## Dependencies
Includes Linux types and bits headers.

## Integration points
Works with CPUID/PMU helpers in `x86/processor.h`.

## Risks
Intel architectural event enum order must match CPUID enumeration. Errata masks must be initialized before filtering expected counts.

## Test/build signals
PMU tests validate event availability, counter increments, fixed counters, RDPMC, and errata-adjusted expectations.
