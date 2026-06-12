# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn32/display_mode_vba_util_32.h

## Purpose
This header declares the DCN 3.2 Display Mode Library VBA utility surface. It is a broad mathematical contract used by DCN32 mode validation and recalculation code to compute bandwidth, clocks, DET/swath layout, prefetch timing, MALL behavior, watermark support, DSC/link constraints, and immediate flip feasibility.

## Important APIs/data structures
The file exports only function prototypes, all prefixed `dml32_` except `IsVertical`. The APIs operate on DML scalar parameters, `soc_bounding_box_st`, `display_e2e_pipe_params_st`, and enums from `display_mode_enums.h`. Key groups are:

- DSC and link helpers: `dml32_dscceComputeDelay`, `dml32_dscComputeDelay`, `dml32_TruncToValidBPP`, `dml32_RequiredDTBCLK`, `dml32_DSCDelayRequirement`, `dml32_CalculateOutputLink`.
- Pixel/block/swath/DET helpers: `dml32_CalculateBytePerPixelAndBlockSizes`, `dml32_CalculateSwathAndDETConfiguration`, `dml32_CalculateSwathWidth`, `dml32_CalculateDETBufferSize`, `dml32_CalculateMaxDETAndMinCompressedBufferSize`.
- Clock and throughput helpers: `dml32_CalculateSinglePipeDPPCLKAndSCLThroughput`, `dml32_CalculateRequiredDispclk`, `dml32_RoundToDFSGranularity`, `dml32_CalculateDPPCLK`, `dml32_CalculateDCFCLKDeepSleep`, `dml32_UseMinimumDCFCLK`.
- VM, row, and request timing helpers: `dml32_CalculateVMRowAndSwath`, `dml32_CalculateVMAndRowBytes`, `dml32_CalculatePrefetchSourceLines`, `dml32_CalculateRowBandwidth`, `dml32_CalculatePrefetchSchedule`, `dml32_CalculateFlipSchedule`.
- Watermark and support checks: `dml32_CalculateUrgentLatency`, `dml32_CalculateWatermarksMALLUseAndDRAMSpeedChangeSupport`, `dml32_CalculateVActiveBandwithSupport`, `dml32_CalculatePrefetchBandwithSupport`, `dml32_CalculateImmediateFlipBandwithSupport`, `dml32_CalculateDETSwathFillLatencyHiding`.

## Control flow
There is no implementation in this header. Its control-flow role is to expose a large calculation pipeline: callers first derive basic surface geometry and byte/block sizes, then build swath/DET and VM row quantities, then calculate clocks, prefetch/flip schedules, watermarks, and support booleans. Most functions return results through pointer output parameters, so call order and initialized inputs are part of the API contract.

## Dependencies
The header depends on `display_mode_enums.h`, `os_types.h`, `dc_features.h`, `display_mode_structs.h`, and `display_mode_vba.h`. Those dependencies provide enum domains, fixed-size/basic types, maximum array dimensions, SoC/IP/pipe structures, and VBA state definitions used by the calculation signatures.

## Integration points
DCN32 DML validation/recalculation code includes this header to access the utility functions that translate high-level display state into DML support decisions. DCN321 FPU code also includes it for `dcn32_calc_num_avail_chans_for_mall`, tying DCN3.21 bounding-box setup to DCN32 MALL/channel calculations.

## Risks
The primary risk is signature drift: this header has many pointer outputs and array arguments sized by DC feature constants, so implementation and callers must agree exactly on parameter order and dimensions. Because units vary between bytes, kbytes, lines, MHz, microseconds, and fixed-point register-oriented values, accidental unit mismatch can produce plausible but wrong mode support results.

## Test/build signals
Build coverage should catch missing implementations or signature mismatches where DCN32 VBA objects link. Functional signals come from display mode validation, DML trace output, bandwidth/watermark regressions, and hardware modes using DSC, MALL, VM, immediate flip, and multi-plane formats.
