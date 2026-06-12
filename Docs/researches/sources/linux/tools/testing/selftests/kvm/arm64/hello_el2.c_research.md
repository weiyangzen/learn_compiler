# Research: sources/linux/tools/testing/selftests/kvm/arm64/hello_el2.c

## Purpose
`hello_el2.c` is a minimal arm64 KVM selftest for running a guest at EL2 with E2H treated as RES1. It confirms the guest reaches EL2, sees E2H enabled, and observes coherent ID register behavior around virtual-host and E2H0 features.

## Important APIs/data structures
`guest_code()` reads `ID_AA64MMFR0_EL1`, `ID_AA64MMFR1_EL1`, and `ID_AA64MMFR4_EL1`, then checks `get_current_el()`, `HCR_EL2_E2H`, `ID_AA64MMFR1_EL1.VH`, and `ID_AA64MMFR4_EL1.E2H0`. Host setup uses `struct kvm_vcpu_init` with `KVM_ARM_VCPU_HAS_EL2`.

## Control flow
`main()` requires `KVM_CAP_ARM_EL2`, creates one VM, enables EL2 in the vCPU init features, finalizes vCPUs, runs once, and accepts either `UCALL_DONE` or reports guest assertion details. The guest performs ID/EL checks and calls `GUEST_DONE`.

## Dependencies
The file depends on `kvm_util.h`, `processor.h`, `test_util.h`, `ucall.h`, and `<asm/sysreg.h>`. Runtime requires KVM arm64 EL2 support.

## Integration points
It is built by `Makefile.kvm` as `arm64/hello_el2`. It is a small smoke test for the same EL2 vCPU setup path used by more complex EL2 tests.

## Risks
The test encodes nuanced expectations for FEAT_FGT and E2H0 reporting; hardware/KVM ID register behavior changes can require adjustment. It does not stress runtime behavior beyond a single vCPU run.

## Test/build signals
Skip occurs without `KVM_CAP_ARM_EL2`. Pass is `UCALL_DONE`; any `UCALL_ABORT` reports the failed guest assertion.
