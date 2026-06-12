# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn32/display_mode_vba_util_32.c

## Purpose

`display_mode_vba_util_32.c` implements the DCN 3.2 Display Mode Library utility calculations used by the AMD display driver's VBA-style mode validation path. The file is a large collection of arithmetic helpers for deciding whether a proposed display configuration can fit the hardware limits for DSC, link bandwidth, ODM/DPP allocation, DET and compressed-buffer sizing, MALL residency, GPU/host VM page-table traffic, prefetch scheduling, urgent latency hiding, watermark support, stutter efficiency, writeback timing, and immediate flip bandwidth.

The code is model-heavy rather than device-control-heavy: it does not program registers. It consumes per-surface timing, format, tiling, SoC, and policy inputs, then fills caller-provided output arrays and support flags that later mode-validation stages use to accept, reject, or refine a display state.

## Important APIs and Data Structures

The file exports only `dml32_*` helpers plus `IsVertical()`, matching declarations in `display_mode_vba_util_32.h`. Important API groups are:

- DSC and link helpers: `dml32_dscceComputeDelay()`, `dml32_dscComputeDelay()`, `dml32_DSCDelayRequirement()`, `dml32_CalculateOutputLink()`, `dml32_TruncToValidBPP()`, and `dml32_RequiredDTBCLK()` compute DSC pipeline delay, valid output BPP, DP/DP2/HDMI output type/rate, FEC/DSC requirements, MST slot count, and DTB clock.
- Pipe and scaler clocks: `dml32_CalculateSinglePipeDPPCLKAndSCLThroughput()`, `dml32_CalculateDPPCLK()`, `dml32_CalculateRequiredDispclk()`, `dml32_RoundToDFSGranularity()`, and `dml32_CalculateODMMode()` model PSCL throughput, DPPCLK/DISPCLK rounding, and ODM combine or split choices.
- Surface layout and buffering: `dml32_CalculateBytePerPixelAndBlockSizes()`, `dml32_CalculateSwathWidth()`, `dml32_CalculateSwathAndDETConfiguration()`, `dml32_UnboundedRequest()`, `dml32_CalculateDETBufferSize()`, and `dml32_CalculateMaxDETAndMinCompressedBufferSize()` derive bytes-per-pixel, 256-byte block geometry, macro-tile geometry, swath dimensions, DET allocation, compressed buffer size, and unbounded-request policy.
- MALL and VM rows: `dml32_CalculateSurfaceSizeInMall()`, `dml32_CalculateVMRowAndSwath()`, `dml32_CalculateVMAndRowBytes()`, `dml32_CalculateMALLUseForStaticScreen()`, and `dml32_CalculateRowBandwidth()` calculate MALL footprint, static-screen MALL eligibility, PTE/meta rows, row heights, row bytes, one-row-per-frame options, and row bandwidth.
- Prefetch, latency, and bandwidth: `dml32_CalculatePrefetchSourceLines()`, `dml32_UseMinimumDCFCLK()`, `dml32_CalculateExtraLatencyBytes()`, `dml32_CalculateExtraLatency()`, `dml32_CalculateVUpdateAndDynamicMetadataParameters()`, `dml32_CalculateTWait()`, `dml32_CalculatePrefetchSchedule()`, `dml32_CalculateFlipSchedule()`, and the `*BandwidthSupport()` helpers model vblank scheduling, VM/meta/pixel prefetch, urgent burst factors, and immediate flip feasibility.
- Watermarks and power features: `dml32_get_return_bw_mbps()`, `dml32_get_return_bw_mbps_vm_only()`, `dml32_CalculateWatermarksMALLUseAndDRAMSpeedChangeSupport()`, `dml32_CalculateMinAndMaxPrefetchMode()`, `dml32_CalculateStutterEfficiency()`, and `dml32_CalculateDETSwathFillLatencyHiding()` compute return bandwidth, watermarks, DRAM/FCLK/USR retraining support, stutter efficiency, and DET latency hiding.
- DCC/writeback and delivery timing: `dml32_CalculateDCCConfiguration()`, `dml32_CalculateWriteBackDelay()`, `dml32_CalculateWriteBackDISPCLK()`, `dml32_CalculatePixelDeliveryTimes()`, `dml32_CalculateMetaAndPTETimes()`, and `dml32_CalculateVMGroupAndRequestTimes()` fill compression limits, writeback clocks/delays, delivery timing, and VM/PTE group timing.

The main data structures are external DML structs and enums: `DmlPipe`, `struct vba_vars_st`, `SOCParametersList`, and `soc_bounding_box_st`, plus enums such as `source_format_class`, `output_format_class`, `output_encoder_class`, `dm_rotation_angle`, `dm_swizzle_mode`, `odm_combine_mode`, `dm_use_mall_for_pstate_change_mode`, `dm_use_mall_for_static_screen_mode`, `clock_change_support`, and `dm_fclock_change_support`. The implementation also depends heavily on fixed-size arrays sized by `DC__NUM_DPP__MAX`, `DC__NUM_CURSOR__MAX`, and `DC__VOLTAGE_STATES`.

## Control Flow

Most functions are pure calculations with caller-owned output pointers. The broader control flow expected by the file is a staged mode-validation pipeline:

1. Per-surface format and memory geometry are normalized with `dml32_CalculateBytePerPixelAndBlockSizes()` and `IsVertical()`.
2. Scaling and pipe clocks are estimated with `dml32_CalculateSinglePipeDPPCLKAndSCLThroughput()`, then global DPPCLK/DISPCLK values are rounded to DFS granularity.
3. ODM, DSC, output-link, and DTB requirements are computed from output format, pixel clock, link rate, forced BPP, DSC slices, and clock limits.
4. Swath widths, max swath sizes, unbounded-request eligibility, DET allocation, compressed-buffer size, and viewport-size support are calculated. `dml32_CalculateSwathAndDETConfiguration()` orchestrates this group by calling `dml32_CalculateSwathWidth()`, `dml32_UnboundedRequest()`, and `dml32_CalculateDETBufferSize()`.
5. MALL footprint and VM/PTE/meta row layout are calculated. `dml32_CalculateVMRowAndSwath()` calls `dml32_CalculateVMAndRowBytes()`, `dml32_CalculatePrefetchSourceLines()`, `dml32_CalculateMALLUseForStaticScreen()`, and `dml32_CalculateRowBandwidth()` for each active surface.
6. Latency, prefetch, dynamic metadata, and immediate flip schedules are computed using line-time arithmetic, VM trip counts, row bytes, and urgent latency. Error flags zero out schedule outputs when no valid schedule exists.
7. Watermark, DRAM/FCLK change support, stutter efficiency, bandwidth support, and DET fill-hiding checks combine per-surface results into final support flags.

Within each helper, control flow is mostly table-like branching on pixel format, tiling, rotation, encoder type, ODM mode, DSC enablement, GPUVM/HostVM/DCC enablement, MALL policy, and prefetch mode. There are no long-lived objects or callbacks; state flows through input arrays and output arrays.

## Dependencies

The file includes `display_mode_vba_util_32.h`, `../dml_inline_defs.h`, `display_mode_vba_32.h`, and `../display_mode_lib.h`. These provide declarations, DML math helpers such as `dml_min`, `dml_max`, `dml_ceil`, `dml_floor`, `dml_round`, `dml_log2`, debug printing, shared constants, enums, and the DML/VBA structs.

The implementation relies on many constants defined outside this file, including `BPP_INVALID`, `__DML_MIN_DCFCLK_FACTOR__`, `__DML_ARB_TO_RET_DELAY__`, `__DML_VBA_MAX_DST_Y_PRE__`, `__DML_MAX_VRATIO_PRE__`, `__DML_MAX_BW_RATIO_PRE__`, and array-bound constants. The one local constant is `DCN32_MAX_FMT_420_BUFFER_WIDTH`, set to 4096 and used to constrain 4:2:0 ODM decisions.

The file has optional debug logging under `__DML_VBA_DEBUG__` and conditional delta behavior under `__DML_VBA_ALLOW_DELTA__`. It uses floating-point arithmetic throughout, so it depends on the AMD display FPU-safe DML build context rather than normal integer-only kernel paths.

## Integration Points

The public prototypes live in `display_mode_vba_util_32.h`, which is included by this source file and by DCN 3.2 mode-validation code such as `display_mode_vba_32.c` and DCN 3.2 FPU support. The local DML Makefile references the object as `dcn32/display_mode_vba_util_32.o` and applies DML-specific compiler flags and frame-warning flags to it.

The primary integration point is the DCN 3.2 display-mode validation sequence: callers pass populated `vba_vars_st`, `DmlPipe`, SoC, timing, format, policy, and bandwidth arrays; this file returns derived clocks, buffer sizes, watermarks, support booleans, and bandwidth fractions. Its outputs are consumed by the surrounding validation code to select DPP/ODM counts, prefetch modes, return-bandwidth budgets, clock states, and feature support decisions.

The file is also indirectly integrated with DP/HDMI link policy via output enums and link rate enums, with memory-management policy through GPUVM/HostVM page sizing and PTE row calculations, with MALL policy through static-screen and p-state-change modes, and with power-management decisions through DRAM/FCLK/USR/stutter support outputs.

## Risks

Arithmetic correctness is the main risk. The file mixes `double`, `unsigned int`, and boolean-policy arithmetic, with many divisions by caller-provided values such as pixel clock, line time, swath dimensions, BPP, page size, bandwidth, and DPP counts. Invalid zero or out-of-range inputs can lead to divide-by-zero, overflow, truncation, or nonsensical support flags.

Rounding behavior is critical. Many formulas intentionally use `dml_ceil`, `dml_floor`, and `dml_round` to mirror VBA/spreadsheet model behavior, and some comments call out VBA deltas or precision-sensitive banker-rounding behavior. Small changes to rounding, integer casts, or expression ordering can change mode validation outcomes.

Array bounds depend on the caller honoring `NumberOfActiveSurfaces`, `MaxNumDPP`, `DC__NUM_DPP__MAX`, and voltage-state dimensions. The helpers do not defensively validate array lengths.

Format and rotation branches are easy to regress. Chroma formats, RGBE alpha, 4:2:0, 4:2:2, vertical rotations, linear tiling, ODM combine, DSC slice counts, phantom pipes, and MALL modes all have special cases. A change intended for one path can alter another because many helpers share the same output arrays.

Several functions have suspicious or fragile details that deserve care during maintenance: unused parameters are explicitly cast to void in multiple places; `dml32_CalculateDETBufferSize()` uses `DPPPerSurface[k]` in a cap expression inside a loop where the intended surface appears to be `NextSurfaceToAssignDETPiece`; and `dml32_CalculateFlipSchedule()` has an `else if ((GPUVMEnable == true || DCCEnable == true))` branch after an `if (GPUVMEnable == true)`, making the DCC-only path unreachable in that specific branch. These may be intentional model carryovers, but they are risk points for refactors.

## Test and Build Signals

The file itself contains no unit tests, fixtures, or assertions. Verification signals are mostly compile-time and integration-level: successful AMD display/DML build, mode-validation behavior under DCN 3.2 configurations, and optional `__DML_VBA_DEBUG__` traces for formula inspection.

The local DML Makefile builds this file into `dcn32/display_mode_vba_util_32.o`, applies `$(dml_ccflags)` and `$(frame_warn_flag)`, removes `$(dml_rcflags)`, and includes the object in the `DML` object list. Good build signals therefore include compiling the AMD display DML object with those flags and checking for frame-size, unused-variable, conversion, and floating-point warnings.

Runtime or model-regression testing should cover representative combinations of DP, DP2, eDP, and HDMI; DSC and non-DSC; 4:4:4, 4:2:0, 4:2:2, RGBE alpha, and mono-like formats; linear and tiled surfaces; vertical and horizontal rotations; DCC on/off; GPUVM/HostVM on/off with multiple page sizes; MALL full-frame/sub-viewport/phantom/static-screen modes; single and multi-surface blends; ODM disabled, 2:1, 4:1, split, and MSO paths; immediate flip requirements; writeback on/off; and prefetch modes 0 through 3.
