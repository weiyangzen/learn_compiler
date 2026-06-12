# Research: sources/linux/drivers/gpu/drm/omapdrm/tcm.h

## Purpose
Defines the TILER Container Manager abstraction and inline helpers for reserving, freeing, slicing, validating, and measuring 1D/2D TILER areas.

## Important APIs/data structures
- `struct tcm_pt` represents a slot coordinate.
- `struct tcm_area` represents either a rectangular 2D area or a linear 1D area with parent `tcm` and inclusive `p0`/`p1` coordinates.
- `struct tcm` stores dimensions, optional lookup/y-offset metadata, a spinlock, bitmap pointer/size, and function pointers for reserve/free/deinit operations.
- Public entry point `sita_init()` creates the SiTA implementation.
- Inline APIs include `tcm_deinit()`, `tcm_reserve_2d()`, `tcm_reserve_1d()`, `tcm_free()`, `tcm_slice()`, `tcm_area_is_valid()`, coordinate/size helpers, `tcm_1d_limit()`, and `tcm_for_each_slice()`.

## Control flow
- Reservation wrappers perform basic argument, dimension, and alignment validation before delegating to implementation callbacks and setting `area->tcm` on success.
- `tcm_free()` delegates only when an area still has a parent manager and clears `area->tcm` after successful free to prevent double-free.
- `tcm_slice()` converts a potentially wrapping 1D area into topmost 2D slices for iteration and marks the parent exhausted by clearing its `tcm`.
- Validation and size helpers calculate coordinate bounds, membership, area width/height, and slot counts.

## Dependencies
The header assumes Linux integer, boolean, spinlock, bitmap, and errno types are available through includers. It is consumed with `tcm-sita.c` and TILER code.

## Integration points
TILER block allocation uses this abstraction to reserve regions without depending on a specific allocator implementation. OMAP GEM and user-GART behavior indirectly relies on correct TCM area reservation and freeing through the TILER layer.

## Risks
Many helpers are inline and trust the caller or implementation after basic checks. `tcm_reserve_2d()` parameter order differs between wrapper signature and callback signature, so future edits must preserve the deliberate call mapping. `__tcm_sizeof()` returns `u16`, which can truncate very large slot counts. `tcm_slice()` mutates the parent copy passed to iteration and must be used with the macro pattern or equivalent care.

## Test/build signals
Compilation validates callback signatures with `tcm-sita.c`. Runtime signals include correct area validation, slice iteration across wrapping 1D areas, reserve/free idempotence after failed reservations, and no size truncation for configured container dimensions.
