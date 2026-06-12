# Research: sources/linux/tools/testing/selftests/kvm/include/arm64/spinlock.h

## Purpose
Declares a minimal AArch64 guest spinlock interface for selftests that need guest-side mutual exclusion.

## Important APIs/data structures
`struct spinlock` contains one integer lock word, and `spin_lock()`/`spin_unlock()` are external routines, likely implemented in architecture guest assembly or support code.

## Control flow
Callers allocate or share a `struct spinlock`, then bracket critical sections with the two declared functions. This header does not define the atomic loop itself.

## Dependencies
No KVM utility dependency is required; the interface is intentionally small and architecture-local.

## Integration points
Guest tests can include this beside `processor.h` and `ucall_common.h` to coordinate multiple vCPUs inside the guest.

## Risks
The lock word layout is ABI with the external implementation. Any mismatch in memory ordering, alignment, or initialization expectations can deadlock multi-vCPU tests.

## Test/build signals
Link failures identify missing arch spinlock implementation; runtime hangs in multi-vCPU tests are the main behavioral signal.
