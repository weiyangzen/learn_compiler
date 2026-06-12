# Research: sources/linux/tools/testing/selftests/kvm/include/s390/sie.h

## Purpose
Carries a userspace copy of `struct kvm_s390_sie_block` and related bit definitions for s390 KVM selftests.

## Important APIs/data structures
`struct kvm_s390_sie_block` is a packed, 512-byte-aligned layout with CPU flags, interception controls, PSW state, guest control registers, interrupt fields, protected virtualization handles, and many SIE control bits.

## Control flow
Tests inspect or print SIE state after KVM exits; this header itself only defines the layout and constants.

## Dependencies
Includes `linux/types.h`.

## Integration points
Used by s390 debug printing and low-level SIE tests that need host-visible run-block interpretation.

## Risks
The struct must stay synchronized with the kernel's `arch/s390/include/asm/kvm_host.h` layout. Offset drift produces misleading debug output or invalid field access.

## Test/build signals
Compile validates field names for selftests; runtime debug dumps and SIE-intercept tests validate layout assumptions.
