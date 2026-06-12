# Research: sources/linux/tools/testing/selftests/kvm/arm64/vpmu_counter_access.c

## Purpose
This arm64 selftest validates vPMU counter-count configuration. It ensures `PMCR_EL0.N` matches the userspace-selected number of event counters, implemented counters are accessible, unimplemented counters trap or read as zero where required, and host one-reg accesses honor the selected counter mask.

## Important APIs/Data Structures
- `struct vpmu_vm` stores the active VM and vCPU.
- `struct pmc_accessor` abstracts direct PMEV register access and indirect PMXEV access through `PMSELR_EL0`.
- `pmc_accessors[]` tests all direct/indirect read/write combinations.
- `struct pmreg_sets` identifies set/clear bitmap register pairs for `PMCNTEN`, `PMINTEN`, and `PMOVS`.
- `KVM_ARM_VCPU_PMU_V3_SET_NR_COUNTERS`, `KVM_ARM_VCPU_PMU_V3_IRQ`, and `KVM_ARM_VCPU_PMU_V3_INIT` configure the vPMU.

## Control Flow
`main()` requires PMUv3, VGICv3, and support for the counter-count attribute. It discovers the host counter limit, then for every count from zero to the limit runs guest access tests and host register-validity tests. Guest code verifies `PMCR_EL0.N`, clears unimplemented bitmap bits, accesses each implemented counter through every accessor combination, and expects undefined exceptions for unimplemented counter data/type registers. Counts above the host limit are tested as expected `EINVAL` failures.

## Dependencies
The file depends on arm64 PMUv3 register macros from `perf/arm_pmuv3.h`, KVM PMU device attributes, VGIC support for PMU IRQ setup, descriptor-table exception handling, and `linux/bitfield.h`.

## Integration Points
Guest sync exception handling is installed for every exception class so invalid PMU register accesses can be checked and skipped. Host integration uses vCPU device attributes, one-reg reads/writes for PMU sysregs, and `aarch64_vcpu_setup()` to verify reset preserves the configured `PMCR.N`.

## Risks
PMU register behavior is architecture-sensitive; direct and indirect accessor consistency depends on macro expansion for all PMEV counters. The test assumes unimplemented event counter data/type accesses raise `ESR_ELx_EC_UNKNOWN`. It relies on a valid VGIC because PMUv3 requires an interrupt line even when the test focuses on register access.

## Test/Build Signals
Unsupported PMUv3, VGICv3, or counter-count attribute skips. Success is guest `UCALL_DONE` for each legal count, host bitmap register validation for each count, and `EINVAL` for counts beyond the host limit.
