# Research: sources/gcc/libsanitizer/tsan/tsan_sync.h

## Purpose
Declares the synchronization metadata model for ThreadSanitizer, including mutex flags, `SyncVar`, and the `MetaMap` that maps user addresses to sync and heap metadata.

## Important APIs/Data Structures
- Key types: `MutexFlags`, `SyncVar`, `MetaMap`, `MemoryStats`.
- Key APIs/symbols: `IsFlagSet`, `SetFlags`, `UpdateFlags`, `GetSyncOrCreate`, `GetSyncIfExists`.
- Key macros/constants: `TSAN_SYNC_H`.

## Control Flow
The header mostly defines state and inline flag operations rather than runtime algorithms. It establishes what a sync object remembers: creation site, owner, recursion, vector clocks, deadlock detector handle, and linking in the meta map.

## Dependencies
Visible source dependencies: `"sanitizer_common/sanitizer_atomic.h"`, `"sanitizer_common/sanitizer_common.h"`, `"sanitizer_common/sanitizer_deadlock_detector_interface.h"`, `"tsan_defs.h"`, `"tsan_dense_alloc.h"`, `"tsan_shadow.h"`, `"tsan_vector_clock.h"`. Important compile/runtime gates: `TSAN_SYNC_H`.

## Integration Points
This header is shared by the mutex/atomic runtime, heap metadata code, and deadlock detector integration. It also couples `tsan_shadow`, `tsan_vector_clock`, and the dense allocator used for metadata slabs.

## Risks
Layout drift in `SyncVar` or flag misuse can subtly break lock-state tracking and deadlock detection. The comments around `FreeBlock` and `ResetClocks` also show that some operations are only safe under strict thread-slot and stop-the-world conditions.

## Test/Build Signals
The direct build signal is that all TSan runtime units agree on `SyncVar` and `MetaMap`. Runtime validation comes from lock-order, deadlock, and synchronization-heavy race tests.
