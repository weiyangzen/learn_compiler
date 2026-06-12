# Research: sources/linux/tools/testing/selftests/kvm/x86/svm_vmcall_test.c

## Purpose
This focused nested SVM test verifies handling of `VMMCALL`/`vmcall` from L2 under SVM. It checks that the expected nested exit reaches L1 and that the guest completes cleanly.

## Important APIs/Data Structures
The test uses `struct svm_test_data`, `generic_svm_setup()`, `run_guest()`, and the VMCB `control.exit_code`, expected to report `SVM_EXIT_VMMCALL`.

## Control Flow
L1 sets up L2 with a small stack and runs it. L2 executes the hypercall instruction and exits. L1 asserts the VMCB exit code is `SVM_EXIT_VMMCALL` and signals `GUEST_DONE`; host reports any guest assertion.

## Dependencies
The test requires SVM support and selftest nested SVM allocation.

## Integration Points
It integrates nested SVM instruction intercept/exit reporting with the standard KVM ucall completion path.

## Risks
Because this is a minimal test, it mainly catches gross regressions in nested VMMCALL decode/exit handling. It does not validate payload registers or alternate intercept configurations.

## Test/Build Signals
Pass is `UCALL_DONE` after the exit-code assertion. Skip occurs without SVM.
