# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/tests/quarantine_test.cpp

## Purpose
This file validates Scudo quarantine batch, cache, and global quarantine behavior using a fake pointer and callback-backed allocation/deallocation.

## Important APIs/Data Structures
Key types are `scudo::QuarantineBatch`, `scudo::GlobalQuarantine<QuarantineCallback, void>`, and its `CacheT`. `QuarantineCallback` implements `recycle`, `allocate`, and `deallocate`. Helpers use `CacheT::init`, `enqueue`, `transfer`, `mergeBatches`, `dequeueBatch`, `getSize`, and `GlobalQuarantine::init`, `put`, `drainAndRecycle`, `getStats`, `getMaxSize`, and `getCacheSize`.

## Control Flow
Batch tests check merging, size accounting, count reset, and full-batch refusal. Cache tests cover empty merge, single-batch no-op, small-batch coalescing, too-large refusal, and many one-item batches compressed into a small number of full batches. Global tests fill a cache until draining must occur, then drain and recycle. Threaded tests start 32 pthreads, each populating its own cache through one global quarantine.

## Dependencies
The file includes `quarantine.h`, the unit test shim, `<pthread.h>`, and `<stdlib.h>`. The callback uses libc `malloc`/`free` to allocate quarantine batch storage.

## Integration Points
Quarantine delays recycling of freed chunks in combined allocator configurations and wrapper tests. These tests validate size accounting and transfer semantics that protect double-free/use-after-free detection behavior.

## Risks
The fake pointer means tests do not verify actual allocator chunk headers or memory poisoning. Threaded coverage exercises concurrent global quarantine insertion but not all allocator integration paths. Size constants are tuned to force draining and may need adjustment if batch sizing changes.

## Test/Build Signals
Passing tests confirm quarantine batch accounting, merge behavior, global capacity enforcement, draining, and multithreaded population remain coherent. Failure stats are printed for global quarantine tests when assertions fail.
