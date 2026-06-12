# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_deadlock_detector2.cpp

## Purpose
This file implements deadlock-detector backend version 2 using adjacency lists instead of a dense NxN bit matrix. It trades the shared graph template for a more local per-mutex link structure and a DFS-style cycle search.

## Important APIs/Data Structures
`DDPhysicalThread` carries the pending report plus large `visited`, `pending`, and `path` work buffers. `DDLogicalThread` stores a fixed nesting stack of held mutex ids and stack ids. `MutexState` holds a `StaticSpinMutex`, a sequence number, and up to `kMaxLink` outgoing `Link` entries. The backend `DD` also owns a two-level `mutex` table, a `free_id` cache, and an `id_gen` allocator.

## Control Flow
Mutex ids are allocated lazily via `allocateId`. `MutexBeforeLock` records the new mutex in the logical thread's nesting stack, then for every previously held mutex updates or appends a link to the new target. If any fresh link was added and the target mutex already has outgoing links, `CycleCheck` performs a stack-based traversal through `pending` links, validating `seq` values to ignore stale states. On success, `Report` copies the traversed path into `DDReport`. `MutexAfterLock`, `MutexBeforeUnlock`, and `MutexDestroy` manage ownership, recursion, removal from the nesting stack, and id recycling.

## Dependencies
The implementation depends on the abstract deadlock-detector interface, common sanitizer utilities, mmap/internal allocation, placement new, and spin mutex primitives.

## Integration Points
This backend is selected when `SANITIZER_DEADLOCK_DETECTOR_VERSION == 2`. The runtime still talks to it through `DDetector`, but the internal report contents and limits differ materially from version 1.

## Risks
The file hard-codes several limits: `kMaxNesting = 64`, `kMaxLink = 8` outgoing links per mutex state, and `kMaxMutex = 1024 * 1024`. Comments note additional edge cases, including stale-link handling gaps and the possibility that the `pending` worklist can exceed `kMaxMutex`. Report payloads also use internal ids in `mtx_ctx0`/`mtx_ctx1` rather than the richer mutex user context used by version 1.

## Test/Build Signals
Compilation is gated by detector version 2. The file contains dense verbose logging with `VPrintf(2/3, ...)`, which is a useful runtime signal when validating link creation and cycle discovery behavior.
