# Research: sources/linux/tools/testing/selftests/kvm/x86/svm_nested_shutdown_test.c

## Purpose
This test ensures an unintercepted shutdown in nested SVM L2 does not crash the host and exits cleanly to userspace as a shutdown.

## Important APIs/Data Structures
It uses `struct svm_test_data`, the nested VMCB intercept bitmap, and the guest IDT. L1 clears `INTERCEPT_SHUTDOWN` and marks IDT entries for `#UD`, `#NP`, and `#DF` not present.

## Control Flow
L2 executes `ud2`. L1 has configured invalid IDT entries so exception delivery cascades into double fault and shutdown, without intercepting shutdown. Host runs once and expects `KVM_EXIT_SHUTDOWN`.

## Dependencies
The file requires SVM support and selftest nested SVM helpers.

## Integration Points
It integrates nested SVM exception injection, guest IDT state, shutdown intercept configuration, and KVM exit reporting.

## Risks
The test depends on a precise exception cascade. Changing IDT setup, intercept bits, or guest exception delivery can alter the final exit.

## Test/Build Signals
Success is `KVM_EXIT_SHUTDOWN`. Reaching L1 after `run_guest()` is treated as a guest assertion failure.
