# Research: sources/linux/tools/testing/selftests/kvm/x86/userspace_io_test.c

## Purpose
This test verifies KVM userspace I/O exits for repeated string input instructions, including robustness when userspace mutates RCX between exits. It primarily guards against buffer overflow or bad count handling.

## Important APIs/Data Structures
The test uses `KVM_EXIT_IO`, `run->io.port`, `run->io.data_offset`, and `struct kvm_regs`. Guest code executes `rep insb` from port `0x80` into an 8192-byte buffer.

## Control Flow
Guest code performs special `rep insb` cases with counts 2 and 3, then a full 8192-byte input and validates the buffer is filled with `0xaa`. Host runs until each I/O exit, verifies the port, changes RCX from 2 to 1 or from 3 to 8192 for special cases, fills the I/O data buffer, and resumes until `UCALL_DONE`.

## Dependencies
The test depends on KVM x86 I/O exit batching, selftest register helpers, and guest ucall reporting.

## Integration Points
It integrates port I/O exits, guest register modification, and KVM's string-I/O copy buffer.

## Risks
The count manipulation deliberately abuses KVM's internal batching behavior and is not treated as ABI. The assertion is that KVM remains robust, not that modified counts have architecturally meaningful I/O semantics.

## Test/Build Signals
Success is guest completion with the final buffer filled correctly. Failures are unexpected port, guest assertion, or unexpected ucall.
