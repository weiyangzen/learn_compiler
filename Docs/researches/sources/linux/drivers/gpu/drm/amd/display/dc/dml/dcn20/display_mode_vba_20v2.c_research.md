# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn20/display_mode_vba_20v2.c

## Purpose

This file implements the DCN 2.0v2 Display Mode Library VBA calculations. It is a hardware-derived validation and configuration model for AMD display modes: it checks whether a set of planes, timings, formats, writeback paths, DSC settings, memory parameters, and clock states can be supported, then computes the selected voltage state, pipe layout, clocks, bandwidth, prefetch timing, watermark values, immediate flip support, and related per-plane programming data.

The file explicitly warns that it is "gcc-parseable HW gospel" from hardware engineers and intentionally does not follow normal Linux style. That context matters: many formulas are direct hardware model translations, and local refactors carry high regression risk even when the code looks repetitive or awkward.

## Important APIs and Data Structures

- `dml20v2_recalculate(struct display_mode_lib *mode_lib)` is the high-level recalculation entry point. It runs mode support/system configuration, recomputes fabric/DRAM bandwidth, applies pixel clock adjustments for progressive-to-interlace, computes display pipe configuration, and computes clocks, prefetch, watermark, and performance outputs.
- `dml20v2_ModeSupportAndSystemConfigurationFull(struct display_mode_lib *mode_lib)` is the full validation and state selection engine. It populates many fields under `mode_lib->vba`, including support booleans, per-state bandwidth values, DPP counts, DISPCLK/DPPCLK requirements, DSC requirements, immediate flip support, selected voltage level, and final clocks.
- `dml20v2_DisplayPipeConfiguration()` computes swath heights and DET buffer splits per active plane from source format, tiling, scan direction, DPP-per-plane, ODM combine, and viewport geometry.
- `dml20v2_DISPCLKDPPCLKDCFCLKDeepSleepPrefetchParametersWatermarksAndPerformanceCalculation()` computes required display clocks, return bandwidth, urgent watermark, deep sleep/prefetch values, row/VM bytes, flip timing, and final per-plane performance fields after the selected mode is known.
- Helper calculators include `adjust_ReturnBW`, `CalculateDelayAfterScaler`, `CalculatePrefetchSchedule`, `CalculatePrefetchSourceLines`, `CalculateVMAndRowBytes`, `CalculateTWait`, `CalculateRemoteSurfaceFlipDelay`, `CalculateWriteBackDelay`, `CalculateActiveRowBandwidth`, `CalculateFlipSchedule`, `dscceComputeDelay`, `dscComputeDelay`, `TruncToValidBPP`, and DFS rounding helpers.
- The central data structure is `struct display_mode_lib`, especially its `vba` member. The file reads and writes dense arrays indexed by active plane, voltage state, MPC combine mode, and pipe/plane number. Important categories include `NumberOfActivePlanes`, `SourcePixelFormat`, `SurfaceTiling`, `SourceScan`, `Viewport*`, `Pitch*`, `DCCEnable`, `GPUVMEnable`, `HTotal`, `PixelClock`, `VRatio`, `HRatio`, `DPPPerPlane`, `ODMCombineEnabled`, `Writeback*`, `DSC*`, `ReturnBW*`, `Prefetch*`, `VStartup`, and validation status fields.

## Control Flow

`dml20v2_recalculate()` is the compact public orchestration path. It first calls `ModeSupportAndSystemConfiguration(mode_lib)`, then derives `FabricAndDRAMBandwidth`, adjusts pixel clocks for progressive-to-interlace handling, computes pipe configuration, and finally computes the detailed clock/prefetch/watermark outputs.

`dml20v2_ModeSupportAndSystemConfigurationFull()` is much larger and organized as a sequence of validation phases. It first checks scaler ratios/taps, source format/tiling/scan compatibility, read and write bandwidth, DCC presence, per-state return bandwidth, writeback latency/mode/scaling support, ROB support, and clock requirements. It then evaluates pipe count, OTG/DSC/DIO limits, viewport and swath requirements, VM/PTE row bytes, prefetch feasibility, immediate flip bandwidth, vertical active bandwidth, PTE buffer sizing, cursor support, and pitch alignment. At the end it assigns `ValidationStatus`, chooses the lowest supported voltage state from `VoltageOverrideLevel` upward, decides MPC combine, and writes final selected DPP, DISPCLK, DCFCLK, DRAM, fabric, SOC, ODM, DSC, and output bpp values.

The prefetch path is iterative. For each candidate state and MPC combine option, the code starts from `MinPrefetchMode` and advances up to `MaxPrefetchMode` until both general prefetch support and prefetch VRatio support pass. Each iteration calls `CalculateTWait`, optional `CalculateRemoteSurfaceFlipDelay`, `CalculateDelayAfterScaler`, and `CalculatePrefetchSchedule`, then derives VM row bandwidths and checks return bandwidth limits.

The pipe configuration path computes bytes-per-pixel, 256-byte block geometry, maximum/minimum swath heights, swath width after ODM/DPP splitting, rounded swath byte footprints, and DET buffer split between luma and chroma. The logic diverges heavily for RGB/mono-like 4:4:4 formats versus YUV 4:2:0, linear versus tiled modes, horizontal versus vertical scan, and ODM combine.

## Dependencies

The file includes `../display_mode_lib.h`, `display_mode_vba_20v2.h`, and `../dml_inline_defs.h`. It depends on DML math and utility helpers/macros such as `dml_min`, `dml_max`, `dml_max3`, `dml_max5`, `dml_ceil`, `dml_floor`, `dml_round`, `dml_round_to_multiple`, `dml_pow`, `DTRACE`, `ASSERT`, and `dml_print`. It also relies on enum and struct definitions for source formats, output formats, scan direction, tiling, ODM combine, validation statuses, and SoC/IP/VBA parameter blocks.

The implementation calls external or separately defined DML routines visible by name in the file, including `ModeSupportAndSystemConfiguration`, `PixelClockAdjustmentForProgressiveToInterlaceUnit`, and `CalculateWriteBackDISPCLK`.

## Integration Points

The exported functions are declared by `display_mode_vba_20v2.h`, making this file the DCN20v2 VBA backend consumed by surrounding display mode validation code. Callers provide a populated `struct display_mode_lib`; this file mutates `mode_lib->vba` in place and leaves selected state and calculated programming parameters for later register-programming and validation stages.

The file integrates conceptually with request/deadline programming code by producing values such as swath dimensions, DPP counts, prefetch ratios, VM/meta row byte counts, watermarks, urgent latency, and immediate flip support. Those values are the same domain consumed by DCN20 request queue and DLG calculators.

DSC integration is handled through delay and bpp calculations (`dscceComputeDelay`, `dscComputeDelay`, `TruncToValidBPP`) and by setting per-plane `DSCEnabled` and `OutputBpp` selections after state validation.

Writeback integration is handled through writeback bandwidth, latency, scaling/taps checks, display clock requirements, and `CalculateWriteBackDelay`.

## Risks

- The formulas are hardware model translations. Small changes to rounding, integer truncation, loop bounds, or "awkward" duplicated calculations can change validation outcomes or programmed timing margins.
- Many arrays are indexed by active plane, voltage state, and MPC combine mode without local bounds checks. Correctness depends on callers and shared DML structures providing consistent dimensions and initialized values.
- Division by clock, bandwidth, ratio, pitch, and byte-per-pixel fields is pervasive. Zero or unsupported inputs can produce invalid results except where explicit checks exist.
- `mode_lib->vba.VoltageLevel` is used to index per-state arrays after selection. If no mode is supported, it is set to `soc.num_states + 1`, so downstream assumptions about a valid selected state are sensitive.
- The prefetch loop has several failure resets that zero calculated outputs. Consumers must respect the corresponding support flags instead of using zeroed timing values as valid programming data.
- Register-sized constraints are partly enforced via `ASSERT` in helper paths, but many mode support decisions are soft boolean failures. Debug versus production assertion behavior can affect how failures surface.
- Some comments flag uncertainty or historical concerns, such as duplicated return bandwidth calculations and a remote surface flip delay formula that may not match the programming guide.

## Test and Build Signals

This file is intended to be compiled as C in the kernel/driver build and uses only C-visible helper macros and structs. It has no standalone test harness in the listed files.

Runtime/debug validation signals include `ASSERT` checks for clock and register-range assumptions, `DTRACE` clock/bandwidth traces, and `dml_print` diagnostics for prefetch, bandwidth, and remote flip calculations. The strongest functional signals are changes in `mode_lib->vba.ValidationStatus`, `ModeSupport`, `VoltageLevel`, `ImmediateFlipSupport`, selected clocks, and prefetch support flags for known display configurations.

Because the file is hardware-derived, build success is necessary but insufficient. Meaningful validation requires comparing calculated DML outputs against known-good DCN20v2 mode validation cases, especially for boundary modes involving DSC, 4:2:0, DCC, GPUVM, ODM combine, writeback, cursor, immediate flip, and high bandwidth/prefetch pressure.
