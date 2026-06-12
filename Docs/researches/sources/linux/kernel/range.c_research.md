# Research: sources/linux/kernel/range.c

## Purpose

`range.c` provides small utility routines for adding, merging, subtracting, cleaning, and sorting arrays of `struct range` intervals.

## Important APIs and Data Structures

- `struct range` entries carry `start` and `end` bounds.
- `add_range()` appends a non-empty interval if capacity remains.
- `add_range_with_merge()` merges overlapping or touching-compatible intervals before appending.
- `subtract_range()` removes an interval from every occupied slot, splitting ranges if a spare slot exists.
- `clean_sort_range()` compacts non-empty ranges to the front and sorts them by start.
- `sort_range()` sorts a known count of ranges.

## Control Flow

Adding ignores empty or inverted intervals where `start >= end`. The merge add path scans existing ranges, combines any range with overlap/common boundary semantics, removes merged entries by `memmove()`, and finally appends the combined interval. Subtraction scans all slots and handles full deletion, left trim, right trim, and interior split cases. Interior splits allocate the first empty slot for the right-hand remainder and log an error if no slot is available.

Cleaning first moves non-empty entries forward from the end of the array into empty holes, counts the occupied prefix, then sorts that prefix using `sort()`. `sort_range()` is the direct sort-only helper.

## Dependencies

This file depends on `linux/range.h`, `sort()`, min/max helpers, `memmove()`, and `pr_err()` for split-capacity failures.

## Integration Points

Kernel memory/resource setup code can use these helpers to manage fixed-size interval arrays before handing them to lower-level allocators or architecture code. The API assumes callers own synchronization and capacity management.

## Risks

The helpers use `end == 0` as the empty-slot marker, so ranges ending at zero cannot be represented as occupied. `subtract_range()` may silently keep an unsplit remainder if no spare slot exists, aside from an error log. Callers must understand that intervals with `start >= end` are ignored and that merge behavior treats `common_start > common_end` as no merge.

## Test and Build Signals

Build requires generic kernel sort and range definitions. Unit-level signals include adding until capacity, merging overlapping/adjacent cases, subtracting full/left/right/middle spans, verifying split failure logs when full, and confirming `clean_sort_range()` returns the occupied sorted count with empty slots zeroed after the prefix.
