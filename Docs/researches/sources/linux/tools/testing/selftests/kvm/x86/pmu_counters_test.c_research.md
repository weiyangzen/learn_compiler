# Research: sources/linux/tools/testing/selftests/kvm/x86/pmu_counters_test.c

## Purpose
Comprehensively tests Intel architectural vPMU events, GP counters, fixed counters, PERF_CAPABILITIES full-width writes, RDPMC behavior, and forced-emulation interactions.

## Important APIs/Data Structures
Uses PMU helper feature descriptors, `struct kvm_intel_pmu_event`, `MSR_P6_EVNTSEL*`, `MSR_IA32_PMC*`, `MSR_CORE_PERF_*`, CPUID PMU properties, `MSR_IA32_PERF_CAPABILITIES`, and measurement macros around controlled instruction loops.

## Control Flow
`test_intel_counters()` requires Intel PMU support, records hardware-supported architectural events, and iterates PMU versions up to at least v5, perf capability modes, event-mask lengths, unavailable masks, GP counter counts, fixed counter counts, and fixed bitmasks. Guest event tests program counters, run deterministic loops, optionally force-emulate instructions, and validate counts where deterministic. Counter tests verify read/write MSR access, RDPMC indexing, fast RDPMC #GP behavior, reset/global-control defaults, and unsupported counter faults.

## Dependencies
Requires enabled KVM PMU, Intel host, architectural PMU version > 0, and optional PDCM/perf capabilities.

## Integration Points
Exercises CPUID PMU enumeration, MSR programming, hardware counter passthrough/emulation, fixed and GP counter ABI, RDPMC emulation, and PMU errata handling.

## Risks
Runtime is large due to nested test matrices. Hardware errata and newly introduced architectural events require table updates.

## Test/Build Signals
Passing requires all generated vPMU configurations to complete guest assertions without unexpected #GPs or counter mismatches.
