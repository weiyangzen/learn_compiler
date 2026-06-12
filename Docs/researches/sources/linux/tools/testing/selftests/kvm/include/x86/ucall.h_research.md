# Research: sources/linux/tools/testing/selftests/kvm/include/x86/ucall.h

## Purpose
Provides the x86 backend declaration for common KVM selftest ucalls.

## Important APIs/data structures
`UCALL_EXIT_REASON` is `KVM_EXIT_IO`; `ucall_arch_init()` is a no-op in this header. The actual ucall instruction path is supplied by common or implementation code outside this header.

## Control flow
Guest ucall operations produce an I/O exit, which host code decodes through common ucall helpers.

## Dependencies
Includes `kvm_util.h`.

## Integration points
Included by `ucall_common.h` for x86 builds and used by most x86 guest tests.

## Risks
The header exposes only init and exit reason; consumers must rely on linked implementation for `ucall_arch_do_ucall()` and payload retrieval.

## Test/build signals
Guest `GUEST_SYNC()`, `GUEST_PRINTF()`, and `GUEST_DONE()` should produce `KVM_EXIT_IO`.
