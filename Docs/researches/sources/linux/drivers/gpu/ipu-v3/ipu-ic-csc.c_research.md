# Research: sources/linux/drivers/gpu/ipu-v3/ipu-ic-csc.c

## Purpose
This file provides IPUv3 Image Converter color-space conversion coefficient selection. It defines fixed matrices for RGB/YUV conversions, full/limited quantization conversions, BT.601 and Rec.709 encoding paths, and exports helpers that fill `struct ipu_ic_csc` for IC task programming.

## Important APIs/Data Structures
- `struct ipu_ic_csc_params` values contain a 3x3 coefficient matrix, three offsets, scale, and optional saturation flag.
- Static tables cover identity, RGB full/limited conversion, YUV full/limited conversion, RGB-to-YUV and YUV-to-RGB for BT.601 and Rec.709.
- `QUANT_MAP()` maps V4L2 quantization to a two-state table index component.
- Exported APIs are `__ipu_ic_calc_csc()` for pre-filled colorspace structures and `ipu_ic_calc_csc()` for callers providing V4L2 encoding/quantization and IPU colorspace values.

## Control Flow
`ipu_ic_calc_csc()` fills input and output colorspace descriptors with `ipu_ic_fill_colorspace()`, then calls `__ipu_ic_calc_csc()`. `calc_csc_coeffs()` builds a table index from input and output quantization. If input and output colorspaces match, it selects RGB-to-RGB or YUV-to-YUV range conversion tables. If conversion crosses RGB/YUV, it selects the BT.601 or BT.709 table based on output encoding, chooses direction based on input colorspace, and copies the selected parameters into `csc->params`.

## Dependencies
The file depends on Linux types/init/errno/error/size headers and `ipu-prv.h`. It uses V4L2 quantization and YCbCr encoding enums through IPU private/public declarations.

## Integration Points
`ipu-ic.c` consumes the resulting `struct ipu_ic_csc` and writes coefficients to TPMEM. `ipu-image-convert.c` calls `ipu_ic_calc_csc()` while preparing a conversion context, using colorspace values derived from V4L2 pixel formats. The file does not touch hardware directly.

## Risks
- Only BT.601 and BT.709 cross-colorspace paths are supported; other encodings return `-ENOTSUPP`.
- `V4L2_QUANTIZATION_DEFAULT` is treated like full range by `QUANT_MAP()`, which must match caller expectations.
- Coefficients are fixed integer approximations; color correctness depends on scale/offset values matching IC hardware interpretation.
- The table is indexed by input/output quantization order, so any enum mapping changes need careful validation.

## Test/Build Signals
Build coverage comes through `ipu-ic-csc.o`. Runtime signals are correct `ipu_ic_calc_csc()` return codes and visually/colorimetrically correct image conversion output for RGB/YUV, full/limited, BT.601, and BT.709 combinations. Unsupported encodings should fail predictably with `-ENOTSUPP`.
