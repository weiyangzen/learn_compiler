# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/sanitizer_quarantine_test.cpp

## Purpose
This test validates sanitizer quarantine batch and cache merging behavior used by allocators to delay reuse of freed chunks.

## Important APIs/Data Structures
It defines `QuarantineCallback`, `QuarantineCache<QuarantineCallback>`, fake pointer/block-size constants, and uses quarantine `Batch` objects managed inside the cache. Callback methods count recycled bytes and deallocations.

## Control Flow
Tests create batches and caches, enqueue fake chunks, merge batch lists under empty, single-batch, small-batch, too-large, and many-batch scenarios, then deallocate caches while checking callback counters and size accounting.

## Dependencies
The file depends on sanitizer common/quarantine headers, GoogleTest, and `stdlib.h`.

## Integration Points
Quarantine logic is central to AddressSanitizer-style allocators and Scudo-like delayed reuse policies. Correct batch merging affects memory overhead and security behavior.

## Risks
The test uses fake pointers and fixed block sizes, so it verifies metadata behavior rather than real allocation lifetime. Boundary assumptions depend on current quarantine batch size thresholds.

## Test/Build Signals
Passing indicates quarantine cache merging, batch recycling, and callback accounting work for the covered edge cases.
