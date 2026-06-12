# Research: sources/linux/drivers/gpu/drm/i915/display/intel_display_reg_defs.h

## Purpose

This header provides common display-register address helper macros for i915 display code. It wraps lower-level register selection helpers with names tied to display concepts such as pipe, plane, transcoder, port, PLL, PHY, cursor, and device-info offset tables.

## Important APIs/Data Structures

- `VLV_DISPLAY_BASE` defines the Valleyview display MMIO base offset.
- `_PIPE()`, `_PLANE()`, `_TRANS()`, `_PORT()`, `_PLL()`, and `_PHY()` wrap `_PICK_EVEN()` for evenly spaced register instances.
- `_MMIO_PIPE()`, `_MMIO_PLANE()`, `_MMIO_TRANS()`, `_MMIO_PORT()`, `_MMIO_PLL()`, and `_MMIO_PHY()` wrap selected offsets in `_MMIO()`.
- `_MMIO_BASE_PIPE3()` and `_MMIO_BASE_PORT3()` support two-range instance selection with a base offset.
- `_MMIO_PIPE2()`, `_MMIO_TRANS2()`, and `_MMIO_CURSOR2()` use display device-info offset arrays for unevenly spaced register groups.

## Control Flow

The header has no runtime control flow. It expands register macros at compile time so call sites can compute the correct `i915_reg_t` for a display instance. The `*_2` helpers defer layout differences to `INTEL_DISPLAY_DEVICE_*_OFFSET()` accessors.

## Dependencies

The only direct dependency is `i915_reg_defs.h`, which provides `_MMIO()`, `_PICK_EVEN()`, `_PICK_EVEN_2RANGES()`, and register wrapper types. The `*_2` helpers depend on display device-info offset macros being visible to users that include this header through the broader display headers.

## Integration Points

Register headers and implementation files use these macros to avoid duplicating offset arithmetic. Power code indirectly depends on these definitions through included display register headers when programming DBUF, power well, DC-state, PCH reset, and PHY-related registers.

## Risks

These macros assume the caller passes the right instance enum and that the underlying register block really follows the selected spacing pattern. Using an even-spacing helper for an uneven platform register can silently target the wrong MMIO address. The `*_2` helpers require display-specific offset tables to be initialized correctly for the current platform.

## Test/Build Signals

Build signal is macro expansion into valid `i915_reg_t` expressions across display register users. Runtime signal is indirect: correct register reads/writes on platforms with even and uneven register spacing, with failures often surfacing as bad pipe/transcoder/PHY programming rather than errors in this header.
