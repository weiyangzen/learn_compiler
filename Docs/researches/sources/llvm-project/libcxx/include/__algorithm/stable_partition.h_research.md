# Research: sources/llvm-project/libcxx/include/__algorithm/stable_partition.h

## Purpose
Implements `std::stable_partition`, partitioning a bidirectional range by predicate while preserving the relative order within true and false groups.

## Important APIs/Data Structures
Important APIs include internal buffer-assisted and in-place stable partition helpers plus public `stable_partition`. Key structures are bidirectional iterators, predicate references, temporary buffers, pair return values, and rotation helpers.

## Control Flow
The algorithm first handles small or already partitioned ranges. When a buffer is available, it moves one side into temporary storage and writes elements back in stable order. Without enough buffer, it recursively stable-partitions halves and combines them with `rotate`, returning the boundary between true and false elements.

## Dependencies
Depends on find/find_if_not style scanning, rotate, temporary buffer/memory construction helpers, iterator operations and traits, pair, predicates, and move utilities.

## Integration Points
Used by `<algorithm>` and depends on `rotate` for the no-buffer merge step. It shares temporary-buffer machinery with `stable_sort` and uninitialized memory helpers.

## Risks
Exception safety around partially constructed buffers is significant. Stability can be broken by incorrect move order or rotate boundaries. Recursive depth and predicate side effects are also important considerations.

## Test/Build Signals
Tests should cover stable relative order, all-true/all-false ranges, bidirectional-only iterators, throwing moves/predicates for cleanup, insufficient buffer paths, and returned partition point.
