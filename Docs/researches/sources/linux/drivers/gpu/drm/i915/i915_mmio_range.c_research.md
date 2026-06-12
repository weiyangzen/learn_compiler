# Research: sources/linux/drivers/gpu/drm/i915/i915_mmio_range.c

## Purpose
This file implements a small helper for checking whether an MMIO address belongs to a sentinel-terminated range table.

## Important APIs and Data Structures
The only function is `i915_mmio_range_table_contains(u32 addr, const struct i915_mmio_range *table)`. It consumes arrays of `struct i915_mmio_range` from the companion header.

## Control Flow
The function iterates until it finds an entry with both `start` and `end` equal to zero. For each range, it returns true when `addr >= start && addr <= end`; otherwise it advances to the next entry and returns false at the sentinel.

## Dependencies
It depends only on `i915_mmio_range.h` and Linux integer types included there.

## Integration Points
Other i915 MMIO validation or classification code can use this helper for shadow tables, MCR tables, or other register-range lists.

## Risks
The sentinel design means a legitimate range starting and ending at zero cannot be represented. Ranges are inclusive; callers must avoid off-by-one end values. The helper does not validate sortedness or overlapping ranges.

## Test/Build Signals
Build is straightforward. Unit-style tests should cover first, middle, end, outside, and sentinel-only tables.
