# Research: sources/linux/tools/testing/selftests/kvm/x86/triple_fault_event_test.c

## Purpose
This test validates `KVM_CAP_X86_TRIPLE_FAULT_EVENT`, including injecting a pending triple-fault event while L2 is active under either VMX or SVM.

## Important APIs/Data Structures
The key ABI is `struct kvm_vcpu_events`, specifically `KVM_VCPUEVENT_VALID_TRIPLE_FAULT` and `events.triple_fault.pending`. Nested state uses either `struct vmx_pages` or `struct svm_test_data`.

## Control Flow
L2 performs an I/O access to exit to L0 userspace. The host fetches vCPU events, marks triple fault pending, sets `immediate_exit`, completes the I/O, verifies the event is still pending, and runs again. VMX expects L1 to see `EXIT_REASON_TRIPLE_FAULT` and complete; SVM expects `KVM_EXIT_SHUTDOWN`.

## Dependencies
The test requires VMX or SVM and `KVM_CAP_X86_TRIPLE_FAULT_EVENT`.

## Integration Points
It integrates nested guest execution, userspace I/O completion, vCPU event injection, and architecture-specific triple-fault exit behavior.

## Risks
VMX and SVM deliberately differ in final reporting. The test depends on correctly completing the pending I/O with `vcpu_run_complete_io()` before re-entering.

## Test/Build Signals
Success is either VMX `UCALL_DONE` or SVM `KVM_EXIT_SHUTDOWN` after event injection. Unexpected I/O port or event state is a failure.
