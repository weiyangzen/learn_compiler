# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn31/display_mode_vba_31.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_01f1ec7d2395_0001: lines 1-6775
- chunk_652d99fb4170_0002: lines 6776-7252

## Synthesized Findings

### chunk_01f1ec7d2395_0001 lines 1-6775

# Chunk Research: chunk_01f1ec7d2395_0001

Source path: `sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn31/display_mode_vba_31.c`  
Line range: 1-6775

## Scope And Role

This chunk is the first 6,775 lines of the DCN 3.1 Display Mode Library VBA implementation. It contains the file banner, includes, local constants, the `Pipe` scratch structure, static helper declarations, the main DCN31 recalculate entry point, the full mode-support/SoC-configuration implementation, and most of the post-validation timing, bandwidth, watermark, and stutter calculations.

The range ends inside `CalculateSwathAndDETConfiguration()` at line 6775. That helper's branch selection for swath heights and DET allocation continues outside this chunk, and several helpers declared or called here are defined only after the requested line range.

## APIs And Visible Functions

Public/non-static functions defined in this chunk:

- `dml31_recalculate(struct display_mode_lib *mode_lib)` at lines 659-668. This is registered as the DCN31 recalculate callback by `display_mode_lib.c`; it refreshes mode support, applies progressive-to-interlace pixel-clock adjustment, computes display pipe configuration, then calculates clocks, prefetch, watermarks, and performance outputs.
- `dml31_CalculateWriteBackDISPCLK(...)` at lines 3366-3386. This is exported through `display_mode_vba_31.h` and returns the maximum writeback DISPCLK requirement across horizontal, vertical, and line-buffer limited formulas.
- `dml31_ModeSupportAndSystemConfigurationFull(struct display_mode_lib *mode_lib)` at lines 3799-5555. This is the DCN31 validation callback. It evaluates support across voltage states and two MPC-combine choices, selects the chosen voltage/MPC combination, and writes many `mode_lib->vba` result fields.

Important static helpers fully defined in this chunk:

- DSC delay/link helpers: `dscceComputeDelay()`, `dscComputeDelay()`, and `TruncToValidBPP()`.
- Prefetch and VM helpers: `CalculatePrefetchSchedule()`, `CalculatePrefetchSchedulePerPlane()`, `CalculatePrefetchSourceLines()`, `CalculateVMAndRowBytes()`, `CalculateRowBandwidth()`, `CalculateFlipSchedule()`, `CalculateMetaAndPTETimes()`, and `CalculateVMGroupAndRequestTimes()`.
- Clock/timing helpers: `RoundToDFSGranularityUp()`, `RoundToDFSGranularityDown()`, `CalculateTWait()`, `CalculateWriteBackDelay()`, `CalculateVupdateAndDynamicMetadataParameters()`, `CalculateDCFCLKDeepSleep()`, and `CalculatePixelDeliveryTimes()`.
- Compression/watermark/stutter helpers: `CalculateDCCConfiguration()`, `CalculateWatermarksAndDRAMSpeedChangeSupport()`, `CalculateUrgentBurstFactor()`, `CalculateStutterEfficiency()`, and `PatchDETBufferSizeInKByte()`.

Static helpers declared or called here but not defined by line 6775:

- `CalculateSwathWidth()`
- `CalculateExtraLatency()`
- `CalculateExtraLatencyBytes()`
- `CalculateUrgentLatency()`
- `UseMinimumDCFCLK()`
- `CalculateUnboundedRequestAndCompressedBufferSize()`
- `UnboundedRequest()`

## Control Flow

`dml31_recalculate()` is the short runtime recomputation path. It calls generic VBA routines `ModeSupportAndSystemConfiguration()` and `PixelClockAdjustmentForProgressiveToInterlaceUnit()`, then invokes local `DisplayPipeConfiguration()` and `DISPCLKDPPCLKDCFCLKDeepSleepPrefetchParametersWatermarksAndPerformanceCalculation()`.

`DisplayPipeConfiguration()` is a compact setup wrapper. It derives bytes-per-pixel and 256-byte block sizes with `dml30_CalculateBytePerPixelAnd256BBlockSizes()`, then calls `CalculateSwathAndDETConfiguration()` to populate `SwathHeightY/C` and `DETBufferSizeY/C` for the selected runtime pipe layout.

`DISPCLKDPPCLKDCFCLKDeepSleepPrefetchParametersWatermarksAndPerformanceCalculation()` is the main selected-state calculation path. Its high-level flow is:

- Recompute `ReturnBW` from DCFCLK, fabric, DRAM speed, channel count, and host-VM policy.
- Compute writeback DISPCLK, scaler throughput, per-plane DPPCLK, DISPCLK, rounded DFS clocks, bytes-per-pixel/block sizes, swath widths, read bandwidth, and deep-sleep DCFCLK.
- Compute DSCCLK and DSC delays, then per-plane prefetch metadata/PTE bytes and source-line counts.
- Compute aggregate DPP counts, DCC-active DPPs, urgent extra latency, writeback delay, max vstartup lines, and urgent latency.
- Iterate `VStartupLines` from `__DML_VBA_MIN_VSTARTUP__` until prefetch and immediate flip constraints pass or maximum vstartup is exhausted.
- When a candidate vstartup is tested, build a `Pipe` scratch struct per plane, call `CalculatePrefetchSchedule()`, compute urgent burst factors, and test bandwidth, vratio, destination-lines, dynamic metadata, and immediate flip conditions.
- After a supported schedule is found, compute unbounded request/compressed-buffer state, watermarks/DRAM-clock-change support, pixel delivery timings, meta/PTE timings, VM request timings, minimum TTU in vblank, DCC programming parameters, vstartup adjustment, total data read bandwidth, and stutter efficiency.

`dml31_ModeSupportAndSystemConfigurationFull()` is the exhaustive validation path. It starts from input fields in `mode_lib->vba`, checks individual support gates, populates per-state/per-MPC matrices, and finally selects `VoltageLevel`, `ModeIsSupported`, `MPCCombineEnable[]`, `DPPPerPlane[]`, `DCFCLK`, `DRAMSpeed`, `FabricClock`, `SOCCLK`, `ReturnBW`, and `maxMpcComb`. Its major phases are:

- Determine min/max prefetch modes from `AllowDRAMSelfRefreshOrDRAMClockChangeInVblank`.
- Check scale ratios, taps, source format, scan direction, tiling, writeback bandwidth/latency/mode limits, writeback scaling, cursor support, pitch alignment, and viewport-vs-surface bounds.
- Compute minimum DPPCLK per surface, maximum swath widths, initial single-DPP viewport support, required DISPCLK/DPPCLK, ODM combine choices, MPC combine choices, total active DPP counts, and pipe availability.
- Evaluate display link and DSC/FEC support for HDMI, DP, eDP, and DP2.0, including output BPP selection through `TruncToValidBPP()`.
- Compute DSC delay per state, swath/DET/deep-sleep DCFCLK per state, row/meta/PTE bytes, urgent latency, urgent burst factors, and vactive/meta/DPTE bandwidth totals.
- Optionally call `UseMinimumDCFCLK()` to reduce `DCFCLKState`.
- Compute per-state return bandwidth, ROB support, prefetch schedules, immediate flip bandwidth, unbounded request/compressed-buffer state, and DRAM clock change support.
- Combine all support booleans into `ModeSupport[i][j]`, then walk states to pick the supported state and MPC-combine setting.

## State And Data Mutation

The dominant state object is `struct vba_vars_st *v = &mode_lib->vba`. Almost every helper reads and writes arrays in `v`, often across dimensions `[soc state][MPC combine][plane]`.

Key state written in this chunk includes:

- Clock outputs: `DISPCLK`, `DPPCLK[]`, `GlobalDPPCLK`, `DCFCLK`, `DCFCLKDeepSleep`, `ProjectedDCFCLKDeepSleep[][]`, `RequiredDISPCLK[][]`, `RequiredDPPCLK[][][]`, and rounded DFS intermediates.
- Pipe/resource layout: `ODMCombineEnablePerState[][]`, `MPCCombine[][][]`, `MPCCombineEnable[]`, `NoOfDPP[][][]`, `DPPPerPlane[]`, `TotalNumberOfActiveDPP[][]`, swath widths/heights, DET buffer sizes, and viewport support booleans.
- Memory request accounting: `PDEAndMetaPTEBytesFrame[]`, `MetaRowByte[]`, `PixelPTEBytesPerRow[]`, `PTEBufferSizeNotExceeded*`, `MacroTileWidth*`, `dpte_row_height*`, `meta_row_height*`, VM group sizes, and per-row bandwidths.
- Prefetch/flip timing: `VStartup*`, `MaxVStartupLines[]`, `DestinationLinesForPrefetch[]`, `DestinationLinesToRequestVMInVBlank[]`, `DestinationLinesToRequestRowInVBlank[]`, `VRatioPrefetchY/C[]`, `RequiredPrefetchPixDataBW*`, `LineTimesForPrefetch[]`, `LinesForMetaPTE[]`, `LinesForMetaAndDPTERow[]`, `ImmediateFlipSupported*`, and `final_flip_bw[]`.
- Support flags: `ScaleRatioAndTapsSupport`, `SourceFormatPixelAndScanSupport`, `LinkCapacitySupport[]`, `DISPCLK_DPPCLK_Support[][]`, `TotalAvailablePipesSupport[][]`, `PrefetchSupported[][]`, `DynamicMetadataSupported[][]`, `VRatioInPrefetchSupported[][]`, `ModeSupport[][]`, `ModeIsSupported`, and related failure booleans.
- Watermark/stutter outputs: urgent, DRAM-clock-change, writeback, stutter, and Z8 stutter watermarks; `DRAMClockChangeSupport[][]`; `MinTTUVBlank[]`; stutter efficiencies and burst counts.

`Pipe` is a stack-only per-plane snapshot used to pass pipe-local values into `CalculatePrefetchSchedule()` without exposing the whole `vba` structure to that helper.

## Dependencies

Direct include dependencies:

- `dc.h`
- `../display_mode_lib.h`
- `../dcn30/display_mode_vba_30.h`
- `display_mode_vba_31.h`
- `../dml_inline_defs.h`

Important external functions/macros used in this chunk:

- Generic VBA functions: `ModeSupportAndSystemConfiguration()`, `PixelClockAdjustmentForProgressiveToInterlaceUnit()`, and `CalculateMinAndMaxPrefetchMode()`.
- DCN30 helper: `dml30_CalculateBytePerPixelAnd256BBlockSizes()`.
- DML math/helpers/macros: `dml_min`, `dml_max`, `dml_max3`, `dml_max4`, `dml_max5`, `dml_floor`, `dml_ceil`, `dml_round`, `dml_log2`, `dml_print`, `ASSERT`, `DTRACE`, `noinline`, and `noinline_for_stack`.
- Enums and constants from the DML headers: output encoders/formats, source formats, swizzle modes, scan directions, ODM/MPC policies, clock-change support enums, `DC__NUM_DPP__MAX`, and `DC__NUM_CURSOR__MAX`.

The code is tightly coupled to `struct vba_vars_st` field names and array dimensions. It assumes arrays are preallocated for all active planes and SoC states and that `NumberOfActivePlanes`, `soc.num_states`, `MaxNumDPP`, and related hardware-limit fields are already initialized.

## Risks And Maintenance Notes

This file explicitly identifies itself as HW-provided "gcc-parsable HW gospel" and does not follow normal kernel style. Seemingly redundant constants, unusual dummy variables, unconditional `dml_print()` calls, and large formulas are likely inherited from the hardware model and should be changed only with strong validation.

The chunk contains many divisions by clock, bandwidth, line-time, byte-per-pixel, swath-width, and count values. Correctness depends on earlier validation and input initialization preventing zero or invalid values. Some guards exist, such as early failure in `CalculatePrefetchSchedule()` when DPPCLK or DISPCLK is zero, but many later formulas rely on invariants rather than local checks.

`dml31_ModeSupportAndSystemConfigurationFull()` uses deeply nested loops over SoC states, MPC choices, and planes. A change to one helper's output can affect multiple later support gates, and many fields are reused as scratch state between phases. This makes order of operations significant.

`TruncToValidBPP()` returns `BPP_INVALID` for unsupported link/BPP combinations and has special ODM clamp behavior. Wrong BPP handling can cascade into link capacity, DSC delay, and mode support decisions.

The per-state selection loop near the end walks from `v->soc.num_states - 1` down to `0`, then later has a loop initialized at `v->soc.num_states`; merged reporting should verify intended indexing semantics against surrounding DML conventions and array bounds.

Several support-failure debug messages appear copy/pasted or mislabeled, for example some unrelated failures print `DSC422NativeNotSupported`. This is diagnostic risk rather than core algorithm behavior.

`CalculateStutterEfficiency()` computes averages from total read bandwidth and compressed read bandwidth; if callers allow zero total bandwidth, divide-by-zero behavior is possible. Normal active-plane inputs likely avoid that.

The chunk boundary at line 6775 is in the middle of `CalculateSwathAndDETConfiguration()`. Any parser or researcher treating this chunk alone as complete C will see an incomplete function and incomplete DET/swath output behavior.

## Unresolved Cross-Chunk References

The definition of `CalculateSwathAndDETConfiguration()` continues after line 6775. The missing continuation resolves the rest of the swath-height choice branches, DET luma/chroma allocation, viewport size support output, and function close.

`CalculateSwathWidth()` is only declared and called in this chunk. Its definition starts after this chunk and is required to explain how `SwathWidth*`, `MaximumSwathHeight*`, and `swath_width_*_ub` are derived before DET allocation.

`CalculateExtraLatency()` and `CalculateExtraLatencyBytes()` are declared here but defined later. `CalculateExtraLatency()` is called in both selected-state performance calculation and full validation, and its result feeds urgent/prefetch/watermark timing.

`CalculateUrgentLatency()` is declared here and defined later. It controls urgent latency values used by prefetch, urgent burst factors, and watermarks.

`UseMinimumDCFCLK()` is declared here and called from full validation when `UseMinimumRequiredDCFCLK` is true. Its later definition determines how `DCFCLKState[][]` may be reduced before return-bandwidth and prefetch support are evaluated.

`CalculateUnboundedRequestAndCompressedBufferSize()` and `UnboundedRequest()` are declared/called here but defined after the chunk. They affect unbounded request enablement, compressed buffer sizing, MPC splitting policy, watermarks, and stutter calculations.

External generic VBA routines from `display_mode_vba.c` remain relevant for the merged per-file report because `dml31_recalculate()` and `dml31_ModeSupportAndSystemConfigurationFull()` rely on their initialization and policy outputs before running the DCN31-specific calculations.


### chunk_652d99fb4170_0002 lines 6776-7252

# Chunk Research: chunk_652d99fb4170_0002

Source path: `sources/linux/drivers/gpu/drm/amd/display/dc/dml/dcn31/display_mode_vba_31.c`
Line range: 6776-7252

## Scope

This chunk covers the end of `CalculateSwathAndDETConfiguration()` and complete definitions for several static Display Mode Library helpers:

- `CalculateSwathWidth()`
- `CalculateExtraLatency()`
- `CalculateExtraLatencyBytes()`
- `CalculateUrgentLatency()`
- `UseMinimumDCFCLK()`
- `CalculateUnboundedRequestAndCompressedBufferSize()`
- `UnboundedRequest()`

The requested range starts inside `CalculateSwathAndDETConfiguration()`, after earlier code has already derived maximum/minimum swath sizes and selected swath candidates for each active plane. The range ends immediately after `UnboundedRequest()`.

## APIs And Outputs

`CalculateSwathAndDETConfiguration()` tail, visible at lines 6776-6816, finalizes per-plane swath and DET allocation:

- Chooses luma/chroma swath heights from maximum or minimum values based on whether the max luma and chroma swaths fit within half of the plane DET budget.
- Splits the rounded DET buffer between luma and chroma. No chroma gives the full buffer to luma; roughly balanced swath byte demand gives a 50/50 split; luma-heavy demand gives luma two thirds rounded down to a KiB boundary.
- Sets `ViewportSizeSupportPerPlane[k]` and may clear the aggregate `*ViewportSizeSupport` if minimum swath storage does not fit or if luma/chroma swath width exceeds the maximum supported viewport width.

`CalculateSwathWidth()` computes per-plane swath widths and upper-bound request widths:

- Inputs are active plane count, source format/scan, viewport and surface dimensions, ODM combine state, DPP count, block dimensions, blend/timing links, and horizontal scaling ratio.
- Outputs include single-DPP swath widths, active swath widths, maximum swath heights, and luma/chroma upper-bound swath widths aligned to 256-byte block dimensions.
- Chroma width is halved for 4:2:0 formats (`dm_420_8`, `dm_420_10`, `dm_420_12`) and equal to luma otherwise.
- `ForceSingleDPP` overwrites the DPP/ODM-selected widths with single-DPP widths.

`CalculateExtraLatency()` returns urgent extra latency in time units:

- It calls `CalculateExtraLatencyBytes()` and adds fixed round-trip/ARB delay converted by `DCFCLK`.
- The byte component is divided by `ReturnBW`.

`CalculateExtraLatencyBytes()` returns the bytes that must be covered by extra latency:

- It always includes `ReorderingBytes` plus pixel and metadata chunk bytes for active DPPs.
- If GPUVM is enabled, it adds per-plane DPTE group bytes scaled by number of DPPs, host-VM dynamic level expansion, and host VM inefficiency.
- Host VM dynamic levels are derived from `HostVMMinPageSize`: full max levels below 2 KiB, one fewer below 1 MiB, and two fewer otherwise.

`CalculateUrgentLatency()` returns the maximum of three urgent latency classes, optionally adjusted by a fabric-clock component.

`UseMinimumDCFCLK()` mutates `mode_lib->vba.DCFCLKState[i][j]` for every voltage state and two DPP-combine modes:

- Uses `v->PercentOfIdealFabricAndSDPPortBWReceivedAfterUrgLatency` as `NormalEfficiency`.
- Computes average-bandwidth and peak-prefetch DCFCLK requirements from existing `vba_vars_st` fields.
- Accounts for VM, host VM, immediate flip, metadata rows, prefetch lines, dynamic metadata timing, wait time, urgent latency, return bus width, and per-plane DPP counts.
- Stores `min(v->DCFCLKPerState[i], 1.05 * max(average_required, peak_required))`.

`CalculateUnboundedRequestAndCompressedBufferSize()` derives:

- `*UnboundedRequestEnabled`, using `UnboundedRequest()`.
- `*CompressedBufferSizeInkByte`, using either actual active DPP DET allocation when unbounded requests are enabled or max-DPP allocation otherwise, then scaling by `CompressedBufferSegmentSizeInkByteFinal / 64`.

`UnboundedRequest()` is a policy predicate:

- Enabled only when unbounded requesting is not disabled, total active DPP count is exactly one, and there are no chroma planes.
- For `dm_unbounded_requesting_edp_only`, output must be `dm_edp`.

## Control Flow

The visible `CalculateSwathAndDETConfiguration()` tail is a per-plane loop. It compares rounded maximum/minimum luma and chroma swath byte sizes against half of the local DET allocation. The branch preference is max/max if it fits, then min-luma/max-chroma for luma-heavy demand, then max-luma/min-chroma for chroma-heavy demand, and finally min/min. After the swath height decision, a scoped block rounds DET size up to a 64 KiB boundary and assigns luma/chroma DET buffers before validating viewport support.

`CalculateSwathWidth()` is also per-plane. It first chooses single-DPP width from viewport width for normal scan or viewport height for vertical scan. It then resolves the main plane's ODM mode through `BlendingAndTiming[]`, applies ODM 4:1 or 2:1 clipping, otherwise halves width for two DPPs, then optionally restores single-DPP mode. The second half switches on scan direction to use block height as maximum swath height for normal scan or block width for vertical scan, and aligns upper-bound luma/chroma swath width against surface dimensions.

`CalculateExtraLatency()` is a thin wrapper around `CalculateExtraLatencyBytes()`. `CalculateExtraLatencyBytes()` has a host-VM-level selection branch, a base byte calculation, and a GPUVM-only plane loop.

`UseMinimumDCFCLK()` has nested loops over SoC voltage states `i`, DPP-combine index `j`, and active planes `k`. For each state/mode pair it computes total prefetch flip DPTE row bandwidth, copies per-plane DPP counts, computes average bandwidth, estimates extra latency cycles, then evaluates per-plane peak prefetch needs. Dynamic metadata planes invoke `CalculateVupdateAndDynamicMetadataParameters()` and may raise the per-plane peak requirement or force it to the state limit. A second per-plane pass checks whether VM/page-table/startup timing leaves enough room; if not, peak DCFCLK is forced to the state limit.

`CalculateUnboundedRequestAndCompressedBufferSize()` is straight-line except for the ternary choosing active-DPP versus max-DPP DET subtraction. `UnboundedRequest()` is a two-step predicate with an additional eDP-only policy gate.

## State And Data Effects

- Most helpers are `static` and side-effect free except through output pointer/array parameters.
- `CalculateSwathAndDETConfiguration()` writes swath heights, DET buffer sizes, and viewport-support flags supplied by callers.
- `CalculateSwathWidth()` writes swath width arrays, maximum swath height arrays, and luma/chroma upper-bound arrays. It treats `BytePerPixY` as unused in this implementation.
- `CalculateExtraLatency()`, `CalculateExtraLatencyBytes()`, and `CalculateUrgentLatency()` return calculated scalar values and do not mutate global state.
- `UseMinimumDCFCLK()` directly reads and writes the large `mode_lib->vba` state object. Its primary visible mutation is `v->DCFCLKState[i][j]`; all other local arrays are temporary stack state.
- `CalculateUnboundedRequestAndCompressedBufferSize()` writes two caller-provided output pointers.
- Debug-only `dml_print()` calls expose intermediate values when `__DML_VBA_DEBUG__` is defined.

## Dependencies

The chunk depends on DML enums, constants, and math helpers declared earlier or in included headers:

- Enums/classes: `source_format_class`, `scan_direction_class`, `odm_combine_mode`, `dm_swizzle_mode`, `unbounded_requesting_policy`, `output_encoder_class`.
- Format and policy values such as `dm_vert`, `dm_420_8`, `dm_420_10`, `dm_420_12`, `dm_odm_combine_mode_4to1`, `dm_odm_combine_mode_2to1`, `dm_unbounded_requesting_disable`, `dm_unbounded_requesting_edp_only`, and `dm_edp`.
- DML math helpers/macros: `dml_min`, `dml_max`, `dml_max3`, `dml_ceil`, `dml_floor`, `dml_round`.
- Array bounds constants: `DC__NUM_DPP__MAX` and `DC__VOLTAGE_STATES`.
- Latency constant `__DML_ARB_TO_RET_DELAY__`.
- `UseMinimumDCFCLK()` additionally depends on `struct display_mode_lib`, `struct vba_vars_st`, `CalculateTWait()`, and `CalculateVupdateAndDynamicMetadataParameters()`.

Visible call sites elsewhere in this file show these helpers are used in both main calculation paths and state-support loops. For example, `CalculateSwathWidth()` is called directly earlier and through `CalculateSwathAndDETConfiguration()`; latency helpers feed urgent latency and DCFCLK calculations; unbounded request sizing feeds compressed buffer and stutter-efficiency logic.

## Risks And Invariants

- The requested chunk starts mid-function. Correct interpretation of lines 6776-6816 requires earlier values for `MaximumSwathHeightY/C`, `MinimumSwathHeightY/C`, rounded swath byte sizes, `DETBufferSizeInKByte`, and prior `CalculateSwathWidth()` outputs.
- Many loops index arrays by `NumberOfActivePlanes`; callers must guarantee all per-plane arrays are at least that long and bounded by `DC__NUM_DPP__MAX` where local temporary arrays are used.
- `UseMinimumDCFCLK()` divides by values such as `NormalEfficiency`, `ReturnBusWidth`, `NoOfDPPState[k]`, `PixelClock[k]`, `ReadBandwidthLuma[k] + ReadBandwidthChroma[k]`, and `PrefetchPixelLinesTime[k]`. The function assumes upstream validation prevents zero or nonsensical values.
- DET size arithmetic mixes integer, unsigned integer, and double values. Rounding to 64 KiB and 1 KiB boundaries is part of the hardware model; changing types or rounding helpers could alter support decisions.
- The `CalculateSwathWidth()` ODM resolution uses `BlendingAndTiming[k]` to inherit another plane's ODM mode. Incorrect blend/timing mappings can affect swath width for dependent planes.
- In `UseMinimumDCFCLK()`, `v->ImmediateFlipRequirement[0]` is used as a global branch condition rather than checking every plane. That may be intentional model behavior, but it is a cross-chunk invariant to verify against surrounding setup code.
- `CalculateUnboundedRequestAndCompressedBufferSize()` can compute a negative compressed buffer size if return buffer budget is smaller than reserved DET allocation; visible code does not clamp it here.

## Unresolved Cross-Chunk References

- The beginning of `CalculateSwathAndDETConfiguration()` is outside the requested range and defines the minimum swath-height rules and rounded swath-size inputs consumed by this chunk.
- Function prototypes, enum definitions, constants, and helper math implementations are outside this chunk.
- Main callers that populate `vba_vars_st` fields and consume `DCFCLKState`, swath dimensions, DET sizes, urgent latency, and compressed-buffer outputs are outside this range.
- The full validation path for active plane count, nonzero bandwidth/clock inputs, DPP counts, and return buffer sizing is not visible here.
- Test coverage or golden model comparisons for DML 3.1 calculations are outside this source range.

