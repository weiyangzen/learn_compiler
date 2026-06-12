# Research: sources/linux/tools/testing/selftests/kvm/x86/hyperv_evmcs.c

## Purpose
Exercises Hyper-V Enlightened VMCS operation for nested VMX, including state save/restore, NMI exits, MSR bitmap clean-field handling, direct nested flush hypercalls, synthetic exits, and invalid enlightened vmptrld behavior.

## Important APIs/Data Structures
Uses `struct hyperv_test_pages`, `struct vmx_pages`, eVMCS helpers, VP assist page, partition assist page, `KVM_CAP_NESTED_STATE`, `KVM_CAP_HYPERV_ENLIGHTENED_VMCS`, and Hyper-V nested flush features.

## Control Flow
L1 enables Hyper-V/eVMCS, enters VMX, prepares L2, deliberately tests bad revision handling, then launches L2. Host saves and restores the VM at every sync stage. L1 validates eVMCS pointer persistence, NMI VM-exit, MSR bitmap intercepts with clean fields, direct and synthetic flush paths, and invalid eVMCS vmptrld causing #UD. Host injects NMI after one restore and performs an extra nested-state cycle.

## Dependencies
Requires Intel VMX, nested state, eVMCS, and `HV_X64_NESTED_DIRECT_FLUSH`.

## Integration Points
Broadly covers KVM nested VMX state migration, Hyper-V enlightenment pages, synthetic VM-exit reason handling, exception handlers, and ucall staged orchestration.

## Risks
Very sensitive to nested-state ABI and clean-field semantics. Stage numbering between guest and host must remain synchronized.

## Test/Build Signals
Passing is reaching `UCALL_DONE` after all stage checks and restore cycles.
