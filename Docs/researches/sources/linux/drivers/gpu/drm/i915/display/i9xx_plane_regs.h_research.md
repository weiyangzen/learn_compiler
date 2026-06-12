# Research: sources/linux/drivers/gpu/drm/i915/display/i9xx_plane_regs.h

## Purpose
This header defines MMIO register addresses and bitfield helpers for legacy i9xx-style primary display planes, including pre-i965 address registers, gen4+ surface/tile offset registers, VLV/CHV address variants, HSW+ offset aliases, and CHV pipe B primary plane position/size/constant-alpha registers.

## Important APIs and Data Structures
- `DSPCNTR(dev_priv, plane)` maps the primary plane control register and defines enable, gamma, CSC, format, pipe select, tiling, async flip, rotation, mirror, and other control bits.
- `DSPADDR()`, `DSPADDR_VLV()`, `DSPSURF()`, and `DSPSURFLIVE()` define surface/address registers across generations.
- `DSPSTRIDE()`, `DSPLINOFF()`, `DSPTILEOFF()`, and `DSPOFFSET()` define stride and offset programming.
- `DSPPOS()` and `DSPSIZE()` define pre-g4x plane window position and size.
- `DSPGAMC()` defines pre-g4x plane C gamma registers.
- `PRIMPOS()`, `PRIMSIZE()`, and `PRIMCNSTALPHA()` define CHV pipe B primary plane window and constant-alpha registers.

## Control Flow
- The header contains no executable control flow; it supplies macros consumed by register programming code.
- Register selection macros use `_MMIO_PIPE2()` or `_MMIO_TRANS2()` to derive per-plane/per-transcoder addresses from a base register.
- Bitfield macros use `REG_BIT`, `REG_GENMASK`, and `REG_FIELD_PREP` to construct register values.

## Dependencies
- Includes `intel_display_reg_defs.h` for MMIO and register bitfield helper macros.
- Consumers must provide valid plane/transcoder identifiers and a display/register context compatible with the MMIO macros.

## Integration Points
- `i9xx_plane.c` uses these definitions for primary plane validation, update, disable, async flip, error capture, and initial state readout.
- Other display code can use the same macros wherever legacy primary plane registers need direct access.
- The format constants bridge DRM FourCC formats to hardware `DSPCNTR` encodings.

## Risks
- Some bit positions are generation-specific or overloaded, such as `DISP_ROTATE_180` versus pre-g4x alpha transparency and `DISP_PIPE_CSC_ENABLE` versus pipe select fields.
- Address aliases differ by generation; using `DSPADDR`, `DSPSURF`, `DSPAADDR_VLV`, or `DSPOFFSET` on the wrong platform can program the wrong register.
- Width/height and offset macros expect already range-checked values; callers must validate hardware limits before packing fields.
- Comments encode important platform scope, so new consumers should preserve those distinctions.

## Test and Build Signals
- Build validation comes from compiling consumers such as `i9xx_plane.c`.
- Runtime validation is indirect: successful plane enable/disable, flips, and readout confirm the register definitions match hardware.
- Register dumps or error capture using `DSPCNTR`, `DSPSURF`, and `DSPSURFLIVE` can help confirm address selection.
