# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn30/display_mode_vba_30.c

## Purpose

`display_mode_vba_30.c` is the DCN 3.0 Display Mode Library VBA implementation for AMD display mode validation and derived timing/bandwidth programming values. The file is explicitly marked as hardware-derived, gcc-parsable logic that should generally remain structurally unchanged because it encodes formulas supplied by hardware engineers.

The implementation computes whether a requested display configuration can be supported on a DCN30 SoC state, chooses the voltage/clock/MPC/ODM configuration, and recalculates the runtime DML outputs for the selected configuration. It covers display pipe setup, DISPCLK/DPPCLK/DCFCLK/DSCCLK calculations, swath and DET buffer sizing, VM/PTE and DCC metadata fetch cost, prefetch scheduling, watermarks, DRAM clock-change support, immediate flip support, urgent burst factors, writeback timing, and stutter efficiency.

## Important APIs/Data Structures

- `void dml30_recalculate(struct display_mode_lib *mode_lib)`: public recalculation entry point. It invokes existing generic DML setup helpers, DCN30 pipe configuration, and the DCN30 clock/prefetch/watermark/performance calculation pass.
- `void dml30_ModeSupportAndSystemConfigurationFull(struct display_mode_lib *mode_lib)`: public mode-support solver. It evaluates format, scale, bandwidth, writeback, clock, DIO/DSC, ROB, prefetch, immediate flip, PTE buffer, cursor, pitch, and viewport constraints over SoC voltage states and MPC-combine choices.
- `double dml30_CalculateWriteBackDISPCLK(...)`: public writeback DISPCLK calculator using horizontal, vertical, and line-buffer constraints, returning the maximum required clock.
- `void dml30_CalculateBytePerPixelAnd256BBlockSizes(...)`: public format/tiling mapper for luma/chroma bytes-per-pixel, DET bytes-per-pixel, and 256-byte block dimensions.
- `Pipe`: local struct used to pass per-plane pipe state into prefetch scheduling. It contains DPPCLK, DISPCLK, pixel clock, deep-sleep DCFCLK, DPP count, scaler/scan state, block geometry, interlace/cursor/vblank/HTotal/DCC/ODM flags.
- `mode_lib->vba` / `struct vba_vars_st`: the central mutable state object. Almost every routine reads input fields from it, writes derived arrays into it, or both.
- Important local constants include `BPP_INVALID`, `BPP_BLENDED_PIPE`, `DCN30_MAX_DSC_IMAGE_WIDTH` (`5184`), and `DCN30_MAX_FMT_420_BUFFER_WIDTH` (`4096`).

Major static helper families:

- DSC delay and BPP: `dscceComputeDelay`, `dscComputeDelay`, `TruncToValidBPP`.
- Prefetch and flip scheduling: `CalculatePrefetchSchedule`, `CalculatePrefetchSourceLines`, `CalculateTWait`, `CalculateFlipSchedule`.
- VM/PTE/DCC metadata: `CalculateVMAndRowBytes`, `CalculateRowBandwidth`, `CalculateMetaAndPTETimes`, `CalculateVMGroupAndRequestTimes`, `CalculateDCCConfiguration`.
- Clocks and latency: `RoundToDFSGranularityUp`, `RoundToDFSGranularityDown`, `CalculateDCFCLKDeepSleep`, `CalculateExtraLatency`, `CalculateExtraLatencyBytes`, `CalculateUrgentLatency`, `UseMinimumDCFCLK`.
- Swath/DET and delivery timing: `CalculateSwathAndDETConfiguration`, `CalculateSwathWidth`, `CalculatePixelDeliveryTimes`.
- Watermark and residency metrics: `CalculateWatermarksAndDRAMSpeedChangeSupport`, `CalculateUrgentBurstFactor`, `CalculateStutterEfficiency`.
- Dynamic metadata and writeback: `CalculateDynamicMetadataParameters`, `CalculateWriteBackDelay`.

## Control Flow

`dml30_recalculate()` is the selected-state recalculation path:

1. Calls `ModeSupportAndSystemConfiguration(mode_lib)` and `PixelClockAdjustmentForProgressiveToInterlaceUnit(mode_lib)`, which are provided outside this file.
2. Calls `DisplayPipeConfiguration()` to compute per-plane bytes-per-pixel, block geometry, swath heights, and DET buffer split for the selected pipe assignment.
3. Calls `DISPCLKDPPCLKDCFCLKDeepSleepPrefetchParametersWatermarksAndPerformanceCalculation()` to fill selected-mode outputs.

`DISPCLKDPPCLKDCFCLKDeepSleepPrefetchParametersWatermarksAndPerformanceCalculation()` performs the selected-mode calculation in phases:

1. Recomputes return bandwidth from DCFCLK, DRAM speed, fabric clock, and host-VM efficiency.
2. Computes writeback DISPCLK, scaler throughput, DPPCLK per plane, DISPCLK with/without ramping, DFS-rounded clocks, and DSCCLK.
3. Computes bytes-per-pixel, swath widths, active read bandwidth, DCFCLK deep sleep, DSC delays, VM/PTE row bytes, prefetch source lines, metadata row bandwidth, urgent extra latency, writeback delay, maximum startup lines, final DRAM clock-change latency, and urgent latency.
4. Iterates `VStartupLines` starting at 13 until prefetch and immediate-flip requirements are satisfied or the maximum startup is exhausted. Each iteration builds a `Pipe` and calls `CalculatePrefetchSchedule()` per active plane, then computes urgent burst factors and total read bandwidth.
5. Computes immediate flip scheduling if enabled, asserts that prefetch mode is supported, then calculates watermarks, writeback DRAM clock-change end positions, pixel delivery times, metadata/PTE/VM timing groups, minimum TTU in vblank, DCC block programming, total bandwidth, startup margin, and stutter efficiency.

`dml30_ModeSupportAndSystemConfigurationFull()` is the exhaustive support-search path:

1. Chooses the state range based on `mode_lib->validate_max_state`, and maps the DRAM self-refresh/clock-change policy into minimum and maximum prefetch modes.
2. Checks scale ratio/taps, source format/tiling/scan constraints, write bandwidth, writeback latency/mode/scaler constraints, and computes source format block sizing.
3. Computes single-DPP swath dimensions, read/write bandwidth, minimum DPPCLK using a single DPP, maximum swath width, and candidate swath/DET configurations.
4. For every voltage state and both MPC-combine modes, computes required DISPCLK/DPPCLK and ODM/MPC choices, including forced ODM for DSC image width and 4:2:0 formatter buffer limits.
5. Checks pipe availability, DSC/DIO constraints, total bandwidth, DCFCLK state, ROB support, vertical-active bandwidth, prefetch support, dynamic metadata support, vratio-in-prefetch support, immediate flip support, and DRAM clock-change support.
6. Validates PTE buffer, cursor, pitch, viewport, and aggregate support flags.
7. Selects `VoltageLevel`, `ModeIsSupported`, `ImmediateFlipSupport`, per-plane `MPCCombineEnable`, `DPPPerPlane`, final `DCFCLK`, `DRAMSpeed`, `FabricClock`, `SOCCLK`, `ReturnBW`, and `maxMpcComb`.

The public utility functions are called from both major paths. `dml30_CalculateBytePerPixelAnd256BBlockSizes()` maps source pixel format and tiling to block geometry; `dml30_CalculateWriteBackDISPCLK()` provides the writeback clock bound used by support checks and selected-mode recalculation.

## Dependencies

Direct includes:

- `dc.h`
- `../display_mode_lib.h`
- `display_mode_vba_30.h`
- `../dml_inline_defs.h`

The implementation depends on DML and DC type definitions and enums such as:

- `struct display_mode_lib`
- `struct vba_vars_st`
- `enum source_format_class`
- `enum dm_swizzle_mode`
- `enum scan_direction_class`
- `enum output_format_class`
- `enum output_encoder_class`
- `enum odm_combine_mode`
- `enum clock_change_support`

It also relies heavily on DML math/debug/assert helpers and constants exposed by the included headers, including `dml_max`, `dml_min`, `dml_max3`, `dml_max4`, `dml_max5`, `dml_min3`, `dml_ceil`, `dml_floor`, `dml_round`, `dml_log2`, `dml_print`, `DTRACE`, `ASSERT`, `noinline_for_stack`, `DC__NUM_DPP__MAX`, and `DC__VOLTAGE_STATES`.

External helper functions called but not defined in this file include `ModeSupportAndSystemConfiguration()`, `PixelClockAdjustmentForProgressiveToInterlaceUnit()`, and `CalculateMinAndMaxPrefetchMode()`.

## Integration Points

- The file is integrated through `display_mode_vba_30.h`, which exposes the DCN30-specific public entry points to the broader DML/DC code.
- Callers populate `mode_lib->vba` and SoC clock-limit fields before invoking mode support or recalculation; this file mutates that same state with support decisions and derived programming values.
- `dml30_ModeSupportAndSystemConfigurationFull()` is the main DCN30 validation backend. It determines whether a mode is supported and records the chosen SoC state and pipe/resource allocation.
- `dml30_recalculate()` consumes the selected state and computes final values used by downstream display programming, including clocks, watermarks, prefetch timings, VM/PTE timing, DCC parameters, writeback timing, and stutter data.
- The BPP/block-size helper is reusable by other DCN30 code paths that need consistent source-format geometry.
- The writeback DISPCLK helper is reusable by validation and final programming paths that need the writeback clock requirement.

## Risks

- The file is formula-dense and mutable-state heavy. Many functions write into shared `mode_lib->vba` arrays, so changing call order or intermediate rounding can cause broad behavior changes.
- Several loops iterate over voltage states, active planes, and MPC choices. Off-by-one or bounds mistakes can corrupt support decisions or selected clock state.
- The implementation mixes `int`, `unsigned int`, `long`, `double`, and `bool` arithmetic. Rounding, truncation, and implicit conversion behavior are part of the hardware model and are risky to alter.
- Many checks depend on exact thresholds such as 13 startup lines, PTE row limits, metadata row limits, 4.0 prefetch vratio, DSC width limit, formatter buffer width, and DET split ratios.
- Some parameters are intentionally unused in public/static helpers and cast to void. Removing them could break ABI/source compatibility with the DCN30 formula interface.
- `ASSERT(v->PrefetchModeSupported)` means invalid intermediate calculations may turn into assertion failures rather than graceful unsupported-mode output.
- The header comment explicitly warns that the code is hardware gospel and may not follow normal kernel style. Mechanical refactors can invalidate traceability to the hardware spreadsheet/model.

## Test/Build Signals

- This file should be build-checked as part of the AMDGPU display/DML compilation path; syntax and type regressions will surface in kernel builds that include DCN30 DML.
- High-signal runtime validation comes from mode-validation coverage across formats, scan directions, DSC, ODM combine, MPC combine, GPUVM/HostVM, DCC, cursor, writeback, immediate flip, and DRAM clock-change policy combinations.
- Useful observable outputs are `ModeIsSupported`, `VoltageLevel`, `DPPPerPlane`, `MPCCombineEnable`, `DCFCLK`, `DISPCLK`, `DPPCLK`, `ReturnBW`, `PrefetchModeSupported`, watermark fields, and immediate flip support fields.
- Debug signals include `DTRACE` clock/read-bandwidth traces and `dml_print` failure messages from prefetch scheduling and bandwidth checks.
- Because the formulas are sensitive to rounding, regression tests should compare numerical outputs against known-good DCN30 DML vectors rather than only checking broad support booleans.
