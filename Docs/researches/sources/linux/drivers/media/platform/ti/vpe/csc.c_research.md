# Research: sources/linux/drivers/media/platform/ti/vpe/csc.c

## Purpose
`csc.c` implements the TI VIP/VPE color-space converter helper library. It owns default coefficient tables, selects coefficients based on V4L2 source/destination formats, prepares CSC shadow-register values, dumps hardware registers, and maps CSC MMIO resources.

## Important APIs/Data Structures
Internal structures `quantization`, `colorspace`, `encoding_direction`, and `csc_coeffs` organize 12 hardware coefficients for YUV-to-RGB and RGB-to-YUV conversions across Rec.601/Rec.709 and limited/full quantization. Exported APIs are `csc_dump_regs()`, `csc_set_coeff_bypass()`, `csc_set_coeff()`, and `csc_create()`. `struct csc_data` from `csc.h` stores the MMIO base, resource, and platform device.

## Control Flow
`csc_create()` allocates managed state, looks up a named IORESOURCE_MEM resource, and maps it with `devm_ioremap_resource()`. `csc_set_coeff()` extracts pixelformat, YCbCr encoding, and quantization from single-planar or multi-planar V4L2 formats, classifies source/destination as YUV or RGB via `v4l2_format_info()`, chooses the appropriate coefficient array, and packs pairs of 13-bit coefficient values into six 32-bit shadow registers. If no RGB/YUV conversion is needed, it sets the bypass bit in register 5. `csc_dump_regs()` reads the six hardware registers for debug logging.

## Dependencies
The file depends on Linux IO, module, platform-device, allocation, and error-pointer helpers. It uses V4L2 format metadata helpers and register/bit definitions from `csc.h`.

## Integration Points
Higher-level VPE/VIP drivers create a CSC instance with `csc_create()`, call `csc_set_coeff()` while building a register payload, and later write that payload through their own command or register programming path. The exported symbols allow the CSC helper to be linked as a separate Kbuild unit selected by `CONFIG_VIDEO_TI_CSC`.

## Risks
Default colorimetry behavior is intentionally historical: default YCbCr encoding becomes Rec.601 and default quantization becomes full range, which may differ from standard V4L2 defaults. `v4l2_format_info()` results are assumed usable for the supplied formats; invalid pixelformats could make classification unsafe if not filtered by callers. Register packing assumes exactly 12 coefficients in hardware order.

## Test/Build Signals
Build signals include successful compilation with `CONFIG_VIDEO_TI_CSC` and exported symbol resolution by consumers. Runtime signals include correct bypass behavior for same-family formats, expected coefficient selection for RGB/YUV Rec.601 and Rec.709 limited/full cases, valid MMIO resource mapping, and useful debug dumps from `csc_dump_regs()`.
