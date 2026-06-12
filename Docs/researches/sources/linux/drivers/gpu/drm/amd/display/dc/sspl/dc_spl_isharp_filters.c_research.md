# Research: sources/linux/drivers/gpu/drm/amd/display/dc/sspl/dc_spl_isharp_filters.c

## Purpose
This file provides iSHARP reference LUTs, blur/scale filter coefficient tables, sharpness-level mapping, generated 1D LUT caching, and helper APIs used by SSPL when programming iSHARP-related DSCL data.

## Important APIs/Data Structures
- Public APIs are `spl_build_isharp_1dlut_from_reference_curve()`, `spl_get_pregen_filter_isharp_1D_lut()`, `spl_dscl_get_blur_scale_coeffs_64p()`, `spl_dscl_get_blur_scale_coeffs_64p_s1_10()`, and `spl_set_blur_scale_data()`.
- Static data includes the 3.0x reference iSHARP 1D LUT, S1.10 blur/scale coefficient tables, S1.12 converted blur/scale tables, per-setup generated LUT cache, and scale-ratio-to-sharpness adjustment table.
- Important structures are `struct isharp_1D_lut_pregen`, `struct scale_ratio_to_sharpness_level_adj`, `struct adaptive_sharpness`, and `struct dscl_prog_data`.

## Control Flow
Sharpness LUT generation first maps the user discrete sharpness level into a setup-specific numeric sharpness value, optionally reducing it based on scale ratio and policy. If the requested setup already has a cached LUT for that sharpness value, it returns. Otherwise it scales each byte of the 3.0x reference LUT by desired sharpness divided by 3, rounds, clamps to 127, writes the per-setup cache, and records the cache key. Blur/scale coefficient getters return S1.12 or S1.10 tables for supported tap counts 3, 4, or 6 and trigger a debug break on unsupported taps. `spl_set_blur_scale_data()` stores horizontal and vertical S1.12 coefficient pointers into `dscl_prog_data` based on selected taps.

## Dependencies
The file includes `spl_debug.h`, `dc_spl_filters.h`, and `dc_spl_isharp_filters.h`. It depends on SSPL fixed-point math, SPL debug break support, iSHARP table sizes and policy enums from `dc_spl_types.h`, and `memcpy`/`memset`.

## Integration Points
`dc_spl.c` calls `spl_build_isharp_1dlut_from_reference_curve()`, copies the generated LUT from `spl_get_pregen_filter_isharp_1D_lut()`, and calls `spl_set_blur_scale_data()` when iSHARP is enabled. Coefficient pointers returned here are later consumed by DSCL register programming.

## Risks
The generated LUT cache is static mutable state keyed only by setup and sharpness value; concurrent callers with different policies but same final sharpness share the cache. Unsupported tap counts return null after a debug break, so caller tap validation must remain strict. Tables are hardware-specific constants; accidental edits can alter image quality. The LUT code treats the packed DWORD table as a byte array, so endian and packing assumptions are part of the contract.

## Test/Build Signals
Build signals include successful linkage with fixed-point and debug helpers. Runtime tests should cover sharpness mapping for SDR/HDR linear and non-linear setups, scale-to-sharpness policy adjustments, cache reuse, supported tap values 3/4/6, unsupported tap debug behavior, and DSCL data receiving non-null blur/scale filter pointers for valid iSHARP taps.
