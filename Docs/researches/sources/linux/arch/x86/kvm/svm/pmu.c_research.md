# Research: sources/linux/arch/x86/kvm/svm/pmu.c

## Purpose
`pmu.c` provides the AMD-specific PMU backend for KVM on SVM. It maps AMD PMU MSRs and RDPMC accesses onto KVM's generic `kvm_pmu`/`kvm_pmc` abstractions, derives guest-visible PMU capabilities from guest CPUID, and handles mediated global PMU state for newer AMD PMU versions.

## Important APIs/data structures
- PMU counter lookup is implemented by `amd_pmu_get_pmc()` and `get_gp_pmc_amd()`.
- Guest-facing accessors are `amd_check_rdpmc_early()`, `amd_rdpmc_ecx_to_pmc()`, `amd_msr_idx_to_pmc()`, `amd_pmu_get_msr()`, and `amd_pmu_set_msr()`.
- Capability refresh and initialization are handled by `amd_pmu_refresh()` and `amd_pmu_init()`.
- Mediated PMU support is exposed through `amd_pmu_is_mediated_pmu_supported()`, `amd_mediated_pmu_load()`, and `amd_mediated_pmu_put()`.
- The exported backend contract is `struct kvm_pmu_ops amd_pmu_ops __initdata`.
- Core shared structures are `struct kvm_pmu` and `struct kvm_pmc`.

## Control flow
- `amd_pmu_init()` initializes all possible guest general-purpose counters with their type, owning vCPU, and index.
- `amd_pmu_refresh()` runs after CPUID changes and determines PMU version, number of counters, reserved bits, global-control masks, and event masks. It distinguishes legacy AMD PMU, `PERFCTR_CORE`, and `PERFMON_V2`.
- MSR accesses first validate/translate the MSR number with `get_gp_pmc_amd()` and `amd_is_valid_msr()`. Counter MSRs expose `pmc_read_counter()`/`pmc_write_counter()`, while event-select MSRs update `pmc->eventsel`, synthesize `eventsel_hw`, and request reprogramming when guest configuration changes.
- RDPMC accesses are checked early by `amd_check_rdpmc_early()` and then translated to the appropriate `kvm_pmc` through `amd_rdpmc_ecx_to_pmc()`.
- For mediated PMU support, `amd_mediated_pmu_load()` snapshots and clears host global status, then installs guest global status/control MSRs. `amd_mediated_pmu_put()` clears guest control, reads guest status back, and clears any guest-set status bits from hardware.

## Dependencies
- Uses generic KVM PMU infrastructure from `pmu.h` and `kvm_host.h`.
- Depends on x86 feature and CPUID helpers from `cpuid.h` and `x86.h`.
- Uses perf/MSR definitions from `<linux/perf_event.h>` and the AMD PMU MSR constants pulled in transitively.
- Relies on generic PMU helpers such as `pmc_read_counter()`, `pmc_write_counter()`, and `kvm_pmu_request_counter_reprogram()`.

## Integration points
- `amd_pmu_ops` is consumed by the generic KVM x86 PMU layer to service guest RDPMC/RDMSR/WRMSR operations.
- The PMU capability refresh ties directly to guest CPUID exposure, so changes in virtual CPUID can alter counter counts and mediated PMU semantics.
- The mediated load/put hooks integrate with vCPU context switching when KVM elects to use host hardware PMU state on behalf of the guest.

## Risks
- MSR-to-counter decoding must match AMD's split CTL/CTR encoding exactly; mistakes would alias counters or allow accesses to the wrong register type.
- `amd_pmu_refresh()` trusts the guest CPUID entry for `0x80000022` when `PERFMON_V2` is advertised. Inconsistent CPUID virtualization would mis-size the PMU.
- Reserved-bit masking in `amd_pmu_set_msr()` is subtle; under-masking could expose unsupported host bits, while over-masking changes guest-visible PMU behavior.
- Mediated PMU handling manipulates global host PMU status MSRs directly and assumes version-2 style semantics.

## Test/build signals
- Build-time validation uses `BUILD_BUG_ON()` to tie `PERFMON_V2` to the expected CPUID leaf and to cap KVM's AMD GP-counter count against architectural limits.
- The file exports a clearly populated `struct kvm_pmu_ops amd_pmu_ops`, which is the main build integration signal.
- There are no local traces or warnings here; failures generally surface through invalid-MSR handling or generic PMU test coverage.
