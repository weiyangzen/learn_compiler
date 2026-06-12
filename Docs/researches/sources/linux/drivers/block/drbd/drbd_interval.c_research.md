# Research: sources/linux/drivers/block/drbd/drbd_interval.c

## Purpose
This file implements DRBD's augmented interval tree for tracking sector ranges of active requests. Its main job is to support efficient insertion, removal, containment checks, and overlap search over in-flight I/O regions so higher-level DRBD code can detect conflicts and coordinate request ordering.

## Important APIs/Data Structures
- `interval_end(struct rb_node *node)`: returns the cached subtree maximum end sector for an interval node.
- `NODE_END(node)`: computes an interval's end sector from `sector + (size >> 9)`.
- `RB_DECLARE_CALLBACKS_MAX(...)`: defines augmentation callbacks so each subtree caches the maximum covered end sector.
- `drbd_insert_interval(struct rb_root *root, struct drbd_interval *this)`: inserts a node while maintaining augmented `end` values.
- `drbd_contains_interval(...)`: membership test using `(sector, pointer)` ordering without dereferencing an invalid candidate interval until a match is structurally located.
- `drbd_remove_interval(...)`: erases an interval if it is currently linked.
- `drbd_find_overlap(...)`: finds the leftmost interval overlapping `[sector, sector + size)`.
- `drbd_next_overlap(...)`: walks forward from a known overlap to additional overlapping intervals.

## Control Flow
- Insertion:
  1. Compute `this_end` from byte size converted to sectors.
  2. Walk the RB tree comparing first by start sector, then by pointer address to disambiguate equal starts.
  3. While descending, expand ancestor `end` values when the new interval extends farther right.
  4. Link the node and call `rb_insert_augmented()`.
- Containment:
  1. Descend by `(sector, pointer)` ordering.
  2. Return `true` only on exact pointer match at the expected start sector.
- Removal:
  1. Skip if the node has already been cleared, preventing repeated erase loops.
  2. Use `rb_erase_augmented()` so cached subtree maxima are repaired.
- Overlap search:
  1. Convert byte `size` to interval end sector.
  2. Prefer the left subtree if its cached max end proves an overlap could exist there.
  3. Otherwise test the current node for interval intersection.
  4. Only move right when the queried start sector is at or past the current node's start.
  5. Stop early when no remaining subtree can overlap.
- `drbd_next_overlap()` then advances with `rb_next()`, returning only intervals whose start is still before the query end and whose own end exceeds the query start.

## Dependencies
- `<linux/rbtree_augmented.h>` for augmented-tree maintenance.
- `<asm/bug.h>` for `BUG_ON()` alignment assertions.
- `drbd_interval.h` for the interval type and public declarations.

## Integration Points
- Consumed by DRBD request tracking structures declared in `drbd_int.h`, especially `struct drbd_request::i` and `struct drbd_peer_request::i`.
- Supports the `read_requests` and `write_requests` RB roots embedded in `struct drbd_device` in `drbd_int.h`.
- Enables wait/conflict code that pairs interval scans with `drbd_wait_misc()` from `drbd_main.c`.
- The pointer-based tiebreaker means callers can maintain multiple same-start intervals, which matters for concurrent local and peer requests sharing a sector boundary.

## Risks
- The code assumes `size` is always 512-byte aligned; violations trigger `BUG_ON()` and would crash the kernel rather than fail gracefully.
- End-sector arithmetic is done with `size >> 9`; a wrong caller-side unit would silently corrupt overlap logic.
- `drbd_insert_interval()` updates `here->end` during descent before the augmented insertion helper runs. That is intentional, but bugs in future edits could desynchronize cached maxima and produce missed overlaps.
- Ordering equal-start intervals by pointer address is valid only while node object identity remains stable; callers must not move/copy active interval objects.

## Test/Build Signals
- The file is small and self-contained, so compilation exercises all exported functions.
- Kernel RB augmentation macros enforce tight coupling between `struct drbd_interval` layout and the callback declaration; structure drift will fail to compile.
- The explicit alignment assertions provide strong runtime diagnostics in debug and production kernels when callers violate the byte-to-sector contract.
