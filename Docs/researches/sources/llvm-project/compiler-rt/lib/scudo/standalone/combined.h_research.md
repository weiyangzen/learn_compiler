# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/combined.h

## Purpose
`combined.h` defines the top-level templated Scudo `Allocator<Config, PostInitCallback>`. It combines primary and secondary allocation backends, thread-specific caches, quarantine, chunk headers, optional GWP-ASan sampling, memory tagging, statistics, release-to-OS, and crash-diagnostic ring-buffer support into the allocator surface used by Scudo wrappers.

## Important APIs/data structures
The central API is `Allocator`, with `init`, `allocate`, `deallocate`, `reallocate`, `releaseToOS`, `iterateOverChunks`, `setOption`, `getUsableSize`, `getAllocSize`, and crash metadata getters. `QuarantineCallback` bridges quarantined chunks back into the size-class allocator. `AllocationRingBuffer` stores allocation/deallocation stack hashes, thread IDs, sizes, and pointers for MTE diagnostics. The allocator owns `Primary`, `Secondary`, `Quarantine`, `TSDRegistry`, `Stats`, a random `Cookie`, and option-derived thresholds.

## Control flow
Initialization performs sanity checks, selects checksum support, seeds the cookie, parses flags, loads options, and initializes stats, primary, secondary, and quarantine. Allocation initializes the thread, validates alignment and size, optionally samples GWP-ASan, chooses fill mode, tries the primary size class, falls back to secondary, then initializes chunk headers with or without memory tags. Deallocation validates pointer alignment, chunk state, optional sized/type/alignment checks, then either quarantines or returns the block to primary/secondary. Reallocation grows in place when possible, otherwise allocates-copy-frees.

## Dependencies
This header depends on chunk metadata, flag parsing, `mem_map`, `memtag`, mutexes, options, quarantine, reporting, secondary allocation, size-class allocation, stack depot, tracing, TSDs, and the public `scudo/interface.h`.

## Integration points
Allocator wrappers call its malloc/free/realloc-style methods. Platform memory tagging and ring-buffer data feed `__scudo_get_error_info`. Primary and secondary allocators supply memory; TSD caches supply fast paths; quarantine delays reuse.

## Risks
Header corruption, incorrect tag state, incorrect origin checks, or ring-buffer partial writes can hide or misclassify memory errors. Lock-order mistakes around disable/enable and TSD/quarantine draining can deadlock. Initialization must remain constant-initialization friendly.

## Test/build signals
Builds exercise this heavily through all allocator wrappers. Signals include Scudo unit tests, allocator fuzzing, get-error-info fuzzing, MTE-enabled runs, GWP-ASan builds, and platform builds with/without hardware CRC and memory tagging.
