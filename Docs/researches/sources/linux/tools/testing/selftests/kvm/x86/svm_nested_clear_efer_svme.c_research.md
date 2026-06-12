# Research: sources/linux/tools/testing/selftests/kvm/x86/svm_nested_clear_efer_svme.c

## Purpose
This nested SVM test verifies that clearing `EFER.SVME` inside L2 causes shutdown rather than allowing execution to continue. It is a focused negative test for nested SVM architectural state validation.

## Important APIs/Data Structures
The test uses `struct svm_test_data`, `generic_svm_setup()`, `run_guest()`, and `MSR_EFER` with the `EFER_SVME` bit.

## Control Flow
L1 sets up and runs L2. L2 asserts `EFER.SVME` is initially set, clears it with `wrmsr(MSR_EFER, ...)`, and should never continue. The host runs the vCPU once and expects `KVM_EXIT_SHUTDOWN`.

## Dependencies
The test requires SVM support and nested SVM setup helpers.

## Integration Points
It integrates guest MSR writes, nested SVM execution, and KVM shutdown exit propagation to userspace.

## Risks
The expected behavior is intentionally fatal; any path that intercepts or tolerates the MSR write would change the exit signature.

## Test/Build Signals
The only passing signal is `KVM_EXIT_SHUTDOWN`. Guest assertions after clearing SVME are unreachable failure guards.
