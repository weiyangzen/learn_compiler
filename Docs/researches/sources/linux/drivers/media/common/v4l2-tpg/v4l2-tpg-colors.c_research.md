# Research: sources/linux/drivers/media/common/v4l2-tpg/v4l2-tpg-colors.c

## Purpose

This file provides the color reference data used by the V4L2 test pattern generator. It defines the base sRGB color table for TPG patterns, lookup tables for Rec. 709 transfer conversion, and a precomputed color-space conversion table for CSC color bars. When built normally in the kernel, it is almost entirely data. When compiled with `COMPILE_APP`, the file becomes a userspace generator for rebuilding those tables.

## Important APIs and Data Structures

- `tpg_colors[TPG_COLOR_MAX]`: base 8-bit RGB values for CSC-safe colors, 75% color bars, 100% color bars, black, and the random placeholder.
- `tpg_rec709_to_linear[255 * 16 + 1]`: fixed-point lookup from Rec. 709 encoded values to linear values in the 0 to 0xff0 range.
- `tpg_linear_to_rec709[255 * 16 + 1]`: inverse lookup used when converting linear values back to Rec. 709.
- `tpg_csc_colors[V4L2_COLORSPACE_DCI_P3 + 1][V4L2_XFER_FUNC_SMPTE2084 + 1][TPG_COLOR_CSC_BLACK + 1]`: precomputed 16-bit-ish RGB triplets for the CSC-safe test colors across supported V4L2 colorspaces and transfer functions.
- Under `COMPILE_APP`, matrix constants such as `rec709_to_bt2020`, `rec709_to_dcip3`, and transfer helpers such as `transfer_rgb_to_rec709()` encode the offline generation logic.

## Control Flow

In kernel builds, there is no runtime control flow beyond consumers indexing the exported constant tables. `v4l2-tpg-core.c` indexes `tpg_csc_colors` when rendering `TPG_PAT_CSC_COLORBAR`, and indexes the Rec. 709 tables through small wrapper helpers for BT.2020 constant-luminance conversion.

In generator builds, `main()` prints C initializer text. It emits the Rec. 709 to linear table, the linear to Rec. 709 table, then iterates known colorspaces, transfer functions, and CSC colors. Each source sRGB color is normalized, converted to linear RGB, transformed through the appropriate Rec. 709 primary matrix, clamped, passed through the requested transfer function, and printed as a 0 to 4080 triplet.

## Dependencies

- Kernel build path depends on `<linux/videodev2.h>` for V4L2 colorspace and transfer enums.
- Kernel build path depends on `<media/tpg/v4l2-tpg.h>` for `struct tpg_rbg_color8`, `struct tpg_rbg_color16`, and TPG color enum bounds.
- Generator path depends on libc math and stdio headers and must link with `-lm`.
- The table dimensions assume the numeric maxima `V4L2_COLORSPACE_DCI_P3`, `V4L2_XFER_FUNC_SMPTE2084`, and `TPG_COLOR_CSC_BLACK`.

## Integration Points

- `v4l2-tpg-core.c` consumes `tpg_colors` in `precalculate_color()` for normal pattern colors and text colors.
- `v4l2-tpg-core.c` consumes `tpg_csc_colors` for CSC color bars when the current color index is in the CSC-safe range.
- `v4l2-tpg-core.c` consumes `tpg_rec709_to_linear` and `tpg_linear_to_rec709` for BT.2020 constant-luminance YCbCr conversion.
- The comments document the userspace command for regenerating the table: `gcc v4l2-tpg-colors.c -DCOMPILE_APP -o gen-colors -lm`.

## Risks

- The arrays are keyed directly by V4L2 enum numeric values. If upstream enum values or maximum constants change without regenerating or resizing the table, lookups can become incomplete or out of bounds.
- `tpg_csc_colors` is precomputed and not self-validating at runtime. Color math changes in the generator path require regenerating and reviewing the emitted initializer.
- The generator iterates a hard-coded `colorspaces[]` map and skips zero entries. Newly supported colorspaces or transfer functions need explicit generator updates.
- Precision is fixed to the 0 to 0xff0 range; changes to color conversion consumers must preserve that expectation.

## Test and Build Signals

- Normal kernel build coverage comes from compiling the V4L2 TPG object that includes this file.
- Generator build signal is the documented `gcc ... -DCOMPILE_APP ... -lm` command.
- Behavioral signals are visual or byte-level validation of CSC color bars rendered by `v4l2-tpg-core.c` under different `colorspace`, `xfer_func`, and quantization settings.
- A useful regression check is diffing regenerated table output against the checked-in initializer after intentional color math changes.
