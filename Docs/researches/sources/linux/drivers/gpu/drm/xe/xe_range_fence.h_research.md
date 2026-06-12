# Research: sources/linux/drivers/gpu/drm/xe/xe_range_fence.h

## Purpose
Defines range-fence data structures and public APIs for address conflict tracking.

## Important APIs/Data Structures
- `struct xe_range_fence_ops` supplies an optional `free` callback.
- `struct xe_range_fence` stores interval tree node, range, fence, callback, deferred-free link, and ops.
- `struct xe_range_fence_tree` stores the cached interval tree root and deferred cleanup list.
- Declares insertion, iteration, init, and fini helpers.

## Control Flow
No executable control flow is present. The header describes the lifecycle: initialize a tree, insert range fences tied to DMA fences, iterate overlapping ranges, and finalize to remove outstanding entries.

## Dependencies
Includes DMA fence, rbtree, and Linux types headers.

## Integration Points
Consumed by any Xe subsystem needing fence-protected range tracking.

## Risks
Callers must respect inclusive `last`/`end` semantics and provide storage for `struct xe_range_fence` unless using ops that free it. External locking expectations are not encoded in the type.

## Test/Build Signals
Compiler coverage checks users against the declared API; behavior is validated through the implementation in `xe_range_fence.c`.
