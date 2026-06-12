# Research: sources/linux/drivers/block/drbd/drbd_interval.h

## Purpose
This header defines DRBD's interval-tree node type and the minimal API for indexing in-flight I/O ranges by sector. It gives other DRBD components a uniform way to represent a byte-sized request as a red-black-tree interval and to iterate overlapping requests for conflict detection, request serialization, and wait handling.

## Important APIs/Data Structures
- `struct drbd_interval`: embeds `struct rb_node rb`, start sector `sector`, augmented subtree maximum `end`, byte length `size`, and state bits `local`, `waiting`, and `completed`. `partially_in_al_next_enr` carries progress state for partially successful activity-log admission.
- `drbd_clear_interval()`: resets the embedded RB node so callers can safely reuse or detect an unlinked interval.
- `drbd_interval_empty()`: checks whether the interval is currently linked into a tree.
- Exported search/update API:
  - `drbd_insert_interval()`
  - `drbd_contains_interval()`
  - `drbd_remove_interval()`
  - `drbd_find_overlap()`
  - `drbd_next_overlap()`
- `drbd_for_each_overlap(...)`: convenience macro that expands to repeated overlap search plus `rb_next()` traversal.

## Control Flow
The header itself contains no complex runtime flow, but it defines the lifecycle expected by users:
1. Initialize or clear a `struct drbd_interval`.
2. Populate `sector` and byte `size`.
3. Insert it into an RB root.
4. Probe for conflicting ranges via `drbd_find_overlap()` / `drbd_for_each_overlap(...)`.
5. Remove it when the request finishes.

The presence of `waiting` and `completed` bits shows that callers may use the same node both for structural indexing and for request-state coordination while a request remains in a tree.

## Dependencies
- Linux RB-tree primitives from `<linux/rbtree.h>`.
- Sector type definitions from `<linux/types.h>`.
- The implementation in `drbd_interval.c`, which provides the augmented-tree behavior promised by the declarations here.

## Integration Points
- Included by `drbd_int.h`, making interval support part of DRBD's core internal object model.
- Embedded directly in `struct drbd_request` and `struct drbd_peer_request` in `drbd_int.h`, so both local and peer-originated I/O can participate in overlap tracking.
- Used together with `drbd_wait_misc()` from `drbd_main.c`, which sets `i->waiting` on an interval while a blocked request waits for progress.
- The `partially_in_al_next_enr` field explicitly ties interval objects to activity-log admission logic declared in `drbd_int.h` (`drbd_al_begin_io_nonblock()` and related helpers).

## Risks
- `size` is stored in bytes while `sector`/`end` are stored in sectors; callers must preserve 512-byte alignment assumptions or the implementation-side `BUG_ON()` checks will fire.
- The `completed` bit is advisory only; misuse by callers could leave stale intervals visible to conflict scans.
- Because `drbd_for_each_overlap(...)` relies on tree ordering and `drbd_next_overlap()`, callers must not mutate tree membership during iteration without care.

## Test/Build Signals
- The header is protected by `__DRBD_INTERVAL_H` and is small enough to be widely included without introducing code generation on its own.
- Its API is type-coupled to `drbd_interval.c`; build failures would appear quickly if structure members or function signatures drift.
- The inline helpers rely on standard RB-tree macros, so compile-time coverage comes from any translation unit that includes `drbd_int.h` or this header directly.
