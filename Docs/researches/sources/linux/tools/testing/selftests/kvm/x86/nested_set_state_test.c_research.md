# Research: sources/linux/tools/testing/selftests/kvm/x86/nested_set_state_test.c

## Purpose
Tests `KVM_SET_NESTED_STATE` validation for VMX and SVM nested-state structures, including flags, format, size, eVMCS, SMM, and disabled-virtualization cases.

## Important APIs/Data Structures
Uses `struct kvm_nested_state`, VMX/SVM nested headers, `KVM_STATE_NESTED_*` flags, `KVM_CAP_NESTED_STATE`, optional `KVM_CAP_HYPERV_ENLIGHTENED_VMCS`, VMCS12 revision constant, and EFER.SVME.

## Control Flow
Common tests first validate null pointer, undersized state, invalid flags, and run-pending without guest-mode. VMX tests check format, CPUID VMX enablement, vmxon/vmcs PA combinations, eVMCS flag gating, SMM flag rules, alignment, size requirements, invalid VMCS contents outside guest mode, duplicate addresses, and get-state after leaving nested mode. SVM tests check format, VMX-only flags, SVME disabled behavior, GIF flag, VMCB alignment/size only when entering guest mode, and get-state normalization.

## Dependencies
Requires VMX or SVM and nested-state capability; eVMCS paths are conditional.

## Integration Points
Directly targets userspace migration/restore ABI for nested virtualization state.

## Risks
VMCS12 revision must track kernel definition. Validation rules are ABI-sensitive and may need updates with new nested flags.

## Test/Build Signals
Passing means all accepted states succeed and all malformed states fail with expected `EINVAL` or `EFAULT`.
