# Research: sources/linux/drivers/gpu/drm/i915/display/intel_color_regs.h

## Purpose
`intel_color_regs.h` defines MMIO register addresses and bit fields for i915 pipe/plane color hardware: legacy palettes, precision palettes, gamma mode, pipe CSC, output CSC, degamma/gamma LUT index/data registers, VLV/CHV color blocks, bottom color, and 3D LUT registers.

## Important APIs/Data Structures
- Palette macros include `PALETTE()`, `LGC_PALETTE()`, `PREC_PALETTE()`, and associated channel masks.
- Gamma/CSC mode macros define `GAMMA_MODE()`, `PRE_CSC_GAMMA_ENABLE`, `POST_CSC_GAMMA_ENABLE`, `GAMMA_MODE_MODE_*`, `PIPE_CSC_*`, and `PIPE_CSC_OUTPUT_*`.
- Indexed LUT macros define `PREC_PAL_INDEX()`, `PREC_PAL_DATA()`, `PRE_CSC_GAMC_INDEX()`, `PRE_CSC_GAMC_DATA()`, and ICL multi-segment registers.
- VLV/CHV color macros define WGC CSC and CGM CSC/degamma/gamma/mode registers.
- 3D LUT macros define `LUT_3D_CTL()`, `LUT_3D_INDEX()`, `LUT_3D_DATA()`, binding bits, ready/enable bits, and RGB channel packing fields.

## Control Flow
- The header has no runtime flow; it supplies constants consumed by programming/readback functions.
- Register selection macros map `pipe` and sometimes `dev_priv` to the correct MMIO address ranges.
- Bitfield macros use `REG_BIT`, `REG_GENMASK`, and `REG_FIELD_PREP` conventions so callers can pack/unpack values safely.

## Dependencies
- Includes `intel_display_reg_defs.h` for `_MMIO`, `_MMIO_PIPE`, `_PIPE`, `REG_*` helpers, and display base definitions.
- Depends indirectly on pipe numbering and platform-specific MMIO base conventions used by callers.

## Integration Points
- Used heavily by `intel_color.c` for all CRTC and plane color programming/readback.
- Plane color paths also pair these 3D LUT macros with `skl_universal_plane_regs.h` plane color registers.
- Hardware state checkers and debug paths rely on consistent definitions for readback.

## Risks
- Incorrect address mapping or bit masks can cause writes to the wrong register or wrong channel, producing visible color corruption or hangs.
- Some macros only define pipe A/B base pairs while comments mention pipe C-specific addresses in selected sections; users must ensure platform coverage before extending to more pipes.
- Shared names like `GAMMA_MODE_MODE_12BIT_MULTI_SEG` reuse a mode value with generation-specific meaning, so callers must gate by platform.

## Test/Build Signals
- Build failures catch missing helper macros but not semantic register mistakes.
- Runtime signals include LUT/CSC readback mismatches, failed 3D LUT ready checks, and KMS color test failures across generations.
