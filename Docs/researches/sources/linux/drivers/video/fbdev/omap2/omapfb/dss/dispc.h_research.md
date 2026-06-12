# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/dss/dispc.h

## Purpose
This header defines DISPC register offsets and helper functions used by the low-level DISPC implementation. It centralizes common, manager-specific, overlay-specific, FIR coefficient, color-conversion, preload, and MFLAG register address calculations.

## Important APIs/Data Structures
- Common register macros define addresses such as `DISPC_REVISION`, `DISPC_IRQSTATUS`, `DISPC_CONTROL`, `DISPC_CONFIG`, channel-specific control/config registers, and global buffer/MFLAG registers.
- Overlay macros compose base plus offsets for BA0/BA1, UV addresses, position, size, attributes, FIFO thresholds, increments, FIR registers, conversion coefficients, preload, and MFLAG thresholds.
- `struct dispc_coef` stores one phase of DISPC FIR coefficients for 3-tap/5-tap scaling.
- `dispc_ovl_get_scale_coef()` is declared for scaling coefficient table lookup.
- Static inline functions map `enum omap_channel` and `enum omap_plane` values to register offsets, using `BUG()` for invalid combinations.

## Control Flow
There is no runtime control flow beyond inline address selection. Callers in `dispc.c` use these helpers to translate logical managers and overlays into hardware register offsets immediately before register reads/writes. Plane-specific helpers encode hardware differences between GFX, VIDEO1, VIDEO2, VIDEO3, and writeback register layouts.

## Dependencies
- Requires OMAP DSS enums such as `enum omap_channel` and `enum omap_plane`.
- Uses Linux integer types and `BUG()`.
- Implemented together with `dispc.c` and `dispc_coefs.c`.

## Integration Points
- `dispc.c` uses nearly every helper for register programming.
- `dispc_coefs.c` shares `struct dispc_coef` and returns coefficient tables for DISPC FIR programming.
- The header is internal to the DSS DISPC implementation and should match the hardware register map expected by `dispc.c`.

## Risks
- Invalid plane/channel combinations intentionally call `BUG()`, making caller validation critical.
- Register offsets are hard-coded; SoC variants not matching these layouts require feature guards or new helpers.
- Some offsets for UV, FIR2, writeback, and MFLAG differ sharply by plane, so accidental reuse across planes can program the wrong register.
- The header does not provide high-level capability checks; callers must use DSS feature queries before selecting unsupported registers.

## Test and Build Signals
- Build validation catches enum/type visibility and macro syntax issues.
- Runtime validation is indirect: successful overlay positioning, scaling, writeback, FIFO, and manager timing behavior indicate correct offsets.
- Debugfs register dumps and hardware visual output are useful signals for detecting wrong register address mapping.
