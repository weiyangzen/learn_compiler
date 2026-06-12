# Research: sources/linux/tools/testing/selftests/kvm/x86/nested_invalid_cr3_test.c

## Purpose
Verifies L1 cannot successfully enter L2 with an invalid CR3, and can enter L2 after restoring a valid CR3.

## Important APIs/Data Structures
Uses nested VMX/SVM helpers, `GUEST_CR3`, `SVM_EXIT_ERR`, `EXIT_REASON_FAILED_VMENTRY`, `EXIT_REASON_INVALID_STATE`, and `EXIT_REASON_VMCALL`.

## Control Flow
L1 sets up L2, saves the valid CR3, writes all-ones as invalid CR3, and attempts nested entry. SVM expects `SVM_EXIT_ERR`; VMX expects a failed VM-entry exit reason with invalid-state. L1 then restores the saved CR3 and launches L2 again, expecting L2's `vmcall`/`vmmcall` exit. Host loops over ucalls until done.

## Dependencies
Requires VMX or SVM nested support.

## Integration Points
Tests nested entry validation for guest CR3 in both VMCS and VMCB flows.

## Risks
The all-ones CR3 must remain invalid under the tested mode. Architecture differences are handled by separate expected exit codes.

## Test/Build Signals
Passing means invalid entry fails and valid entry reaches the expected nested call exit before `UCALL_DONE`.
