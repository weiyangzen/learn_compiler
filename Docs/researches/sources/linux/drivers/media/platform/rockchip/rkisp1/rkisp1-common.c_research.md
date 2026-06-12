# Research: sources/linux/drivers/media/platform/rockchip/rkisp1/rkisp1-common.c

## Purpose
This file implements shared RKISP1 helpers for media-bus format lookup, crop adjustment, and Bayer black-level register channel swapping.

## Important APIs/data structures
`rkisp1_formats` is the central media-bus format table, mapping mbus code to pixel encoding, CSI-2 data type, YUV ordering, bus width, Bayer pattern, and supported ISP pad directions. Exported helpers are `rkisp1_mbus_info_get_by_index()`, `rkisp1_mbus_info_get_by_code()`, `rkisp1_sd_adjust_crop_rect()`, `rkisp1_sd_adjust_crop()`, and `rkisp1_bls_swap_regs()`.

## Control flow
Index lookup returns null when the array is exhausted. Code lookup linearly scans for a matching mbus code. Crop adjustment first enforces the ISP minimum crop size, then maps the rectangle inside either a rectangle bound or a frame format-derived bound. BLS swapping uses a static pattern-to-index table to permute four channel register values according to the Bayer pattern.

## Dependencies
The file depends on `rkisp1-common.h` for shared types and constants, media MIPI CSI-2 data type constants, and V4L2 rectangle helpers.

## Integration points
`rkisp1-csi.c` and `rkisp1-isp.c` use mbus lookup for format validation and hardware programming. `rkisp1-isp.c` uses crop adjustment for sink/source selection handling. Params-related code can use `rkisp1_bls_swap_regs()` through the declaration in the common header.

## Risks
The format table is foundational: missing direction flags can hide formats from enumeration, and wrong bus width or CSI-2 data type values can misconfigure hardware. Linear lookup is simple and low risk given the table size.

## Test/build signals
Tests should enumerate all mbus formats through CSI and ISP pads, validate fallback behavior for unsupported codes, exercise crop bounds at minimum/maximum sizes, and verify Bayer channel permutation for all four raw patterns.
