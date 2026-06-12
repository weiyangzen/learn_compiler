# Research: sources/linux/tools/testing/selftests/kvm/include/s390/ucall.h

## Purpose
Provides the s390x backend for common KVM selftest ucalls.

## Important APIs/data structures
`UCALL_EXIT_REASON` is `KVM_EXIT_S390_SIEIC`; `ucall_arch_init()` is a no-op; `ucall_arch_do_ucall()` executes `diag 0,%0,0x501` with the ucall address.

## Control flow
Common guest ucall code passes the payload address through the DIAGNOSE 0x501 instruction, causing a SIE instruction interception exit to userspace.

## Dependencies
Includes `kvm_util.h` for address types and KVM exit constants.

## Integration points
Used by `ucall_common.h` for s390x guest synchronization and assertions.

## Risks
DIAG 0x501 is also described as normally used for breakpoints; tests must expect this specific interception reason and payload register convention.

## Test/build signals
Guest `GUEST_SYNC()` or `GUEST_DONE()` should produce `KVM_EXIT_S390_SIEIC`.
