# Research: sources/linux/arch/x86/mm/pat/memtype_interval.c

## Purpose
This file provides the PAT memtype tracker implementation for non-RAM physical ranges using an interval tree over `struct memtype` records. Its job is to detect conflicting cache-mode aliases and support lookup and debug iteration.

## Important APIs/data structures
- `INTERVAL_TREE_DEFINE(...)` instantiates the augmented rb-tree operations over `struct memtype`.
- `memtype_check_insert()` validates overlaps, optionally normalizes type, and inserts a new reservation.
- `memtype_erase()` removes an exact `[start,end)` reservation.
- `memtype_lookup()` finds the entry covering a PFN-sized address probe.
- `memtype_copy_nth_element()` copies the Nth element for debugfs iteration.
- `memtype_rbroot` is the cached rb-tree root.

## Control flow
- Insertion requests call `memtype_check_conflict()` first.
- Conflict checking scans the first overlapping interval, enforces a single effective type across all overlaps, and returns `-EBUSY` with a descriptive log on mismatch.
- Successful inserts call `interval_insert()`.
- Free paths search overlapping intervals and only remove the exact matching reservation.
- Debug iteration linearly walks the interval iterator order to materialize one copy at a time.

## Dependencies
- Depends on `memtype.h` for `struct memtype` and debug helpers.
- Uses `linux/interval_tree_generic.h` and rb-tree primitives.
- Uses `current->comm` and `current->pid` for conflict diagnostics.

## Integration points
- `memtype.c` owns all policy and locking, while this file supplies the actual non-RAM data structure operations.
- `memtype_copy_nth_element()` is consumed by `memtype.c` seq_file/debugfs code.

## Risks
- The tree permits overlapping entries only when their effective types match; incorrect policy above this layer can still create hard-to-debug `-EBUSY` failures.
- `memtype_erase()` requires an exact range match, so callers must preserve start/end conventions precisely.
- Debug iteration is linear by position and intended only for diagnostics, not performance-sensitive use.

## Test/build signals
- Built only when `CONFIG_X86_PAT` is enabled.
- Operational signals are conflict logs like `conflicting memory types` and successful visibility through the PAT memtype debugfs list.
