# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/display_mode_core.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_62d4bc254faf_0001: lines 1-5639
- chunk_bade00e3765f_0002: lines 5640-9979
- chunk_05156f524e7f_0003: lines 9980-10362

## Synthesized Findings

### chunk_62d4bc254faf_0001 lines 1-5639

# Chunk Research: chunk_62d4bc254faf_0001

Source path: `sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/display_mode_core.c`
Line range: 1-5639

## Scope

This chunk covers the opening half of AMD DC DML 2.0 display mode core. It includes file headers, local constants, a large block of static helper declarations, and helper implementations through `CalculateRequiredDispclk`. The public file-level entry points (`dml_core_mode_support`, `dml_core_mode_programming`, getters, and wrapper APIs) are outside this chunk, so this report describes the calculation primitives visible here and their likely role in later mode validation/programming.

## APIs and Helper Groups

- File setup: includes `display_mode_core.h`, `display_mode_util.h`, `display_mode_lib_defines.h`, and `dml_assert.h`; defines local constants `DML2_MAX_FMT_420_BUFFER_WIDTH`, `TB_BORROWED_MAX`, and `DML_MAX_VSTARTUP_START`.
- Declarations at lines 40-838 expose this chunk's internal calculation surface. Most functions are `static`, use DML scalar aliases (`dml_uint_t`, `dml_float_t`, `dml_bool_t`), and return results via output pointers or arrays.
- DSC/output helpers:
  - `dscceComputeDelay` calculates DSC compression engine pixel delay from bpc, bpp, slice width/count, output format, and encoder class.
  - `dscComputeDelay` adds fixed DSCC pipeline delay by output pixel format.
  - `TruncToValidBPP` clamps or rejects requested link bpp against HDMI/DP/DP2 bandwidth, DSC limits, ODM mode effects, audio slots, and link lane/rate capacity.
  - `CalculateOutputLink` selects HDMI, DP/eDP HBR/HBR2/HBR3, or DP2 UHBR10/UHBR13.5/UHBR20 behavior, toggles DSC/FEC when required or "if necessary", and emits `OutBpp`, type/rate enums, and required DP slots.
  - `RequiredDTBCLK` estimates DTBCLK for compressed or uncompressed output, including audio tributary blanking overhead in DSC mode.
- Prefetch and scheduling helpers:
  - `CalculateTWait` maps prefetch mode, MALL p-state policy, DRR synchronization, DRAM/FCLK latency, urgent latency, and self-refresh latency to the wait time used before prefetch.
  - `CalculatePrefetchMode` turns the user policy enum into a min/max prefetch mode search range.
  - `CalculateVUpdateAndDynamicMetadataParameters` calculates vupdate/vready pixel offsets plus dynamic metadata timing (`TSetup`, `Tdmbf`, `Tdmec`, `Tdmsks`).
  - `CalculatePrefetchSchedule` is the largest helper in this chunk. It computes scaler/output delay, dynamic metadata feasibility, VM/PTE and row request timing, destination prefetch lines, prefetch pixel bandwidth, luma/chroma prefetch ratios, and prefetch VM/row bandwidth. It returns a boolean error flag and zeroes many outputs when the schedule is invalid.
  - `CalculatePrefetchSourceLines` derives prefetch source line count, `VInitPreFill`, and max swaths from scaling ratio, taps, interlace mode, rotation, viewport motion, and swath geometry.
  - `CalculateFlipSchedule` estimates immediate flip VM/row request timing and bandwidth, then marks per-pipe immediate flip support based on destination-line register limits and minimum row time.
- Surface layout and request helpers:
  - `CalculateBytePerPixelAndBlockSizes` maps source format and swizzle/tiling to luma/chroma bytes-per-pixel, DET bytes-per-pixel, 256-byte block dimensions, and macro-tile dimensions.
  - `CalculateDCCConfiguration` derives DCC max uncompressed/compressed/independent block sizes by luma/chroma, accounting for DET capacity, 420/RGBE-alpha behavior, request direction, scan direction assumptions, and whether DCC is enabled.
  - `CalculateVMAndRowBytes` computes metadata row bytes, meta PTE bytes, DPDE bytes, PTE request dimensions/sizes, dpte row heights/widths, one-row-per-frame alternatives, and returns total PDE/meta PTE bytes for a plane component.
  - `CalculateRowBandwidth` converts metadata/PTE row byte counts and row heights into row bandwidth for luma/chroma.
  - `CalculateVMGroupAndRequestTimes` turns VM group sizes and DPDE/meta-PTE frame bytes into per-group and per-request timings for vblank and immediate flip.
  - `CalculateMetaAndPTETimes` computes nominal/vblank/flip chunk times for DCC metadata and GPUVM PTE groups, including separate luma/chroma handling and one-row-per-frame behavior.
  - `CalculateVMRowAndSwath` orchestrates VM group byte selection, luma/chroma `CalculateVMAndRowBytes` calls, MALL static-screen decisions, PTE buffer mode, one-row-per-frame fallback, DCC meta buffer checks, host-VM scaling of row bytes, and row bandwidth outputs.
- Bandwidth, latency, and watermark helpers:
  - `CalculateWatermarksMALLUseAndDRAMSpeedChangeSupport` computes urgent, USR, DRAM/FCLK, writeback, stutter, and Z8 watermarks, evaluates active latency hiding per surface, determines USR/FCLK/DRAM clock-change support, and estimates subviewport MALL lines.
  - `CalculateDCFCLKDeepSleep` estimates deep-sleep DCFCLK from delivery times, bandwidth, return bus width, DPP allocation, and scaler throughput.
  - `CalculateUrgentBurstFactor` and `CalculatePixelDeliveryTimes` calculate per-surface burst factors and line/request delivery times for luma, chroma, cursor, nominal, and prefetch paths.
  - `CalculateExtraLatency`, `CalculateHostVMDynamicLevels`, `CalculateExtraLatencyBytes`, and `CalculateUrgentLatency` model additional latency from return path, chunking, DCC metadata, GPUVM/HostVM dynamic levels, and optional fabric-clock adjustment.
  - `UseMinimumDCFCLK` evaluates two DPP states and computes minimum DCFCLK state values for average and peak prefetch bandwidth, including VM, DPTE, metadata, dynamic metadata, and urgent latency constraints.
- Swath, DET, MALL, and stutter helpers:
  - `CalculateSwathWidth` derives single-DPP and per-pipe swath widths, upper-bound swath widths, and maximum swath heights from viewport, rotation, DPP count, ODM mode, block sizes, and surface bounds.
  - `CalculateSwathAndDETConfiguration` chooses swath heights and DET split/allocation behavior from source format, tiling, swath widths, DET size, DCC, and plane geometry.
  - `CalculateSurfaceSizeInMall` estimates static-screen MALL footprint including pixel and DCC metadata regions and reports whether enabled static surfaces exceed allocated MALL.
  - `CalculateDETBufferSize` allocates DET buffer per surface from total return-buffer resources, supporting unbounded-request special handling, explicit overrides, per-surface minimums, DPP scaling, and bandwidth-proportional remainder assignment.
  - `CalculateMaxDETAndMinCompressedBufferSize` derives max total DET, nominal per-DPP DET, and minimum compressed buffer size from return-buffer configuration, with optional nominal DET override.
  - `CalculateMALLUseForStaticScreen` is declared in this chunk but its implementation begins after the requested range.
  - `CalculateStutterEfficiency` estimates compressed-buffer effectiveness, critical-surface stutter period, burst time, stutter/Z8 efficiencies, burst counts, and best-case variants while excluding phantom pipes and writeback-limited cases.
- Clock and pipe helpers:
  - `RoundToDFSGranularity` rounds clocks up/down to DFS granularity based on VCO speed.
  - `CalculateWriteBackDISPCLK` and `CalculateWriteBackDelay` compute writeback clock and delay constraints.
  - `PixelClockAdjustmentForProgressiveToInterlaceUnit` doubles front-end pixel clock for interlaced timings when the progressive-to-interlace OPP unit is supported, preserving backend pixel clock.
  - `CalculateODMMode` chooses bypass/combine/split/MSO ODM mode and DPP count from output format/encoder, DSC, available pipes, current state DISPCLK, max DISPCLK, slice constraints, and ODM policy.
  - `CalculateRequiredDispclk` starts at the end of this chunk and computes required DISPCLK from ODM-adjusted pixel clock, downspread, ramping margin, DFS rounding, and max DISPCLK. Its final return logic continues beyond line 5639.

## Control Flow

The chunk is organized as declarations first, then static helper implementations. There is no top-level mode-support loop in this range, but the visible helpers form a pipeline used by later entry points:

1. Format/tiling setup calculates bytes-per-pixel, block sizes, macro-tile dimensions, DCC request sizes, swath widths/heights, and DET/MALL footprints.
2. VM and row calculations derive metadata/PTE bytes, row heights, request widths, PTE grouping, row bandwidth, one-row-per-frame alternatives, and buffer feasibility.
3. Clock and output calculations choose ODM mode, required DISPCLK/writeback clocks, link bpp/rate/DSC/FEC, and DTBCLK requirements.
4. Timing calculations produce vupdate/dynamic metadata timing, prefetch schedules, immediate flip schedules, delivery times, meta/PTE times, and VM group/request times.
5. Bandwidth/latency calculations feed watermarks, DRAM/FCLK/USR support, DCFCLK deep sleep, urgent burst factors, extra latency, and stutter efficiency.

Most helpers are deterministic calculators with local temporaries and output-pointer side effects. Several orchestrators (`CalculatePrefetchSchedule`, `CalculateWatermarksMALLUseAndDRAMSpeedChangeSupport`, `CalculateVMRowAndSwath`, `CalculateDETBufferSize`, `UseMinimumDCFCLK`) combine per-plane loops with shared aggregate totals, so their results depend on both individual surface parameters and global active-surface state.

## State and Data Mutation

- The file does not define persistent global mutable state in this chunk. Constants and debug prints are the only file-scope items visible.
- Many helpers use `struct display_mode_lib_scratch_st` to avoid large stack frames. Visible scratch substructures include `CalculatePrefetchSchedule_locals`, `CalculateWatermarksMALLUseAndDRAMSpeedChangeSupport_locals`, `CalculateVMRowAndSwath_locals`, and `UseMinimumDCFCLK_locals`.
- Parameter structs such as `CalculatePrefetchSchedule_params_st`, `CalculateWatermarksMALLUseAndDRAMSpeedChangeSupport_params_st`, `CalculateVMRowAndSwath_params_st`, and `UseMinimumDCFCLK_params_st` carry large arrays and output pointers. These are defined in headers outside this chunk.
- Per-surface arrays are mutated heavily: row sizes, swath widths, DET sizes, PTE buffer modes, MALL use flags, bandwidths, delivery times, clock-change support, and link properties are all written by helper calls.
- Error signaling is mixed. Some helpers return invalid sentinel values such as `__DML_DPP_INVALID__`; some return `dml_bool_t`; many set `*Support` or `*NotExceeded` flags; several also zero related outputs after detecting invalid schedules.
- Debug and diagnostic output uses `dml_print`, sometimes outside `#ifdef __DML_VBA_DEBUG__`, so these helpers can have logging side effects depending on how `dml_print` is configured.

## Dependencies

- Header-defined types, enums, constants, and structs are central dependencies: source/output formats, swizzle modes, ODM policies/modes, MALL policies, DML plane count constants, display configuration structs, parameter structs, and scratch structs.
- Math utilities from `display_mode_util.h` are used throughout: `dml_min`, `dml_max`, `dml_max3`, `dml_max4`, `dml_floor`, `dml_ceil`, `dml_round`, `dml_log2`, and rotation helper `dml_is_vertical_rotation`.
- Assertions and diagnostics depend on `ASSERT` and `dml_print`.
- `dml_get_num_active_planes` is called by `PixelClockAdjustmentForProgressiveToInterlaceUnit` and is defined outside this chunk.
- Later chunks are expected to call these helpers from whole-mode support/programming logic and to provide implementations for declared helpers whose bodies are outside or partly outside this line range.

## Risks and Edge Cases

- Division-by-zero risk is visible in many formulas if caller-provided clocks, line totals, byte-per-pixel values, swath sizes, bandwidths, row heights, or group counts are zero. A few checks exist (`Dppclk == 0 || Dispclk == 0`, `ASSERT(*PixelPTEReqWidth)`, bandwidth greater-than-zero cases), but most helpers assume validated inputs.
- Several calculations cast floating-point results to unsigned integers after floor/ceil/round. Boundary behavior can materially change support decisions, DET allocation, PTE row heights, DP slots, and prefetch timing.
- Some formulas subtract unsigned-like values before division or rounding. Underflow or negative intermediate behavior is possible when surfaces are very small, compressed-buffer reservations exceed available space, or page/table byte estimates are below fixed offsets.
- `CalculatePrefetchSchedule` has dense interdependent timing equations and resets outputs to zero on `MyError`. Callers must treat the returned boolean and zeroed outputs consistently or later bandwidth checks can be misleading.
- `CalculateDETBufferSize` allocates shared DET resources through a multi-pass heuristic. Explicit overrides and phantom-pipe handling can consume or skip pool space in ways that later buffer checks must validate.
- `CalculateWatermarksMALLUseAndDRAMSpeedChangeSupport` uses synchronized-surface inference from blending/timing, DRR, and synchronized timings. Incorrect `BlendingAndTiming` or timing arrays can change whether DRAM/FCLK changes are considered vactive, vblank, DRR-vblank, or unsupported.
- Link selection in `CalculateOutputLink` mutates `RequiresDSC` after failed uncompressed attempts when DSC is optional. Consumers must not assume DSC state is fixed solely by the input `DSCEnable`.
- The chunk contains comments marking `VBA_DELTA` and `VBA_ERROR`, indicating intentional divergence from or known issues in the VBA model. These are compatibility-risk hotspots for future changes.
- Some diagnostic `dml_print` calls are unconditional in performance-sensitive helpers. If enabled in production-like paths, they may add noise or overhead.

## Unresolved Cross-Chunk References

- `CalculateRequiredDispclk` is cut off by this chunk boundary; its final max/ramping selection and return behavior must be read in the next chunk.
- Declarations for `CalculateSinglePipeDPPCLKAndSCLThroughput`, `CalculateDPPCLK`, `CalculateMALLUseForStaticScreen`, `DSCDelayRequirement`, `CalculateVActiveBandwithSupport`, `CalculatePrefetchBandwithSupport`, `CalculateBandwidthAvailableForImmediateFlip`, and `CalculateImmediateFlipBandwithSupport` appear before line 839, but their bodies are outside or mostly outside this chunk.
- The main mode-support and programming entry points that orchestrate these helpers are later in the file, so call order, retry loops over states/prefetch modes, and final acceptance criteria are unresolved here.
- Parameter struct definitions, scratch struct layouts, enum values, and constants such as `__DML_MAX_VRATIO_PRE_OTO__`, `__DML_NUM_PLANES__`, `__DML_ARB_TO_RET_DELAY__`, and `__DML_DPP_INVALID__` are defined in headers outside the chunk.
- The behavior of `dml_print`, `ASSERT`, and math helpers is external. Their exact rounding/assert/logging semantics matter for numerical parity and error handling.


### chunk_bade00e3765f_0002 lines 5640-9979

# Chunk Research: chunk_bade00e3765f_0002

Source path: `sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/display_mode_core.c`
Line range: 5640-9979

## Scope and Role

This chunk covers the central mode-support and mode-programming phase of AMD Display Mode Library 2.0. It starts at the end of `CalculateRequiredDispclk`, defines helper routines for DPPCLK/scaler throughput, MALL/static-screen selection, return bandwidth, DSC delay, bandwidth support, VStartup limits, prefetch parameter marshalling, and VM row/swath parameter marshalling, then implements the full `dml_core_mode_support` and most of `dml_core_mode_programming`.

The visible code is stateful and table-driven: almost every routine reads or writes `struct display_mode_lib_st`, especially `mode_lib->ms` for mode-support state, `mode_lib->mp` for mode-programming/getter-facing state, and `mode_lib->scratch` for large local structs kept off the stack.

The chunk is not a full file view. `dml_core_get_row_heights` begins at line 9941 but continues past line 9979, so only its signature, local declarations, and start of byte/block-size calculation are visible.

## Visible APIs and Entry Points

- `dml_get_return_bw_mbps_vm_only` computes VM-only return bandwidth from SOC bus width, DCFCLK, fabric clock, DRAM speed, VM/HostVM flags, and ideal bandwidth percentages.
- `dml_get_return_bw_mbps` computes general pixel return bandwidth, choosing pixel-only or pixel-and-VM DRAM efficiency depending on `HostVMEnable`.
- `dml_core_mode_support` is the main exported support checker. It populates `mode_lib->ms.support`, chooses MPC combine usage, calculates required clocks, link/DSC constraints, swath/DET/VM row parameters, urgent/prefetch/flip support, watermark-related support, and returns `ModeIsSupported`.
- `dml_core_mode_support_partial` calculates max DET/compressed buffer sizing, applies progressive-to-interlace pixel-clock adjustment, and refreshes `mode_lib->ms.ReturnBW`.
- `dml_core_mode_programming` calculates actual programmed clocks, swath/DET/VM row state, prefetch and immediate-flip schedules, watermarks, DLG/TTU-related timing, DCC configuration, bandwidth summaries, and stutter efficiency for a supported configuration.
- `dml_core_get_row_heights` starts in this chunk as a minimal-input helper for DPTE/META row heights, but its implementation is not visible in full.
- Static helpers visible here include `CalculateSinglePipeDPPCLKAndSCLThroughput`, `CalculateDPPCLK`, `CalculateMALLUseForStaticScreen`, `dml_get_return_dram_bw_mbps`, `DSCDelayRequirement`, `CalculateVActiveBandwithSupport`, `CalculatePrefetchBandwithSupport`, `CalculateBandwidthAvailableForImmediateFlip`, `CalculateImmediateFlipBandwithSupport`, `MicroSecToVertLines`, `CalculateMaxVStartup`, `set_calculate_prefetch_schedule_params`, `dml_prefetch_check`, and `set_vm_row_and_swath_parameters`.

## Core State and Data

- `mode_lib->ms.cache_display_cfg` is the primary input: plane, surface, timing, output, writeback, and hardware configuration arrays are repeatedly indexed by active plane.
- `mode_lib->ms.ip`, `mode_lib->ms.soc`, `mode_lib->ms.state`, `mode_lib->ms.max_state`, and `mode_lib->ms.policy` provide fixed IP limits, bandwidth/latency constants, current power-state clocks, max-state clocks, and policy knobs.
- Support results accumulate in `mode_lib->ms.support`, including scale/taps, source format, viewport size, link capacity, DSC, DPP/pipe availability, clock support, MALL combinations, PTE/DCC metadata buffer limits, prefetch, dynamic metadata, immediate flip, bandwidth, pitch, cursor, writeback, DRAM/FCLK change, USR retraining, and final `ModeSupport[2]`/`ModeIsSupported`.
- The two support-state index `j` represents no-MPC-combine vs MPC-combine-oriented alternatives. Arrays such as `NoOfDPP[j][k]`, `RequiredDPPCLKPerSurface[j][k]`, `SwathWidthYAllStates[j][k]`, `ReturnBWPerState[j]`, and support booleans are calculated for both.
- `mode_lib->mp` stores programming outputs consumed by getter functions: programmed clocks, swath/DET state, VM/PTE/meta row details, prefetch schedule timing, immediate flip data, watermarks, stutter efficiency, DCC block settings, and bandwidth totals.
- `mode_lib->scratch.dml_core_mode_support_locals` and `mode_lib->scratch.dml_core_mode_programming_locals` hold large temporary arrays, dummy outputs, parameter structs, and per-call working values such as `DmlPipe`, SOC parameter copies, VStartup search state, and HostVM inefficiency factors.

## Control Flow

- `dml_core_mode_support` begins by counting active planes, computing max DET/min compressed buffer size, and applying progressive-to-interlace pixel clock adjustment.
- It validates scale ratios/taps, source format and scan restrictions, byte-per-pixel/block sizes, read/write bandwidth, writeback latency, writeback unit count, writeback scale/taps, single-DPP DPPCLK/scaler throughput, line-buffer swath-width limits, and DSC slice defaults.
- It calls `CalculateSwathAndDETConfiguration` once with `ForceSingleDPP = 1` to test single-DPP viewport feasibility, then evaluates MPC combine policy incompatibility.
- For each `j` state, it calculates ODM mode with and without DSC, chooses output link and DSC/FEC requirements, assigns DPP counts, optionally adds MPC combine for bandwidth/unbounded-request policy, calculates DISPCLK/DPPCLK, and checks clock and pipe availability.
- It checks global output constraints: OTG/HDMI-FRL/DP2.0 counts, DSC input BPC, multistream slots, link capacity, P2I with 4:2:0, DSC policy conflicts, link-rate version mismatch, MSO/ODM restrictions, DTBCLK, ODM combine legality, DSCCLK, DSC unit count, and DSC slice count.
- It calculates DSC delays, then recalculates swath/DET for each `j` with actual DPP/ODM decisions, stores per-state swath/DET results, computes surface size in MALL, and calls `CalculateVMRowAndSwath` per state through `set_vm_row_and_swath_parameters`.
- It calculates PTE and DCC meta buffer support, urgent latency/burst factors, projected DCFCLK deep sleep, writeback delays, max VStartup lines, MALL/immediate-flip policy conflicts, optional minimum required DCFCLK, return BW/DRAM BW, ROB support, vertical-active bandwidth support, prefetch support, cursor support, pitch support, and viewport bounds.
- `dml_prefetch_check` is the core support-time prefetch search. For each `j`, it restores per-state swath/DET/DPP state, computes vactive bandwidth support, VM-only BW and HostVM inefficiency, extra latency, then searches prefetch modes and VStartup limits until prefetch, dynamic metadata, VRatio, and immediate flip requirements are satisfied or all options are exhausted.
- Final mode support is the conjunction of dozens of support flags plus policy allowances for max power state assumptions, DRAM/FCLK change support, HostVM/immediate flip constraints, and USR retraining. If either `ModeSupport[0]` or `ModeSupport[1]` is true, it selects `MaximumMPCCombine` based on necessity, policy, and DRAM/FCLK benefit.
- `dml_core_mode_programming` assumes the mode is supported. It resolves DCFCLK/DISPCLK/DPPCLK from required, override, or state frequencies; recomputes byte/block sizes, swath widths, read bandwidth, swath/DET, DCFCLK deep sleep, DSCCLK, DSC delay, MALL sizes, VM row/swath details, HostVM inefficiency, urgent/extra latency, writeback delay, urgent burst factors, and max VStartup limits.
- Programming then performs its own prefetch/VStartup search, incrementing `VStartupLines` through each prefetch mode until prefetch and immediate flip are both acceptable or all modes are tested. A hard assertion triggers after 2500 iterations.
- Once a programming solution is found or exhausted, it computes watermarks and clock-change support, copies watermarks through `memmove`, calculates writeback clock-change end positions, pixel delivery times, meta/PTE times, VM group/request times, MinTTUVBlank, DCC configuration, VStartup adjustment, maximum bandwidth used, and stutter efficiency.

## Dependencies

- This chunk depends on many DML helper routines defined earlier or later in this file or nearby DML code: `RoundToDFSGranularity`, `CalculateMaxDETAndMinCompressedBufferSize`, `PixelClockAdjustmentForProgressiveToInterlaceUnit`, `CalculateBytePerPixelAndBlockSizes`, `CalculateWriteBackDISPCLK`, `CalculateWriteBackDelay`, `CalculateODMMode`, `CalculateOutputLink`, `CalculateSwathAndDETConfiguration`, `CalculateSurfaceSizeInMall`, `CalculateVMRowAndSwath`, `CalculateUrgentLatency`, `CalculateUrgentBurstFactor`, `CalculateDCFCLKDeepSleep`, `UseMinimumDCFCLK`, `CalculatePrefetchMode`, `CalculateTWait`, `CalculatePrefetchSchedule`, `CalculateFlipSchedule`, `CalculateExtraLatency`, `CalculateWatermarksMALLUseAndDRAMSpeedChangeSupport`, `CalculatePixelDeliveryTimes`, `CalculateMetaAndPTETimes`, `CalculateVMGroupAndRequestTimes`, `CalculateDCCConfiguration`, and `CalculateStutterEfficiency`.
- DSC delay depends on `dscceComputeDelay` and `dscComputeDelay`, plus output format, encoder, slice count, ODM mode, and pixel-clock/backend-clock ratio.
- Link checks depend on `RequiredDTBCLK`, `CalculateOutputLink`, output encoder enums, DP rate enums, multistream IDs, lane counts, DSC policy, and forced BPP fields.
- Hardware/policy enums control most branches: ODM mode, MPC combine policy, MALL pstate/static-screen modes, immediate flip requirement, source pixel formats, swizzle modes, rotations, output encoders/formats, DSC modes, DRAM/FCLK support enums, and clock override options.
- The code assumes fixed-size arrays inside `mode_lib->ms`, `mode_lib->mp`, and scratch locals are large enough for `num_active_planes` and that active plane count has already been derived from the cached display configuration.
- Debug and assertion behavior depends on `dml_print`, `dml_print_mode_support`, `ASSERT`, and optional `__DML_VBA_DEBUG__` / `__DML_VBA_ALLOW_DELTA__` compile-time paths.

## Risks and Invariants

- Division-by-zero risk is implicit in many formulas if upstream validation allows zero clocks, ratios, DPP counts, `ReturnBW`, `PixelClockBackEnd`, `HTotal`, or `PixelClock`. The visible code generally assumes valid mode inputs and initialized clock/state data.
- Several helper names use `Bandwith` rather than `Bandwidth`; this is cosmetic but can make symbol searches and API discovery error-prone.
- `CalculateDPPCLK` divides by `DPPPerSurface[k]` and later by `*GlobalDPPCLK`; it relies on at least one active surface and nonzero DPP allocation.
- `CalculateMALLUseForStaticScreen` greedily adds the smallest eligible optimized surface until MALL capacity is exhausted. It assumes enabled surfaces already fit; if explicit enables exceed MALL, the helper does not clear them.
- `DSCDelayRequirement` divides slices differently for ODM 2:1/4:1 and casts slice division through floating constants into `dml_uint_t`; invalid low slice counts can produce zero slices passed to `dscceComputeDelay`.
- The support-time immediate-flip bandwidth call uses `mode_lib->ms.NoOfDPP[j]` with an inline `VBA_ERROR` comment saying `DPPPerSurface` is not assigned at that point. This is an important local invariant for future maintenance.
- The prefetch searches mutate shared per-plane arrays (`PrefetchMode`, `LineTimesForPrefetch`, `VRatioPre*`, required prefetch bandwidths, cursor prefetch BW, flip state). Call ordering is significant because later support checks consume those arrays.
- In `dml_prefetch_check`, the loop condition comment says flip support is acceptable under certain no-HostVM/no-required-iflip cases, but the expression uses `s->ImmediateFlipRequiredFinal || ImmediateFlipSupportedForState[j]`. This deserves cross-checking with surrounding chunks or upstream DML intent.
- `dml_core_mode_support` has long all-conditions-must-pass expressions. Adding a new support flag requires ensuring it is initialized for both `j` states and included in the final conjunction if it should be fatal.
- Pitch support compares computed aligned pitches against supplied pitches. Any change in block-size or macro-tile helpers can silently flip mode support outcomes.
- `dml_core_mode_programming` contains a 2500-iteration assert in the prefetch search. Bad policy bounds or VStartup progression can turn unsupported modes into assertion failures rather than graceful failure in debug/assert builds.
- `memmove` is intentionally used for watermarks because source and destination can alias. Replacing it with `memcpy` is explicitly unsafe according to the in-code comment.
- In the writeback bandwidth summary, `s->WRBandwidth` is not reset inside the per-plane loop before checking each plane. If a disabled writeback plane follows an enabled one, the previous value appears to carry into `TotalWRBandwidth`; this may be intentional only if all active planes have writeback state normalized elsewhere, but it is a visible risk.
- `dml_core_get_row_heights` is cut off mid-body, so invariants for its output pointers and row-height math cannot be verified in this chunk.

## Unresolved Cross-Chunk References

- Lines before 5640 contain the start of `CalculateRequiredDispclk` and many helper implementations called here. Their assumptions about clock granularity, output links, swath/DET, VM rows, urgent latency, watermarks, and stutter efficiency are required to fully validate this chunk.
- `dml_core_get_row_heights` continues after line 9979. The visible portion only shows local setup and the start of `CalculateBytePerPixelAndBlockSizes`.
- The definitions of `display_mode_lib_st`, mode-support/programming local structs, parameter structs, enums, and array bounds are outside this chunk.
- The getter functions that consume `mode_lib->mp` outputs are outside this range, so the precise external contract for each programming field is unresolved here.
- The meaning of state index `j` is inferred from comments and assignments in this chunk; any broader policy around `MaximumMPCCombine` and hardware programming of DPP/ODM/DSC fields should be checked in adjacent chunks.
- The support-time prefetch/flip condition and MALL pstate/static-screen policy restrictions should be compared with earlier/later DML versions or comments outside this chunk to determine whether the visible boolean logic exactly matches intended behavior.


### chunk_05156f524e7f_0003 lines 9980-10362

# Chunk Research: chunk_05156f524e7f_0003

Source: `sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/display_mode_core.c`, lines 9980-10362

## Scope

This chunk is the final range of `display_mode_core.c`. It starts in the second half of `dml_core_get_row_heights()` and then defines the public DML2 mode-support and mode-programming entry points plus the exported getter functions declared in `display_mode_core.h`.

The range covers:

- Lines 9980-10059: tail of `dml_core_get_row_heights()`, selecting luma/chroma tiling geometry and calling `CalculateVMAndRowBytes()` to derive minimal DPTE and meta row heights.
- Lines 10061-10087: local cache helpers for selecting a SoC state bounding box and copying IP/SOC/policy inputs into `mode_lib->ms`.
- Lines 10089-10105: display configuration caching and initial SoC clock fetch from the selected state.
- Lines 10115-10135: `dml_mode_support()`, the public mode-support wrapper around `dml_core_mode_support()`.
- Lines 10147-10179: `dml_mode_programming()`, the public mode-programming wrapper around `dml_core_mode_programming()`.
- Lines 10181-10224: power-state search helper and `dml_mode_support_ex()`, which evaluates from a caller-provided start state to the maximum state and returns the lowest supported state.
- Lines 10226-10361: `dml_get_is_phantom_pipe()` and macro-generated getter implementations exposing calculated `mode_lib->ms` and `mode_lib->mp` values to wrapper code.

Line 10362 is the end of the source file.

## APIs And Data Contracts

- `dml_core_get_row_heights(dpte_row_height, meta_row_height, mode_lib, is_plane1, SourcePixelFormat, SurfaceTiling, ScanDirection, pitch, GPUVMMinPageSizeKBytes)`: exported utility declared in `display_mode_core.h`. In this chunk it finishes by deriving byte/block/macro-tile geometry, choosing the luma or chroma path with `is_plane1`, choosing the matching PTE buffer request capacity from `mode_lib->ip`, and returning only `*dpte_row_height` and `*meta_row_height`; all other `CalculateVMAndRowBytes()` outputs are discarded into a local dummy array.
- `dml_mode_support(mode_lib, state_idx, display_cfg)`: public wrapper. It copies global IP/SOC/policy inputs into `mode_lib->ms`, caches `display_cfg`, seeds `SOCCLK`, `DRAMSpeed`, `FabricClock`, and `DCFCLK` from the selected `state_idx`, then delegates the actual feasibility calculation to `dml_core_mode_support()`. The return value is the boolean result from that core routine.
- `dml_mode_programming(mode_lib, state_idx, display_cfg, call_standalone)`: public wrapper for programming-value calculation. It builds a local `struct dml_clk_cfg_st` that requests required frequencies for DCFCLK, DISPCLK, and every DPPCLK, caches the same input state as mode support, optionally runs a partial mode-support preparation path for standalone programming, then calls `dml_core_mode_programming()`. It returns `mode_lib->mp.PrefetchAndImmediateFlipSupported`.
- `dml_mode_support_ex(in_out_params)`: public parameter-struct API. It searches power states from `in_start_state_idx` through `mode_lib->states.num_states - 1`; on success it writes `out_lowest_state_idx` and copies `mode_lib->ms.support` into `*out_evaluation_info`.
- `dml_get_is_phantom_pipe(mode_lib, pipe_idx)`: maps `pipe_idx` through `mode_lib->mp.pipe_plane[]`, then returns whether the cached display config for that plane requested `dml_use_mall_pstate_change_phantom_pipe`.
- `dml_get_*` scalar getters: macro-generated functions returning values from `mode_lib->mp`, `mode_lib->ms`, or cached IP fields. Examples include watermarks, bandwidth, urgent latency, calculated clocks, chunk sizes, and immediate-flip byte totals.
- `dml_get_*` per-surface getters: macro-generated functions accepting `surface_idx`, translating it through `mode_lib->mp.pipe_plane[surface_idx]`, and reading per-plane arrays such as DPPCLK, DLG timings, delivery times, PTE/meta group sizes, swath heights, DET sizes, DCC block properties, MALL values, and PTE row metadata.

The public declarations for these functions live in `display_mode_core.h`. Most getter names are a stable ABI-like surface for DML2 wrapper code and downstream DC code.

## Control Flow

`dml_core_get_row_heights()` relies on previous lines for local declarations and the `CalculateBytePerPixelAndBlockSizes()` call. In this chunk, it selects plane-specific values, emits optional `__DML_RQ_DLG_CALC_DEBUG__` tracing, invokes `CalculateVMAndRowBytes()` with a minimal synthetic configuration, and returns through its two output pointers. The helper intentionally supplies constants such as one DPP, GPUVM enabled, four page-table levels, DCC enabled, zero viewport dimensions, and zero DCC meta pitch because only row-height outputs are needed.

`dml_get_soc_state_bounding_box()` is a bounded array accessor for `states->state_array[state_idx]`. It prints the requested state, asserts if the index is outside `states->num_states`, and returns the selected struct by value.

`cache_ip_soc_cfg()` is the common setup path for both public wrappers. It stores the requested state index, computes `max_state_idx`, copies `mode_lib->soc`, `mode_lib->ip`, and `mode_lib->policy` into `mode_lib->ms`, and snapshots both the requested state and the maximum state with `dml_get_soc_state_bounding_box()`. `cache_display_cfg()` separately copies the caller display configuration into `mode_lib->ms.cache_display_cfg`.

`dml_mode_support()` runs a straight-line wrapper flow: log start, cache IP/SOC/policy and display config, fetch selected-state clocks, call `dml_core_mode_support()`, log the result, and return it.

`dml_mode_programming()` first initializes `clk_cfg` to zero and then sets all clock options to `dml_use_required_freq`. After input caching and clock seeding, the `call_standalone` branch forces `mode_lib->ms.support.ImmediateFlipSupport = 1` and calls `dml_core_mode_support_partial()` before programming. All paths then call `dml_core_mode_programming()` and return the programmed prefetch/immediate-flip support flag.

`mode_support_pwr_states()` validates that the requested state interval is ordered and within the state table, initializes `*lowest_state_idx` to `end_state_idx`, and scans upward. It stops at the first state where `dml_mode_support()` returns true, records that state, and returns a boolean-like `dml_uint_t`.

`dml_mode_support_ex()` is a thin adapter over `mode_support_pwr_states()`. It always uses the last SoC state as the end of the scan. It copies evaluation info only when a supporting state is found; failure leaves `*out_evaluation_info` untouched in this chunk.

The getter block contains no branching except `dml_get_is_phantom_pipe()`. Macro expansion creates many simple functions with direct field reads.

## State And Invariants

- `mode_lib->ms` is the mode-support working state. This chunk repopulates its input snapshots before invoking support or programming: selected/max state indices, selected/max bounding boxes, IP parameters, SoC parameters, policy, and display config.
- `mode_lib->mp` is the mode-programming output state. This chunk does not calculate most `mp` fields directly; it exposes them through getters after `dml_core_mode_programming()` or earlier core calculations have populated them.
- `mode_lib->states.num_states` must be nonzero before `cache_ip_soc_cfg()`, because it computes `max_state_idx = num_states - 1` and fetches the max state without a local empty-table check.
- `state_idx` and `end_state_idx` must be valid indexes into `states.state_array[]`; invalid values assert in `dml_get_soc_state_bounding_box()` or `mode_support_pwr_states()`.
- `dml_mode_programming()` assumes the local `clk_cfg` array loop over `__DML_NUM_PLANES__` matches the size of `dml_clk_cfg_st.dppclk_option[]`.
- Per-surface getters interpret their `surface_idx` argument as an index into `mode_lib->mp.pipe_plane[]`, not directly as a plane index. The returned value comes from the mapped plane.
- `dml_get_is_phantom_pipe()` similarly depends on `mode_lib->mp.pipe_plane[pipe_idx]` being initialized and consistent with `ms.cache_display_cfg.plane.UseMALLForPStateChange[]`.
- Several getters return values from `mode_lib->ms.ip` rather than `mode_lib->ip`, so they reflect the cached IP snapshot used for the most recent calculation, not necessarily later mutations to the top-level `mode_lib->ip`.

## Dependencies

- Internal calculation helpers from earlier in the same file: `CalculateBytePerPixelAndBlockSizes()`, `CalculateVMAndRowBytes()`, `dml_core_mode_support()`, `dml_core_mode_support_partial()`, and `dml_core_mode_programming()`.
- Shared DML structs and enums from `display_mode_core_structs.h`: `display_mode_lib_st`, `dml_display_cfg_st`, `soc_states_st`, `soc_state_bounding_box_st`, `dml_clk_cfg_st`, `dml_mode_support_ex_params_st`, `dml_mode_support_info_st`, and MALL/pstate enums.
- Debug/assert infrastructure: `dml_print()` and `ASSERT()`.
- Header contract in `display_mode_core.h`, which declares these public wrappers and all generated getter symbols.
- Wrapper consumers in nearby DML2 code call this API surface. For example, `dml2_wrapper_fpu.c` prepares and calls `dml_mode_support_ex()` through its packing path, while `dml2_utils.c` consumes getters to populate DLG/RQ timing, DET, MALL, watermark, clock, and bandwidth fields in DC state.

## Risks

- `dml_get_soc_state_bounding_box()` asserts on invalid indexes but still returns `states->state_array[state_idx]` after the assertion block. In builds where `ASSERT()` does not stop execution, an invalid index could still read out of bounds.
- `cache_ip_soc_cfg()` underflows `mode_lib->states.num_states - 1` if `num_states` is zero. This chunk assumes state table initialization happened earlier.
- `dml_mode_support_ex()` only writes `*out_evaluation_info` on success. Callers must clear or ignore the evaluation struct on failure; otherwise stale mode-support diagnostics can survive.
- `dml_mode_programming()` declares a TODO for a clock-configuration input. It currently always uses required clocks and ignores `display_cfg->clk_overrides`, if the caller expected overrides to affect this public wrapper.
- The standalone programming branch unconditionally sets `ImmediateFlipSupport = 1` before partial support calculation. That is an intentional assumption in the comment, but it can mask unsupported immediate-flip cases if a caller uses standalone mode without a prior full support pass.
- Getter functions perform no null, bounds, or freshness checks. They assume a successful prior calculation populated `mode_lib->ms`, `mode_lib->mp`, and `mp.pipe_plane[]`.
- The per-surface getter macro name uses `surface_idx`, but the implementation first indexes `mp.pipe_plane[surface_idx]`. If callers pass a true plane index where a DML pipe index is expected, returned values can be for the wrong plane.
- `display_mode_core.h` declares `dml_get_nonurgent_latency()`, but this chunk's generated scalar getter block does not define it. That declaration/definition mismatch is visible only by comparing with the header and may be resolved elsewhere or be dead API, but no definition appears in this file range.

## Unresolved Cross-Chunk References

- The beginning of `dml_core_get_row_heights()` and its declarations are before this chunk at lines 9939-9979.
- The implementations and detailed state writes for `dml_core_mode_support()`, `dml_core_mode_support_partial()`, and `dml_core_mode_programming()` are earlier in the file. This chunk only wraps and exposes their results.
- The members returned by the getter block are populated across earlier mode-support, prefetch, VM-row, swath/DET, watermark, and programming calculations; this chunk does not show the formulas or validation for those fields.
- Caller-side packing of `dml_mode_support_ex_params_st`, mapping of DC state into `dml_display_cfg_st`, and mapping of DML pipe indexes back into DC pipe contexts are outside this chunk, mainly in DML2 wrapper/util files.
- The declaration mismatch around `dml_get_nonurgent_latency()` needs whole-file or build-level confirmation before determining whether it is an actual link risk or an unused stale declaration.

