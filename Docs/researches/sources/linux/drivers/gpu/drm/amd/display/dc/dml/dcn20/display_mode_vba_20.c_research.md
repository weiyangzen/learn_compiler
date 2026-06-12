# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn20/display_mode_vba_20.c

## Purpose

This file implements the DCN 2.0 display mode validation and bandwidth-analysis (VBA) model for AMD display hardware. It is a calculation-heavy translation of hardware-provided display mode equations into C, operating primarily on `struct display_mode_lib` and its embedded `mode_lib->vba` state. The file computes whether a requested display configuration is supportable and derives the selected voltage/SOC state, pipe allocation, display clocks, bandwidths, watermarks, prefetch timing, DSC settings, writeback timing, immediate flip feasibility, and DRAM clock-change behavior.

The file intentionally keeps hardware formula style rather than normal kernel style. Its leading note states that it is "gcc-parseable HW gospel" and should generally remain as-is unless clearly wrong, which makes the implementation closer to a model specification than ordinary driver business logic.

## Important APIs and Data Structures

- `void dml20_recalculate(struct display_mode_lib *mode_lib)`: public recalculation entry point. It runs mode/system configuration, updates fabric/DRAM bandwidth, adjusts pixel clocks for progressive-to-interlace use, configures display pipes, and calculates clocks, prefetch parameters, watermarks, and performance outputs for the chosen mode.
- `void dml20_ModeSupportAndSystemConfigurationFull(struct display_mode_lib *mode_lib)`: public full support-check entry point. It evaluates scale/taps, source format, bandwidth, output/link/DSC, clock, viewport, pipe-count, writeback, cursor, pitch, prefetch, PTE, and vactive bandwidth constraints across SOC states and MPC-combine choices, then selects the first valid voltage level.
- `struct display_mode_lib`: central input/output object included through `../display_mode_lib.h`; this file reads and writes almost everything through `mode_lib->vba`.
- `struct vba_vars_st *locals = &mode_lib->vba`: local alias used in the full validation function so state arrays can be treated as working storage.
- Enumerations from the DML headers drive branches: `source_format_class`, `output_format_class`, `output_encoder_class`, `scan_direction_class`, tiling classes, ODM/MPC modes, DRAM clock-change support states, and validation statuses.
- Constants local to this file:
  - `BPP_INVALID` marks unsupported bits-per-pixel choices.
  - `BPP_BLENDED_PIPE` is used as a special BPP value for blended pipes.
  - `DCN20_MAX_420_IMAGE_WIDTH` caps some 4:2:0 handling.

The important file-local helper APIs are:

- `adjust_ReturnBW()`: clamps effective return bandwidth when DCC compression and ROB/pixel-chunk constraints reduce usable bandwidth.
- `dscceComputeDelay()` and `dscComputeDelay()`: compute DSC encoder/core pixel delays for selected BPC, BPP, slice count/width, and output format.
- `CalculatePrefetchSchedule()`: large helper that computes vblank prefetch timing, destination prefetch lines, VM row requests, prefetch bandwidth, prefetch ratios, update/ready offsets, and error state for one pipe.
- `RoundToDFSGranularityUp()` / `RoundToDFSGranularityDown()`: round display clocks to DFS granularity from the VCO speed.
- `CalculatePrefetchSourceLines()`: computes prefill and source-line requirements from vertical ratio, taps, interlace, swath height, and viewport position policy.
- `CalculateVMAndRowBytes()`: computes macro-tile width, metadata row bytes, pixel PTE bytes per row, PDE/meta PTE frame bytes, row heights, and whether the PTE buffer is exceeded.
- `CalculateTWait()`: selects wait time based on prefetch mode and DRAM/SR/urgent latencies.
- `CalculateRemoteSurfaceFlipDelay()`: computes XFC remote surface flip delay and intermediate fill/drain timing.
- `CalculateWriteBackDelay()`: estimates writeback path delay for luma/chroma scaling.
- `CalculateActiveRowBandwidth()`: derives DCC metadata row bandwidth, DPTE row bandwidth, and qualification row bandwidth.
- `CalculateFlipSchedule()`: computes immediate flip row/VM timing and per-pipe support.
- `TruncToValidBPP()`: truncates requested output BPP to a valid HDMI, DSC, or non-DSC value.
- `dml20_DisplayPipeConfiguration()`: derives swath heights and DET buffer split per plane.
- `dml20_DISPCLKDPPCLKDCFCLKDeepSleepPrefetchParametersWatermarksAndPerformanceCalculation()`: performs post-selection clock, bandwidth, watermark, prefetch, flip, DRAM clock-change, and XFC calculations.

## Control Flow

`dml20_recalculate()` is the short recalculation path:

1. Calls `ModeSupportAndSystemConfiguration(mode_lib)`, an external/common DML routine.
2. Computes `FabricAndDRAMBandwidth` from DRAM speed/channel width/channel count and fabric clock/path width.
3. Calls `PixelClockAdjustmentForProgressiveToInterlaceUnit(mode_lib)`, also external/common DML logic.
4. Calls `dml20_DisplayPipeConfiguration()` to choose swath heights and DET buffer partitioning.
5. Calls `dml20_DISPCLKDPPCLKDCFCLKDeepSleepPrefetchParametersWatermarksAndPerformanceCalculation()` to populate the derived runtime values.

`dml20_ModeSupportAndSystemConfigurationFull()` is the broad validation path:

1. Initializes global support booleans such as scale/taps support and source format/pixel/scan support.
2. Computes per-plane bytes-per-pixel, swath width, read bandwidth, and writeback bandwidth.
3. Iterates available SOC states and two MPC-combine choices, calculating candidate return bandwidth, DCFCLK/DRAM/fabric/SOCCLK values, pipe counts, viewport support, clock requirements, DSC requirements, and prefetch/immediate-flip support.
4. Uses `Calculate256BBlockSizes()`, `CalculateVMAndRowBytes()`, `CalculatePrefetchSourceLines()`, `CalculateActiveRowBandwidth()`, `CalculateRemoteSurfaceFlipDelay()`, and `CalculatePrefetchSchedule()` while evaluating candidate states.
5. Performs support checks for vertical active bandwidth, cursor buffer, pitch alignment, writeback, DSC, DIO, OTG, PTE buffer, and other constraints.
6. Builds `locals->ModeSupport[i][j]` and `locals->ValidationStatus[i]` from the first failing condition per state/choice.
7. Selects `mode_lib->vba.VoltageLevel` starting at `VoltageOverrideLevel`, chooses whether to use MPC combine, and writes the selected `DPPPerPlane`, `DPPCLK`, `DISPCLK`, `DCFCLK`, `DRAMSpeed`, `FabricClock`, `SOCCLK`, `ReturnBW`, ODM combine, DSC enable, and output BPP into `mode_lib->vba`.

`dml20_DISPCLKDPPCLKDCFCLKDeepSleepPrefetchParametersWatermarksAndPerformanceCalculation()` is the longest post-selection path. It:

1. Calculates writeback DISPCLK and per-plane single-DPP DPPCLK requirements.
2. Calculates DISPCLK with/without ramping, rounds DISPCLK and DPPCLK to DFS granularity, and derives global/per-plane DPPCLK.
3. Computes effective return bandwidth, active read bandwidth, urgent latency/watermarks, writeback watermarks, DET buffering, stutter efficiency, DCFCLK deep sleep, stutter watermarks, urgent latency support, DSCCLK, and DSC delay.
4. Computes VM/PTE/meta-row bytes and prefetch source lines for luma/chroma.
5. Iteratively raises `VStartupLines` until prefetch and optional immediate flip requirements are satisfied or the maximum vstartup line budget is exhausted.
6. Calculates prefetch delivery timing, TTU/vblank allowances, DCC/DRAM clock-change support, XFC parameters, and final vstartup behavior.

`dml20_DisplayPipeConfiguration()` runs per plane. It maps source format and tiling to 256-byte block dimensions, derives maximum/minimum swath heights, accounts for scan direction, ODM combine, DPP-per-plane splitting, rounded swath byte size, and then assigns luma/chroma swath heights and DET buffer allocation.

## Dependencies

This file includes:

- `../display_mode_lib.h` for `struct display_mode_lib`, `vba_vars_st`, DML constants, enums, external DML helpers, and validation/status definitions.
- `display_mode_vba_20.h` for its public declarations.
- `../dml_inline_defs.h` for math-like helpers/macros such as `dml_min`, `dml_max`, `dml_floor`, `dml_ceil`, `dml_round`, `dml_pow`, `dml_log2`, `ASSERT`, `DTRACE`, and `dml_print`.

It depends on common DML routines that are not defined in this listed file, including `ModeSupportAndSystemConfiguration()`, `PixelClockAdjustmentForProgressiveToInterlaceUnit()`, `CalculateWriteBackDISPCLK()`, and `Calculate256BBlockSizes()`. The implementation also assumes array bounds and dimensions supplied by shared DML definitions, such as `DC__NUM_DPP__MAX`.

## Integration Points

- The two non-static functions are the intended integration points for the DCN 2.0 display mode library. Other DC code should call them through declarations in `display_mode_vba_20.h`.
- All inputs and outputs are carried in `mode_lib->vba`; there is no independent result object. Callers must initialize the `vba` input fields before invoking the model and then read selected clocks, validation status, pipe allocation, watermarks, bandwidths, and support flags afterward.
- The full validation path writes `ValidationStatus`, `ModeSupport`, selected `VoltageLevel`, `DPPPerPlane`, `DISPCLK`, `DPPCLK`, `DCFCLK`, `DRAMSpeed`, `FabricClock`, `SOCCLK`, `ReturnBW`, ODM combine, DSC, and output BPP values.
- The recalculation path assumes mode support/system configuration has already populated enough fields for final pipe/performance calculations and refreshes derived runtime quantities.
- Debug/trace integration is through `DTRACE()` and `dml_print()` calls, which can expose intermediate DML calculations when tracing is enabled.

## Risks

- The file is formula-dense and stateful. Many outputs depend on earlier writes to `mode_lib->vba`, so small ordering changes can alter validation results.
- Several helpers divide by clocks, bandwidths, ratios, swath heights, and line times. The code has some guards, such as `DPPCLK == 0.0 || DISPCLK == 0.0` in prefetch scheduling and `ASSERT(DISPCLKDPPCLKVCOSpeed != 0)`, but many inputs are assumed valid by the DML setup path.
- Precision and integer truncation are part of the hardware model. The implementation mixes `double`, `unsigned int`, rounded values, and quarter-line quantization; refactoring may accidentally change rounding behavior.
- `CalculatePrefetchSchedule()` has many pointer outputs and resets outputs to zero on error. Callers must interpret the returned boolean as error state and not consume invalid partial results.
- `CalculateFlipSchedule()` divides immediate flip bandwidth by `TotImmediateFlipBytes`; valid callers must avoid paths where the total is zero but GPUVM/DCC timing still requires that division.
- The code uses selected voltage-level indexes after validation. If no valid voltage level is found, downstream indexing into per-state arrays can be hazardous unless caller or surrounding DML code guarantees a valid mode or handles the invalid sentinel consistently.
- The opening note warns against style-driven rewrites. The highest risk is changing model equivalence to hardware-provided equations rather than ordinary C correctness.

## Test and Build Signals

- The file should be build-checked as part of the AMD display/DCN DML compilation unit. A useful basic signal is that `display_mode_vba_20.c` compiles with its paired header and common DML headers without new warnings.
- Functional validation should compare selected validation status, voltage level, clock values, bandwidth values, watermarks, and support flags against known-good DML vectors for DCN 2.0 modes.
- Important scenario coverage includes multiple planes, 4:2:0 formats, DCC enabled/disabled, GPUVM enabled/disabled, DSC enabled with multiple slice counts, ODM combine, MPC combine, writeback enabled, XFC enabled, cursor-heavy planes, interlace/progressive-to-interlace paths, and edge prefetch modes.
- Regression signals should focus on unchanged rounding: DFS clock rounding, BPP truncation, quarter-line prefetch quantization, swath size rounding, PTE/meta row byte calculation, and validation failure status ordering.
- Since this is a kernel driver model file, runtime failures may appear as unsupported display modes, wrong clock programming, flicker/underflow under bandwidth pressure, bad DRAM clock-change decisions, or immediate flip/prefetch instability rather than local unit-test failures.
