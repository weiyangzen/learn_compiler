# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_quarantine.h

## Purpose
This header implements the sanitizer quarantine used to delay reclamation of freed memory, primarily for ASan. The design balances per-thread buffering with a global FIFO-style cache so recent frees remain poisoned long enough to catch use-after-free bugs.

## Important APIs/Data Structures
`QuarantineBatch` groups many quarantined pointers plus aggregate byte accounting. `Quarantine<Callback, Node>` exposes `Init`, `Put`, `Drain`, `DrainAndRecycle`, and `PrintStats`; `QuarantineCache<Callback>` stores batch lists and supports `Enqueue`, `Transfer`, `DequeueBatch`, and `MergeBatches`.

## Control Flow
`Put` either sends a node through `Callback::PreQuarantine` into the thread cache or bypasses quarantine with `RecyclePassThrough`. Once the local cache exceeds `max_cache_size`, `Drain` moves batches under `cache_mutex_` into the global cache and, if the global size exceeds the limit, `Recycle` extracts old batches, optionally merges underfilled ones, then `DoRecycle` calls `Callback::Recycle` on each node and `Callback::Deallocate` on the batch itself.

## Dependencies
The code depends on sanitizer atomics, intrusive lists, spin mutexes, and a callback protocol that supplies allocation, recycling, and deallocation primitives. It also relies on `Printf`, `PREFETCH`, and cache-line constants from the common runtime.

## Integration Points
Allocator implementations instantiate the template with tool-specific callback objects and node types. Runtime flags can adjust the global and thread-local limits through `Init`, changing the memory-vs-detection tradeoff without changing allocator code.

## Risks
Accounting uses relaxed loads/stores rather than a single atomic RMW discipline, so the code assumes coarse-grained mutex synchronization around transfers rather than precise lock-free counters. The merge heuristic is tuned for overhead reduction, but if callback logic or size accounting is wrong, reclamation pressure or memory retention can become misleading.

## Test/Build Signals
This is a header-only template with a compile-time `COMPILER_CHECK` limiting batch size to 8 KiB. Useful runtime signals are `PrintStats` output and whether changing quarantine sizes actually changes retention and recycling behavior.
