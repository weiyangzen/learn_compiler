# Research: sources/linux/drivers/gpu/drm/radeon/avivod.h

## Purpose

This header defines a small set of AVIVO-era display and VGA register offsets plus bit masks. It provides symbolic names for CRTC enable/status/update-lock registers, primary and secondary surface-address registers, VGA control registers, and VGA memory/render control bits used by Radeon display code.

## Important APIs/Data Structures

- The file exports register offset macros rather than functions or structures.
- `D1CRTC_CONTROL`, `D1CRTC_STATUS`, `D1CRTC_UPDATE_LOCK`, `D1GRPH_PRIMARY_SURFACE_ADDRESS`, and `D1GRPH_SECONDARY_SURFACE_ADDRESS` describe display pipe 1 control and scanout address registers.
- `D2CRTC_CONTROL`, `D2CRTC_STATUS`, `D2CRTC_UPDATE_LOCK`, `D2GRPH_PRIMARY_SURFACE_ADDRESS`, and `D2GRPH_SECONDARY_SURFACE_ADDRESS` provide the same register roles for display pipe 2.
- `CRTC_EN` is the enable bit for CRTC control.
- `D1VGA_CONTROL` and `D2VGA_CONTROL` identify per-pipe VGA control registers, with `DVGA_CONTROL_*` bits for mode enable, timing selection, sync polarity selection, overscan timing/color, and rotation.
- `VGA_HDP_CONTROL`, `VGA_MEMORY_BASE_ADDRESS`, and `VGA_RENDER_CONTROL` define global VGA memory/render control points, with masks for memory page select, memory disable, RBBM lock disable, soft reset, and VGA vertical-status control.

## Control Flow

- There is no executable control flow in this header.
- Runtime users include this header or related Radeon headers to turn raw register addresses and bit positions into named constants for `RREG32()`, `WREG32()`, or masked register updates.
- Typical use is during display enable/disable, VGA disable, scanout base programming, update locking, or low-level legacy VGA handling.

## Dependencies

- The header has only an include guard and macro definitions; it does not include other headers.
- Its constants assume Radeon AVIVO display register layout, especially the two-pipe D1/D2 register spacing.
- Consumers must provide register read/write helpers and any ASIC selection logic needed to decide whether these offsets apply.

## Integration Points

- AtomBIOS CRTC and legacy display paths use AVIVO register definitions when programming or disabling CRTCs, VGA overlay behavior, and scanout surface addresses.
- The D1/D2 surface address definitions are part of the low-level display memory handoff used by framebuffer base programming.
- VGA control definitions integrate with modeset paths that must disable legacy VGA behavior before enabling native display scanout.

## Risks

- These are raw hardware constants. Using them on the wrong ASIC generation or against the wrong register aperture can corrupt unrelated display state.
- Pipe-specific offsets are not automatically abstracted. Callers must choose D1 versus D2 correctly or apply the correct CRTC offset externally.
- Bit masks such as `VGA_MEMORY_DISABLE` and `VGA_SOFT_RESET` can have broad side effects if set during active display operation.
- Since the header contains no type checking or helper functions, misuse is only caught by runtime behavior or hardware testing.

## Test/Build Signals

- Build signal: consumers should compile with these macros resolving to integer constants; this header itself has no standalone build target.
- Runtime signal: correct usage is visible as CRTC enable/status changes, successful scanout address updates, and VGA memory/render state changes on AVIVO hardware.
- Regression signal: display blanking, stale VGA output, corrupted scanout base, or failed legacy VGA disable can indicate incorrect use of these offsets or masks.
