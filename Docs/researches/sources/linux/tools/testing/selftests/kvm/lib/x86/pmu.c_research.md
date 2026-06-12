# Research: sources/linux/tools/testing/selftests/kvm/lib/x86/pmu.c

## Purpose
Defines x86 PMU event tables and initializes a mask for known Intel PMU errata that affect event-counting tests.

## Important APIs/Data Structures
- `intel_pmu_arch_events[]` lists Intel architectural events, with a static assertion against `NR_INTEL_ARCH_EVENTS`.
- `amd_pmu_zen_events[]` lists AMD Zen events, with a static assertion against `NR_AMD_ZEN_EVENTS`.
- `pmu_errata_mask` is a global bitmask exported to guests by x86 processor initialization.
- `kvm_init_pmu_errata()` fills `pmu_errata_mask` from host CPU vendor/family/model checks.

## Control Flow
`get_pmu_errata()` returns zero for non-Intel or non-family-6 CPUs, then switches on model to select instruction-retired and branch-retired overcount errata bits for affected Atom families. `kvm_init_pmu_errata()` stores that result globally.

## Dependencies
Includes Linux kernel bit helpers, KVM utility headers, `processor.h`, and `pmu.h`. It depends on CPU identification helpers such as `this_cpu_is_intel()`, `this_cpu_family()`, and `this_cpu_model()`.

## Integration Points
`processor.c` calls `kvm_init_pmu_errata()` during `kvm_selftest_arch_init()` and syncs `pmu_errata_mask` to guests in `kvm_arch_vm_post_create()`. PMU tests use the event tables and errata mask to choose and validate events.

## Risks
Errata handling is model-specific and must be updated as new CPU models or errata appear. Tests that assume exact event counts need to account for `pmu_errata_mask` or risk false failures on affected Intel Atom CPUs.

## Test/Build Signals
Static assertions catch event-table size drift. Runtime signal is guest-visible errata mask and PMU tests adapting or skipping checks on affected models.
