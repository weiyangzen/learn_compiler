# Research: sources/linux/drivers/gpu/drm/i915/i915_mmio_range.h

## Purpose
This header defines a compact MMIO range descriptor and declares the lookup helper for range tables.

## Important APIs and Data Structures
`struct i915_mmio_range` contains inclusive `u32 start` and `u32 end` offsets. `i915_mmio_range_table_contains()` checks membership in a sentinel-terminated table.

## Control Flow
There is no runtime logic in the header. Tables are expected to terminate with `{ 0, 0 }`, as implemented by the C file.

## Dependencies
It depends on `<linux/types.h>` for fixed-width integer types.

## Integration Points
The header can be included by MMIO access-control, register classification, or debug code that needs shared range table semantics.

## Risks
The sentinel convention restricts representable ranges and must be followed by every table. The type stores offsets, not full physical addresses, so callers must pass the same address space used to build the table.

## Test/Build Signals
Compilation validates type availability. Runtime tests belong to users of the helper and should include boundary checks at `start` and `end`.
