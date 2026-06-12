# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn32/display_mode_vba_32.c

## Purpose
This file implements the DCN 3.2 display mode VBA path for AMD's display mode library. It validates whether a requested display configuration fits the DCN32 hardware and memory-system constraints, then derives the selected-mode clocks, pipe allocation, swath/DET layout, prefetch schedule, immediate flip support, watermark values, MALL behavior, and stutter-efficiency outputs stored in `struct display_mode_lib`.

The implementation is formula-heavy and stateful: most inputs, scratch arrays, and final outputs live in `mode_lib->vba`. The file keeps only a few local entry points and delegates many detailed equations to the DCN32 utility layer.

## Important APIs/Data Structures
- `dml32_recalculate(struct display_mode_lib *mode_lib)`: selected-mode recalculation path. It refreshes generic mode/system configuration, recomputes maximum DET and compressed-buffer sizing, adjusts progressive-to-interlace pixel clocks, then runs the main clock/prefetch/watermark/performance calculation.
- `dml32_ModeSupportAndSystemConfigurationFull(struct display_mode_lib *mode_lib)`: full support search. It checks global and per-plane constraints across voltage states and the two MPC-combine choices, selects the viable state, and writes selected clocks, topology, output-link, compression, watermark, and memory fields back to `mode_lib->vba`.
- `DISPCLKDPPCLKDCFCLKDeepSleepPrefetchParametersWatermarksAndPerformanceCalculation()`: static selected-mode calculation pipeline. It computes DISPCLK/DPPCLK/DSCCLK, byte/block sizes, swath/DET, DCFCLK deep sleep, MALL surface sizing, VM/PTE row data, urgent latency, prefetch scheduling, immediate flip scheduling, watermarks, delivery times, DCC programming fields, VStartup adjustment, maximum bandwidth, and stutter efficiency.
- `mode_support_configuration()`: static gate combiner that converts the many individual support booleans into `ModeSupport[state][mpc]`, honoring `validate_max_state` and the final p-state/FCLK/USR/immediate-flip requirements.
- `DmlPipe`, `SurfaceParameters`, `SOCParameters`, `Watermark`, and the `dummy_vars` storage under `struct vba_vars_st`: utility-facing parameter bundles and scratch fields used to pass large equation inputs without adding local stack-heavy structures.
- Key sentinels and constants come through the header: `BPP_INVALID`, `BPP_BLENDED_PIPE`, `__DML_VBA_MIN_VSTARTUP__`, `MEM_STROBE_FREQ_MHZ`, `DCFCLK_FREQ_EXTRA_PREFETCH_REQ_MHZ`, and `MEM_STROBE_MAX_DELIVERY_TIME_US`.

## Control Flow
`dml32_recalculate()` is the shorter path for an already selected configuration:

1. Calls `ModeSupportAndSystemConfiguration(mode_lib)` to refresh common DML state.
2. Calls `dml32_CalculateMaxDETAndMinCompressedBufferSize()` to derive total DET capacity, nominal DET, and compressed-buffer minimums.
3. Calls `PixelClockAdjustmentForProgressiveToInterlaceUnit(mode_lib)`.
4. Calls the static calculation pipeline for clocks, prefetch, watermarks, delivery timings, DCC configuration, VStartup adjustment, bandwidth accounting, and stutter efficiency.

The static calculation pipeline proceeds in dependency order. It starts with writeback DISPCLK and per-plane required DISPCLK/DPPCLK, computes pixel/block sizes and swath widths, partitions DET and compressed buffers, calculates DCFCLK deep sleep and DSCCLK/DSC delay, marks immediate-flip-required surfaces, sizes MALL residency, and builds `SurfaceParameters` for VM row/swath calculation. It then computes return-bandwidth effects, urgent latency, writeback delay, urgent burst factors, maximum VStartup lines, and iterates VStartup from `__DML_VBA_MIN_VSTARTUP__` until prefetch plus required immediate flip are supported or the maximum startup window is exhausted. After that it calculates watermarks and p-state/FCLK/USR support, delivery and VM/PTE request times, DCC configuration, final VStartup-derived fields, read/write bandwidth totals, and stutter/Z8 stutter efficiency.

`dml32_ModeSupportAndSystemConfigurationFull()` is the exhaustive validation path:

1. Establishes `start_state` from `validate_max_state`, then checks scaler ratio/taps, format/tiling/scan legality, read and write bandwidth, writeback latency, writeback unit count, writeback scaling, per-plane DPPCLK/SCL throughput, and maximum swath widths.
2. Computes a single-DPP swath/DET baseline and detects MPC-combine policy incompatibilities.
3. For each voltage state and MPC-combine choice, chooses ODM mode with and without DSC, calculates output link requirements, assigns DPP counts, may add MPC combine for bandwidth/unbounded-request reasons, and validates DISPCLK/DPPCLK and pipe availability.
4. Checks OTG, HDMI FRL, DP 2.0 stream/output counts, DSC input BPC, multistream slots, link capacity, DP-rate consistency, MSO/ODM link restrictions, DTBCLK, ODM-combine restrictions, DSC clocks, DSC unit/slice counts, and DSC delays.
5. For each state/combination, computes swath/DET, MALL surface size, VM/PTE rows, projected DCFCLK deep sleep, return bandwidth, urgent latency, active bandwidth, prefetch schedule, prefetch bandwidth, dynamic metadata support, VRatio-in-prefetch support, immediate flip support, DRAM/FCLK change support, and USR retraining support.
6. Runs final cursor, pitch, and viewport checks, calls `mode_support_configuration()`, selects a voltage level and maximum MPC-combine choice, then copies selected DPP/ODM/DSC/FEC/output-BPP, clocks, return bandwidth, DET, swath, watermark, urgent-latency, and deep-sleep fields into the current `mode_lib->vba` state.

## Dependencies
- Includes `dc.h`, `../display_mode_lib.h`, `display_mode_vba_32.h`, `../dml_inline_defs.h`, and `display_mode_vba_util_32.h`.
- Uses generic DML setup helpers such as `ModeSupportAndSystemConfiguration()` and `PixelClockAdjustmentForProgressiveToInterlaceUnit()`.
- Depends heavily on DCN32 utility functions, including `dml32_CalculateWriteBackDISPCLK()`, `dml32_CalculateRequiredDispclk()`, `dml32_CalculateSinglePipeDPPCLKAndSCLThroughput()`, `dml32_CalculateDPPCLK()`, `dml32_CalculateBytePerPixelAndBlockSizes()`, `dml32_CalculateSwathWidth()`, `dml32_CalculateSwathAndDETConfiguration()`, `dml32_CalculateDCFCLKDeepSleep()`, `dml32_DSCDelayRequirement()`, `dml32_CalculateSurfaceSizeInMall()`, `dml32_CalculateVMRowAndSwath()`, `dml32_CalculateExtraLatency()`, `dml32_CalculateTWait()`, `dml32_CalculatePrefetchSchedule()`, `dml32_CalculatePrefetchBandwithSupport()`, `dml32_CalculateFlipSchedule()`, `dml32_CalculateWatermarksMALLUseAndDRAMSpeedChangeSupport()`, and `dml32_CalculateStutterEfficiency()`.
- Uses math and diagnostic helpers from `dml_inline_defs.h`, including `dml_min`, `dml_max`, `dml_max3`, `dml_max4`, `dml_ceil`, `dml_floor`, `dml_print`, and `ASSERT`-style debug behavior.
- Relies on enums and policy values from the DML/DC headers: source formats, tiling modes, rotations/scans, writeback formats, output encoders, output formats, DP rates, ODM modes, MPC policies, MALL p-state modes, immediate flip requirements, DRAM/FCLK change support, and validation booleans.

## Integration Points
- The two non-static functions are the DCN32-facing entry points declared by `display_mode_vba_32.h`; the rest of the file is private implementation.
- Callers integrate by initializing `mode_lib->vba` with SoC, IP, plane, timing, link, memory, MALL, VM, writeback, DCC, DSC, and policy inputs, then reading the mutated `mode_lib->vba` outputs.
- Selected topology outputs include `VoltageLevel`, `ModeIsSupported`, `maxMpcComb`, `DPPPerPlane[]`, `MPCCombineEnable[]`, `ODMCombineEnabled[]`, `DSCEnabled[]`, `FECEnable[]`, `OutputBpp[]`, `OutputType[]`, and `OutputRate[]`.
- Clock and memory outputs include `DISPCLK`, `DPPCLK[]`, `DCFCLK`, `DCFCLKDeepSleep`, `DSCCLK_calculated[]`, `DRAMSpeed`, `FabricClock`, `SOCCLK`, `ReturnBW`, DET sizes, compressed-buffer sizes, and unbounded-request state.
- Timing outputs include prefetch destination lines, VM/PTE request lines, VRatio prefetch, required prefetch bandwidth, flip request lines, delivery times, metadata/PTE times, `VStartup[]`, `MIN_DST_Y_NEXT_START[]`, `VREADY_AT_OR_AFTER_VSYNC[]`, and dynamic metadata timing.
- Power-management integration is represented by DRAM/FCLK change support, USR retraining support, MALL use, stutter and Z8 stutter efficiency, urgent/stutter/DRAM/FCLK/writeback watermarks, and `DCHUBBUB_ARB_CSTATE_MAX_CAP_MODE`.

## Risks
- Numerical regressions are the main risk. Rounding, unit conversions, loop order, and comparison thresholds encode hardware-model behavior and can change validation outcomes.
- The shared `mode_lib->vba` object is both input and scratch/output storage. Reordering helper calls can consume stale fields or overwrite values needed later.
- State loops mix `start_state`, `v->soc.num_states`, and selected voltage indices. Off-by-one changes can affect the special maximum-state path and arrays that also store terminal/fallback state data.
- Prefetch and immediate-flip support are tightly coupled. Host VM can require immediate flip for invalidation even when users did not explicitly require it, so simplifying that logic can create invalid modes.
- MALL, phantom pipe, DRAM clock change, FCLK change, and USR retraining gates interact with voltage-state selection. A mode may be valid only at the maximum state or only with a specific prefetch mode.
- Several calculations assume nonzero clocks, totals, bandwidths, dimensions, and buffer sizes. The model mostly trusts upstream validation rather than guarding every division.
- The code uses large `dummy_vars` arrays to satisfy utility signatures. A wrong dummy slot or output pointer can silently corrupt later calculations.
- The file intentionally mirrors hardware-model equations more than idiomatic kernel C. Cosmetic refactors can break traceability and numerical equivalence.

## Test/Build Signals
- Basic build signal: the AMDGPU DC/DML build should compile this file with the DCN32 utility headers and resolve only `dml32_recalculate` and `dml32_ModeSupportAndSystemConfigurationFull` as external entry points.
- Validation signal: known DCN32 mode vectors should preserve `ModeIsSupported`, `VoltageLevel`, `ValidationStatus`-equivalent support flags, DPP/MPC/ODM allocation, DSC/FEC/output-BPP decisions, link support, and selected clocks.
- Timing signal: regression coverage should compare prefetch support, VStartup, destination lines, VM/PTE row lines, dynamic metadata support, immediate flip support, delivery times, and watermark values.
- Memory/power signal: tests should cover MALL full-frame/sub-viewport/phantom-pipe use, GPUVM and HostVM combinations, DCC on/off, unbounded requests, DRAM/FCLK change requirements, USR retraining, stutter, and Z8 stutter.
- Boundary scenarios worth exercising include DP 2.0 and multistream links, DSC and non-DSC outputs, 2:1 and 4:1 ODM, MPC combine policies, writeback enabled, 4:2:0 and 4:4:4 formats, RGBE alpha, linear versus tiled surfaces, rotated scans, high cursor bandwidth, interlace with progressive-to-interlace handling, and maximum-state-only validation.
- There are no standalone unit tests in this source file; confidence comes from full DML validation vectors, kernel/display builds, debug `dml_print()` traces when enabled, and comparison against expected hardware-model outputs.
