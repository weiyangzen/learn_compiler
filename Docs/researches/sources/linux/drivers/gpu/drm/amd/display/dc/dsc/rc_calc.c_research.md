# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dsc/rc_calc.c

## Purpose
This file bridges DRM DSC PPS inputs to AMD's floating-point DSC rate-control calculator. It fills a `struct rc_params` using color mode, bits-per-component, bpp, slice size, native chroma flags, and DSC minor version.

## Important APIs/Data Structures
The only public function is `calc_rc_params(struct rc_params *rc, const struct drm_dsc_config *pps)`. It maps to DML types `enum colour_mode`, `enum bits_per_comp`, and `struct rc_params` from `dml/dsc/rc_calc_fpu.h`.

## Control Flow
When `CONFIG_DRM_AMD_DC_FP` is enabled, the function derives color mode from `convert_rgb`, `simple_422`, `native_422`, and `native_420`; maps bpc to 8/10/12; starts an FPU section with `DC_FP_START`; calls `_do_calc_rc_params`; and ends the FPU section. Without FP support, the function compiles to a no-op body.

## Dependencies
It depends on `rc_calc.h`, DML DSC FPU helpers, and kernel-safe FPU region macros.

## Integration Points
`dsc_prepare_config` invokes this before `dscc_compute_dsc_parameters`, making it part of every DSC hardware programming path that does not fully override RC params.

## Risks
The no-op behavior without `CONFIG_DRM_AMD_DC_FP` means downstream users must only rely on this path when FP support is configured. A typo in local naming (`is_navite_422_or_420`) is harmless but signals that edits should be careful.

## Test/Build Signals
Build both FP-enabled and FP-disabled configurations. Functional validation should compare generated RC thresholds, QP ranges, and delays for RGB, simple 422, native 422, native 420, 8/10/12 bpc, and DSC 1.1/1.2.
