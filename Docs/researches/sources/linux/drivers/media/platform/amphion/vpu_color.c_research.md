# Research: sources/linux/drivers/media/platform/amphion/vpu_color.c

## Purpose

This file provides conversion helpers between V4L2 colorspace, transfer, matrix, and quantization values and the integer IDs expected by Amphion firmware-side codec metadata.

## Important APIs/Data Structures

- `colorprimaries[]`, `colortransfers[]`, and `colormatrixcoefs[]` map firmware-style numeric indices to V4L2 values.
- `vpu_color_cvrt_primaries_v2i()` and `vpu_color_cvrt_primaries_i2v()` convert color primaries in both directions.
- `vpu_color_cvrt_transfers_v2i()` and `vpu_color_cvrt_transfers_i2v()` convert transfer characteristics.
- `vpu_color_cvrt_matrix_v2i()` and `vpu_color_cvrt_matrix_i2v()` convert YCbCr matrix coefficients.
- `vpu_color_cvrt_full_range_v2i()` and `vpu_color_cvrt_full_range_i2v()` convert quantization range to/from a boolean full-range flag.

## Control Flow

- V4L2-facing color values are looked up with `vpu_helper_find_in_array_u8()` for V4L2-to-index conversion.
- Index-to-V4L2 conversion bounds-checks the table and returns zero for unsupported indices.
- Quantization conversion is direct: full range maps to `1`; any false value maps back to limited range.

## Dependencies

- Includes V4L2 definitions for colorspace, transfer function, matrix, and quantization constants.
- Uses `vpu_helper_find_in_array_u8()` from `vpu_helpers.c`.
- Exports prototypes through `vpu_helpers.h`.

## Integration Points

- Firmware-specific message unpacking and parameter packing can use these helpers to translate between firmware metadata and V4L2 controls/formats.
- Decoder sequence-header handling in `vdec.c` stores colorspace values in `vpu_dec_codec_info`, which are then reported through V4L2 formats and debugfs.
- Encoder parameter setup stores V4L2 colorspace fields in `vpu_encode_params`; adapter code can translate them before writing firmware tables.

## Risks

- Unsupported or zero table entries collapse to index zero or V4L2 value zero, which may be treated as default/unknown by callers.
- `vpu_helper_find_in_array_u8()` returns zero for not found, so unknown V4L2 values are indistinguishable from the first table index.
- Table maintenance must track V4L2 enum changes and firmware expectations to avoid wrong color signaling.

## Test/Build Signals

- Build signal: color helper prototypes resolve through `vpu_helpers.h`.
- Unit-style signal: round-trip known values such as Rec.709, SMPTE240M, BT.2020, and full/limited range.
- Runtime signal: decoded format colorspace fields and debugfs colorspace lines should reflect firmware VUI metadata.
