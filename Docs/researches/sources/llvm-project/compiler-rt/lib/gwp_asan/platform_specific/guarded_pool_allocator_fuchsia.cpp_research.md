# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/platform_specific/guarded_pool_allocator_fuchsia.cpp

## Purpose
This file implements Fuchsia-specific memory mapping, guarded-pool reservation, PRNG seeding, page-size lookup, and fork handling for `GuardedPoolAllocator`.

## Important APIs/Data Structures
It implements private allocator hooks: `initPRNG`, `map`, `unmap`, `reserveGuardedPool`, `unreserveGuardedPool`, `allocateInGuardedPool`, `deallocateInGuardedPool`, `getPlatformPageSize`, and `installAtFork`. It uses `GuardedPagePoolPlatformData.Vmar`.

## Control Flow
Mapping creates VMOs, names them, maps them with read/write permissions, and closes handles. Guarded-pool reservation allocates a VMAR; slot allocation maps a VMO at a specific offset; slot deallocation unmaps that region. Failures call `checkWithErrorCode`.

## Dependencies
It depends on the allocator header, utilities, Zircon process/syscall APIs, and string/assert helpers.

## Integration Points
The generic allocator calls these methods through private declarations in `guarded_pool_allocator.h`. Fuchsia platform data is declared in the matching header.

## Risks
Handle lifetime and VMAR offset correctness are critical. Mapping permissions differ from POSIX `mprotect` behavior, so recoverable mode and exact unmap pairs must remain aligned with generic allocator expectations.

## Test/Build Signals
Fuchsia builds and allocator tests validate these hooks. `installAtFork()` is intentionally empty because POSIX fork semantics do not apply.
