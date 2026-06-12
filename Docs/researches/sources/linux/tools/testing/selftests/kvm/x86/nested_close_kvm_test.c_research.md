# Research: sources/linux/tools/testing/selftests/kvm/x86/nested_close_kvm_test.c

## Purpose
Verifies that closing/exiting a KVM userspace process while an L2 guest is active and file descriptors remain open does not cause bad kernel behavior.

## Important APIs/Data Structures
Uses nested VMX/SVM helpers, `PORT_L0_EXIT`, `prepare_vmcs()`, `generic_svm_setup()`, and direct port I/O from L2.

## Control Flow
L1 enters either VMX or SVM nested guest mode and launches L2. L2 executes port input on `PORT_L0_EXIT`, forcing an exit all the way to L0/userspace. Host loops until it sees that port I/O, then intentionally ends without explicitly freeing the VM in the shown source path, modeling process teardown with active nested resources.

## Dependencies
Requires VMX or SVM nested virtualization support.

## Integration Points
Targets KVM cleanup paths for nested vCPU state, open VM/vCPU file descriptors, and active L2 execution state.

## Risks
It is primarily a teardown robustness test and has few positive assertions beyond reaching the L0 exit.

## Test/Build Signals
Passing means the process exits normally after receiving the expected I/O exit from L2.
