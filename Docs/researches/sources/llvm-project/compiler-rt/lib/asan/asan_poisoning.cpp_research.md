# Research: sources/llvm-project/compiler-rt/lib/asan/asan_poisoning.cpp

## Purpose
Implements ASan shadow-memory poisoning APIs used by the runtime, compiler instrumentation, user interfaces, stack-use-after-scope handling, C++ array cookies, unaligned access helpers, and contiguous-container annotations.

## Important APIs/Data Structures
`PoisonRecord` history is stored in a `RingBuffer<PoisonRecord>` guarded by `poison_records_mutex`. `ShadowSegmentEndpoint` captures the shadow byte, offset, and value for unaligned region endpoints. Key exports include `__asan_poison_memory_region`, `__asan_unpoison_memory_region`, `__asan_region_is_poisoned`, `__asan_set_shadow_*`, stack poison/unpoison APIs, container annotation/copy/verify APIs, and intra-object redzone APIs.

## Control Flow
User poisoning records a stack and thread id, then conservatively updates shadow bytes while preserving ASan granule invariants. Unpoisoning progressively clears only bytes that can be safely made addressable. Container annotation validates bounds, fixes unaligned storage ends, and poisons/unpoisons shadow granules for vector-like or deque-like storage. Copy helpers either memmove shadow bytes or fall back to byte-by-byte copying when alignment or overlap requires it.

## Dependencies
Depends on `asan_report.h` for bad-parameter reports, `asan_stack.h` for stack capture, ASan mapping helpers for `MemToShadow`, sanitizer atomics, flags, libc wrappers, ring buffer, and StackDepot.

## Integration Points
Allocator, stack instrumentation, container-aware standard library annotations, LSan's `WordIsPoisoned`, and compiler-emitted `__asan_set_shadow_*` calls all integrate here.

## Risks
Shadow granule edge cases are subtle, especially for unaligned storage and partially addressable bytes. Incorrect poisoning can produce false positives or false negatives. Poison history introduces locking and stack capture overhead when enabled.

## Test/Build Signals
Tests should exercise user poisoning, partial granules, stack use-after-scope, array cookies, container shrink/grow/copy, overlapping annotation copies, and disabled `detect_container_overflow`/`allow_user_poisoning` flags.
