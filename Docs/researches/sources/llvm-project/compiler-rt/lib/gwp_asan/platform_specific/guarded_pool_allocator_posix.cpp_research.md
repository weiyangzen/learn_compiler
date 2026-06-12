# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/platform_specific/guarded_pool_allocator_posix.cpp

## Purpose
This file implements POSIX memory mapping, guarded-pool protection, PRNG seeding, page-size lookup, and fork handlers for `GuardedPoolAllocator`.

## Important APIs/Data Structures
It implements `initPRNG`, `map`, `unmap`, `reserveGuardedPool`, `unreserveGuardedPool`, `allocateInGuardedPool`, `deallocateInGuardedPool`, `getPlatformPageSize`, and `installAtFork`. Android-only `MaybeSetMappingName` labels VMAs.

## Control Flow
Normal metadata mappings use read/write anonymous `mmap`. Guarded pools are reserved as `PROT_NONE`, slots are enabled with `mprotect(PROT_READ|PROT_WRITE)`, and deallocated slots are replaced with fixed `PROT_NONE` mappings to release RSS. At-fork handlers disable and re-enable the singleton allocator around `fork()`.

## Dependencies
It depends on allocator/common/TLS/utilities headers, POSIX `mmap`, `munmap`, `mprotect`, `pthread_atfork`, `sysconf`, time, errno, and Android `prctl` when available.

## Integration Points
This is the default platform backend listed in the GWP-ASan CMake runtime sources. The generic allocator relies on it for all page-permission transitions.

## Risks
`MAP_FIXED` deallocation must exactly match prior slot mappings. Fork handler registration is singleton-oriented and assumes `getSingleton()` state. PRNG seeding with time plus thread ID is lightweight, not cryptographic.

## Test/Build Signals
POSIX allocator tests exercise allocation, deallocation, crash recovery, slot reuse, and fork-safe locking indirectly.
