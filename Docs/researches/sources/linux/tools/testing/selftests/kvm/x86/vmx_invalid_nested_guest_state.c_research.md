# Research: sources/linux/tools/testing/selftests/kvm/x86/vmx_invalid_nested_guest_state.c

## Purpose
This nested VMX test verifies that stuffing invalid guest state for active L2 causes the expected nested triple-fault path instead of letting invalid state run.

## Important APIs/Data Structures
The test uses `struct vmx_pages`, `struct kvm_sregs`, and VMCS fields for nested launch. The invalid state is created by setting `sregs.tr.unusable = 1` after L2 exits to userspace on I/O.

## Control Flow
L1 prepares and launches L2. L2 exits to L0 userspace through I/O. Host validates the I/O port, modifies sregs to make TR unusable, and resumes. L1 expects VM-exit reason `EXIT_REASON_TRIPLE_FAULT` and signals `GUEST_DONE`.

## Dependencies
The test requires VMX support and relies on the selftest VMX setup not enabling unrestricted guest for L2.

## Integration Points
It integrates nested VMX execution, userspace I/O exit handling, host sregs mutation, and L1-visible VM-exit reason checks.

## Risks
If unrestricted guest behavior or VMCS defaults change, the invalid-state path can change. The test asserts the selftest library did not enable unrestricted guest.

## Test/Build Signals
Success is the initial L2 I/O exit followed by L1 `UCALL_DONE`. Guest aborts or wrong I/O port fail the test.
