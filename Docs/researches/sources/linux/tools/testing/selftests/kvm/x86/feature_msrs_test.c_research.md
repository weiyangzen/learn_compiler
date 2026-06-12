# Research: sources/linux/tools/testing/selftests/kvm/x86/feature_msrs_test.c

## Purpose
Validates KVM's feature MSR list ABI, default reset values, writable masks, hidden VMX MSR handling, and the quirk that pre-populates feature MSRs.

## Important APIs/Data Structures
Uses `KVM_CAP_GET_MSR_FEATURES`, `KVM_CAP_DISABLE_QUIRKS2`, `KVM_X86_QUIRK_STUFF_FEATURE_MSRS`, `kvm_get_feature_msr_index_list()`, and `kvm_get_feature_msr()`.

## Control Flow
`main()` obtains the feature MSR list and tests each index. `test_feature_msr()` reads KVM's supported mask, creates a vCPU, verifies the reset value is either the supported mask or zero depending on quirks, writes the supported mask when allowed, and optionally repeats with the stuffing quirk disabled to require zero initialization.

## Dependencies
Depends on KVM feature-MSR ioctls, VMX MSR definitions, and quirk capability support for the second phase.

## Integration Points
Checks consistency between system-scoped feature MSR reporting and vCPU MSR get/set behavior.

## Risks
Some MSRs are deliberately exempt: KVM-controlled fixed bits, hidden VMX MSRs, microcode revision, and AMD DE_CFG quirk behavior. New feature MSRs may need classification.

## Test/Build Signals
Skipped if `KVM_CAP_GET_MSR_FEATURES` is unavailable. Failures are reset-value, write, or quirk-disable mismatches.
