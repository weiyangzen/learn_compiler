# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn21/display_mode_vba_21.c

## Purpose
This file is the DCN 2.1 display mode VBA implementation for AMD display mode library calculations. It evaluates whether a requested display configuration can be supported by the SoC/display hardware and, once a mode is selected, derives the clocks, pipe topology, prefetch timing, VM/PTE traffic, immediate flip feasibility, and watermark values that downstream display code consumes through `struct display_mode_lib`.

The opening note says the file is "gcc-parsable HW gospel" from hardware engineers and intentionally does not follow normal kernel style. That is an important maintenance signal: the value of this file is numerical fidelity to the hardware spreadsheet/model rather than idiomatic C structure.

## Important APIs/Data Structures
- `dml21_ModeSupportAndSystemConfigurationFull(struct display_mode_lib *mode_lib)`: exhaustive mode-support and system-configuration evaluator. It walks voltage states and two MPC-combine choices, computes support flags, chooses the first viable voltage level, and writes selected state back into `mode_lib->vba`.
- `dml21_recalculate(struct display_mode_lib *mode_lib)`: recalculation path for an already chosen mode. It runs generic mode/system setup helpers, pixel-clock adjustment, pipe configuration, and the DCN 2.1 clock/prefetch/watermark calculation path.
- `Pipe`: local compact per-plane pipe descriptor passed into `CalculatePrefetchSchedule()`. It carries DPP/DISP/pixel/DCFCLK clocks, DPP count, scaler and scan state, block dimensions, interlace/cursor/vblank values, and horizontal total.
- `HostVM`: local descriptor for host VM enablement and page-table levels used to model VM fetch overhead.
- `BPP_INVALID` and `BPP_BLENDED_PIPE`: sentinel output BPP values used by display IO support checks.
- `DCN21_MAX_DSC_IMAGE_WIDTH` and `DCN21_MAX_420_IMAGE_WIDTH`: DCN 2.1 limits that can force ODM combine when DSC or 4:2:0 image width exceeds supported single-pipe limits.
- Static helpers implement the model: DSC delay (`dscceComputeDelay()`, `dscComputeDelay()`), DFS clock rounding, DCC setup, prefetch source-line calculation, VM/PTE row byte accounting, active row bandwidth, immediate flip schedule, writeback delay, watermarks/DRAM-clock-change support, DCFCLK deep sleep, DET buffer split, urgent burst factor, delivery times, metadata/PTE timing, and extra latency.

Almost all persistent inputs and outputs live in `mode_lib->vba`, a large shared state object supplied by `display_mode_vba.h`. The local `struct vba_vars_st *locals = &mode_lib->vba` aliases in the major entry points emphasize that most arrays are scratch and result fields inside that shared VBA state.

## Control Flow
`dml21_recalculate()` is the shorter selected-mode path:

1. Calls `ModeSupportAndSystemConfiguration(mode_lib)` and `PixelClockAdjustmentForProgressiveToInterlaceUnit(mode_lib)`, both provided by included DML infrastructure.
2. Calls `DisplayPipeConfiguration()` to compute per-plane swath heights and DET buffer partitioning from pixel format, tiling, scan direction, ODM combine, DPP count, and viewport size.
3. Calls `DISPCLKDPPCLKDCFCLKDeepSleepPrefetchParametersWatermarksAndPerformanceCalculation()` to calculate final clocks, bandwidth, prefetch schedule, immediate flip support, watermarks, and timing output fields for the selected mode.

`dml21_ModeSupportAndSystemConfigurationFull()` is the exhaustive validation path:

1. Performs early global and per-plane support checks: scaler ratio/taps, source format/scan/tiling/DCC legality, read/write bandwidth, writeback latency/mode/scaling, reorder buffer, cursor support, pitch alignment, OTG count, viewport size, pipe count, and DIO/DSC capability.
2. Computes per-plane bytes per pixel, read bandwidth, writeback bandwidth, return bandwidth per voltage state, minimum DPPCLK, maximum swath widths, 256-byte block dimensions, DPP allocation, ODM combine decisions, DISPCLK/DPPCLK support, DSC/FEC/output-BPP requirements, DSC delay, and PTE/DCC metadata sizes.
3. For each voltage state and MPC-combine option, computes projected DCFCLK deep sleep, swath height, VM/PTE row bytes, active row bandwidth, extra latency, writeback delay, maximum startup, prefetch mode range, prefetch schedules, urgent burst factors, bandwidth support, VRatio-in-prefetch support, immediate flip support, and DRAM clock-change support.
4. Converts the support checks into `enum dm_validation_status` in priority order. A state/combination is viable only if all gates pass.
5. Selects the first viable voltage state at or above `VoltageOverrideLevel`, chooses MPC combine according to availability and `WhenToDoMPCCombine`, then writes selected `VoltageLevel`, `ImmediateFlipSupport`, `DPPPerPlane[]`, `DPPCLK`, `DISPCLK`, `maxMpcComb`, DCFCLK/DRAM/Fabric/SOCCLK/ReturnBW, `ODMCombineEnabled[]`, `DSCEnabled[]`, and `OutputBpp[]`.

The prefetch path is central in both entry points. `CalculatePrefetchSchedule()` receives a compact `Pipe`, VM parameters, DSC delay, DML delay constants, source-line estimates, byte counts, and latency terms. It computes scaler exit offsets, vupdate/vready timing, available destination lines, VM/meta row request lines, required prefetch bandwidth, prefetch VRatio, required luma/chroma prefetch bandwidth, and register-bound values. It returns an error boolean; callers turn that into prefetch support failures.

## Dependencies
- Includes `../display_mode_lib.h`, `../dml_inline_defs.h`, `../display_mode_vba.h`, and local `display_mode_vba_21.h`.
- Uses DML math/logging/assert helpers such as `dml_min`, `dml_max`, `dml_max3`, `dml_max5`, `dml_ceil`, `dml_floor`, `dml_round`, `dml_log2`, `dml_print`, `DTRACE`, and `ASSERT`.
- Depends on enums and constants from DML headers, including source pixel formats, output formats, output encoders, swizzle modes, scan directions, ODM combine modes, validation statuses, and `DC__NUM_DPP__MAX`.
- Calls common DML helper functions not defined in this file, including `ModeSupportAndSystemConfiguration()`, `PixelClockAdjustmentForProgressiveToInterlaceUnit()`, `CalculateWriteBackDISPCLK()`, `Calculate256BBlockSizes()`, and `CalculateMinAndMaxPrefetchMode()`.
- Depends heavily on the shape and units of `struct display_mode_lib` and its `vba` member; array dimensions, per-plane indexing, and voltage-state indexing must match the surrounding DML infrastructure.

## Integration Points
- The header exposes only `dml21_recalculate()` and `dml21_ModeSupportAndSystemConfigurationFull()`, so external integration should treat this file as an implementation of those two DCN 2.1 DML entry points.
- Callers provide all mode, plane, SoC, and policy inputs through `mode_lib->vba`; this file mutates that same structure with validation results and selected programming parameters.
- Selected-mode outputs include clock requirements (`DISPCLK`, `DPPCLK`, `DCFCLK`, `DCFCLKDeepSleep`, `DSCCLK_calculated`), topology (`DPPPerPlane`, `ODMCombineEnabled`, `DSCEnabled`, `OutputBpp`), prefetch fields (`VStartup`, destination lines, VM/PTE row lines, required bandwidths, VRatio prefetch), flip support, delivery timing, metadata/PTE timing, and watermarks.
- Validation status integrates with the wider DML/DC validation pipeline through `locals->ValidationStatus[i]` and the final selected `VoltageLevel`.
- Display IO integration is encoded in HDMI/DP/eDP output-BPP selection, DSC/FEC requirements, PHYCLK checks, link lane count, downspreading, and output format constraints.
- Memory-system integration is encoded through return bandwidth, fabric/DRAM clock state, GPUVM/HostVM, PTE buffer sizing, DCC metadata rows, urgent latency, ROB size, DET buffering, DRAM clock-change support, and stutter watermarks.

## Risks
- Numerical regressions are high risk. Many formulas model hardware timing/register constraints directly, and small-looking changes to rounding, comparison order, or units can change mode validation outcomes.
- The file relies on pervasive shared mutable state in `mode_lib->vba`. A helper can both consume and overwrite fields that later helpers depend on, so reordering calculations is risky.
- Several loops use `i <= mode_lib->vba.soc.num_states`; array sizing must allow that inclusive terminal state.
- `CalculatePrefetchSchedule()` has many coupled output pointers and resets most outputs on error. Callers must treat a true return value as invalid and not use partially calculated values.
- Division-by-zero hazards are mostly handled by model assumptions rather than defensive checks. Examples include clock fields, line time inputs, swath dimensions, bandwidths, and VM/PTE group sizing.
- Host VM and GPUVM paths multiply metadata and PTE cost by page-table depth and cached-level assumptions; incorrect VM inputs can disproportionately affect prefetch and immediate-flip support.
- The DSC/output-BPP code uses sentinels and format-specific truncation rules. Mixing integer sentinel values with fractional DSC BPP values makes type and comparison changes dangerous.
- The code intentionally diverges from Linux style and mirrors a hardware model. Refactoring for readability can accidentally invalidate correspondence with the source model.

## Test/Build Signals
- Basic build signal: this file should compile as part of the AMDGPU DC/DML code with the included DML headers. Because only two external symbols are exported, missing prototypes or signature drift should appear quickly at compile time.
- Validation signal: mode-validation tests or driver bring-up should show unchanged `ValidationStatus`, selected voltage level, DPP allocation, ODM/DSC decisions, output BPP, prefetch support, immediate flip support, and watermark values for known DCN 2.1 modes.
- Runtime/debug signal: `dml_print()` and `DTRACE()` output around prefetch failure, bandwidth violation, VM/PTE byte counts, remote-surface flip delay, and calculated clocks can indicate which gate changed.
- Boundary scenarios worth covering include 4:2:0 formats, 64/32/16/8 bpp formats, linear and tiled surfaces, DCC on/off, GPUVM and HostVM on/off, high-width DSC/4:2:0 requiring ODM combine, writeback enabled, multiple cursors, multiple planes sharing timing, MPC combine options, and immediate flip with host VM.
- There are no standalone unit tests in this file. Confidence depends on full DML validation vectors, kernel/display build coverage, and comparison against hardware-model expected values.
