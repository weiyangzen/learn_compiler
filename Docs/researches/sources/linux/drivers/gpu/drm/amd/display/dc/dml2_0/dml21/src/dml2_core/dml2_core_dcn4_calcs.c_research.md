# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_core/dml2_core_dcn4_calcs.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_290d16f0847a_0001: lines 1-5280
- chunk_d48134e7f3d6_0002: lines 5281-9675
- chunk_3aa69e53188f_0003: lines 9676-13402

## Synthesized Findings

### chunk_290d16f0847a_0001 lines 1-5280

# Chunk Research: chunk_290d16f0847a_0001

Source path: `sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_core/dml2_core_dcn4_calcs.c`
Line range: 1-5280

## Scope and Role

This chunk is the front portion of the DCN4 DML2 display mode calculation implementation. It defines file-local constants, logging/string helpers, many generated readout accessors, and the main helper layer used to derive format geometry, swath sizes, DET/compressed-buffer allocation, VM/PTE/meta row geometry, DCC and mcache attributes, bandwidth availability/requirements, urgent latency, deep-sleep clocks, ODM/link constraints, writeback/DTBCLK/DSC delays, MALL sizing, 3DLUT sizing, arbitration/extra latency, and the beginning of prefetch scheduling.

The range ends inside `CalculatePrefetchSchedule()` at line 5280, before that function completes its source-line, bandwidth, prefetch, and no-time-to-prefetch decisions. Public mode-support/programming entry points declared in `dml2_core_dcn4_calcs.h` are not yet reached in this chunk, but later code in the same file calls the helpers defined here.

## Visible APIs and Entry Points

- Externally visible helpers in this range are `dml2_core_internal_bw_type_str()` and `dml2_core_internal_soc_state_type_str()`, both also declared in `dml2_core_dcn4_calcs.h`.
- Diagnostic and generic helpers include `dml2_print_mode_support_info()`, `dml2_core_div_rem()`, `dml_round_to_multiple()`, `get_stream_output_bpp()`, `dml_get_num_active_pipes()`, `dml_calc_pipe_plane_mapping()`, `dml_is_phantom_pipe()`, and `dml_get_is_phantom_pipe()`.
- Macro-generated getter APIs expose many `mode_lib->mp` and `mode_lib->ms` values by pipe, plane, or global field. These cover DPTE/VM group sizes, swath heights, VStartup/VUpdate/VReady offsets, DET and MALL sizes, mcache counts/offsets, watermarks, bandwidth required/available, urgent/non-urgent latencies, compressed buffer state, unbounded-request enablement, and debug flags.
- Format, tiling, and geometry helpers include `dml_is_420()`, `dml_get_tile_block_size_bytes()`, `dml_is_vertical_rotation()`, `dml_get_gfx_version()`, `CalculateBytePerPixelAndBlockSizes()`, `CalculateSinglePipeDPPCLKAndSCLThroughput()`, and `CalculateSwathWidth()`.
- Return buffer, DET, and swath APIs include `CalculateMaxDETAndMinCompressedBufferSize()`, `UnboundedRequest()`, `CalculateDETBufferSize()`, and `CalculateSwathAndDETConfiguration()`.
- Link and display output APIs include `PixelClockAdjustmentForProgressiveToInterlaceUnit()`, `CalculateRequiredDispclk()`, `TruncToValidBPP()`, `dscceComputeDelay()`, `dscComputeDelay()`, `DecideODMMode()`, `CalculateODMConstraints()`, `ValidateODMMode()`, `CalculateODMMode()`, `CalculateOutputLink()`, `CalculateWriteBackDISPCLK()`, `RequiredDTBCLK()`, and `DSCDelayRequirement()`.
- VM, PTE, metadata, DCC, mcache, and MALL APIs include `CalculateHostVMDynamicLevels()`, `CalculateVMAndRowBytes()`, `CalculatePrefetchSourceLines()`, `CalculateRowBandwidth()`, `CalculateMALLUseForStaticScreen()`, `CalculateDCCConfiguration()`, `calculate_mcache_row_bytes()`, `calculate_mcache_setting()`, `calculate_mall_bw_overhead_factor()`, `CalculateVMRowAndSwath()`, `CalculateSurfaceSizeInMall()`, and `calculate_tdlut_setting()`.
- Bandwidth, latency, and clock APIs include `dml_get_return_bandwidth_available()`, `calculate_bandwidth_available()`, `calculate_avg_bandwidth_required()`, `CalculateUrgentLatency()`, `CalculateTripToMemory()`, `CalculateMetaTripToMemory()`, `calculate_cursor_req_attributes()`, `calculate_cursor_urgent_burst_factor()`, `CalculateUrgentBurstFactor()`, `CalculateDCFCLKDeepSleepTdlut()`, `CalculateDCFCLKDeepSleep()`, `get_urgent_bandwidth_required()`, `CalculateTarb()`, `CalculateTWait()`, and `CalculateExtraLatency()`.
- `CalculatePrefetchSchedule()` begins at line 5116 and is only partially visible. In this chunk it initializes locals/outputs, calculates VUpdate and dynamic metadata timing, computes VM/meta trip times, checks dynamic metadata timing, and calculates `DSTXAfterScaler` through the line-5280 debug logging block.

## Core State and Data Structures

- `struct dml2_display_cfg` is the dominant input. This chunk reads `num_planes`, `num_streams`, plane descriptors, stream descriptors, GPUVM/HostVM controls, plane overrides, MALL/static-screen overrides, cursor and 3DLUT setup, output encoders/formats, DSC controls, timing, viewport/surface geometry, tiling, rotation, scaling, and bandwidth-related feature flags.
- `struct dml2_core_internal_display_mode_lib` is accessed by generated getters through `mode_lib->mp` and `mode_lib->ms`. The getters expose calculated mode-programming values, mode-support values, watermarks, bandwidth arrays, mcache allocation, and hardware debug fields to later programming/reporting APIs.
- `struct dml2_core_internal_scratch` owns large local parameter and temporary structs. Several helpers use scratch substructures to avoid stack growth, notably `CalculateVMRowAndSwath()`, `CalculateSwathAndDETConfiguration()`, `calculate_mcache_setting()`, `TruncToValidBPP()`, `CalculateDETBufferSize()`, `get_urgent_bandwidth_required()`, and the partial `CalculatePrefetchSchedule()`.
- Per-plane arrays carry most state through the helper pipeline: byte-per-pixel values, block dimensions, swath widths/heights, DET sizes, full-swath bytes, DPP-per-surface counts, ODM modes, bandwidths, PTE row dimensions, meta row dimensions, mcache rows/offsets, MALL surface sizes, cursor bandwidths, urgent burst factors, and support booleans.
- `struct dml2_core_shared_calculate_vm_and_row_bytes_params` is a dense pointer-based parameter block. It is populated separately for chroma and luma by `CalculateVMRowAndSwath()` and receives output pointers for DPTE row geometry, one-row-per-frame variants, vmpg sizes, PTE request geometry, meta row geometry, and frame-level PTE byte counts.
- `struct dml2_core_calcs_CalculateSwathAndDETConfiguration_params` collects the swath/DET contract: DPP splits, return-buffer sizes, bandwidths, block geometry, output swath dimensions, request sizes, DET luma/chroma partitioning, compressed buffer size, unbounded-request state, viewport support flags, and `compbuf_reserved_space_64b`.
- `struct dml2_core_calcs_calculate_mcache_setting_params` and `struct dml2_core_calcs_calculate_tdlut_setting_params` model DCC metadata cache allocation and 3DLUT fetch/delivery sizing. They use GPUVM page sizes, tile blocks, viewport alignment, mcache line/size constraints, and cursor-buffer storage.
- `struct dml2_soc_bb` supplies SoC return-bus width, fabric/DRAM datapaths, and QoS derate tables for average and urgent bandwidth availability.
- Enumerations used heavily in this chunk include source pixel formats, swizzle modes, rotation angles, ODM modes, output encoders/formats, DP rates, DSC enable state, core bandwidth type, core SoC state type, QoS parameter type, SVP/MALL override modes, and DCC request type.

## Control Flow

- The file starts with constants for 420 buffer width, DSC slice/compression limits, pre-C-state rate-limit behavior, and maximum VStartup start. The first helpers translate bandwidth/state enums into strings and print mode-support fields, usually only failed fields when requested.
- Format geometry is derived in stages. `dml_is_420()`, `dml_get_tile_block_size_bytes()`, `dml_get_gfx_version()`, and `dml_is_vertical_rotation()` feed `CalculateBytePerPixelAndBlockSizes()`, which computes luma/chroma DET bytes-per-pixel, storage bytes-per-pixel, 256-byte block dimensions, macro-tile dimensions, and linear-128 request flags.
- `CalculateSinglePipeDPPCLKAndSCLThroughput()` calculates luma/chroma scaler throughput and single-DPP clock requirements from ratios, taps, pixel clock, and source format. High tap counts enforce at least twice the pixel clock.
- `CalculateSwathWidth()` uses viewport dimensions, rotation, ODM combine factors, DPP splits, block geometry, surface bounds, and stationary viewport handling to produce single-DPP and per-pipe swath widths, maximum swath heights, request counts per swath, and rounded aligned swath widths for luma/chroma.
- `CalculateMaxDETAndMinCompressedBufferSize()` establishes return-buffer partition limits. `CalculateDETBufferSize()` then allocates DET per surface, either via unbounded-request special handling, fixed overrides, minimum two-swath requirements, stream-stable pixel-rate budgets when `minimize_det_reallocation` is set, or proportional bandwidth allocation when stream-stable allocation fails.
- `CalculateSwathAndDETConfiguration()` orchestrates swath width, full-swath byte sizing, unbounded-request eligibility, DET allocation, final swath-height selection, request-size selection, viewport support checks, luma/chroma DET partitioning, compressed-buffer reservation, and `hw_debug5` setup. It also applies special phantom-pipe sizing and 420_10 swath-byte rounding.
- Link handling flows from required DISPCLK and BPP selection into ODM and output-link decisions. `TruncToValidBPP()` validates forced or auto BPP against link capacity and DSC/non-DSC legal values. `CalculateODMMode()` either honors a forced ODM mode or uses `DecideODMMode()` plus `ValidateODMMode()` to satisfy DISPCLK, DSC active-width/slice, 420 active-width, DPP/OPP capacity, and divisibility constraints.
- `CalculateOutputLink()` chooses output type/rate and DSC/FEC requirements for HDMI, DP/eDP, DP2.0, and HDMI FRL. It probes rates in ascending order constrained by PHY clocks and requested DP rate, retries with DSC when `dml2_dsc_enable_if_necessary` is allowed, and reports BPP through `TruncToValidBPP()`.
- DSC delay handling is split between `dscceComputeDelay()` for slice/bitstream construction delay and `dscComputeDelay()` for fixed DSCC pipeline delay. `DSCDelayRequirement()` scales these by ODM slice factor, blanking overhead, and pixel-clock/backend-clock ratio.
- VM row calculation first computes HostVM dynamic levels. `CalculateVMAndRowBytes()` derives metadata request dimensions, meta rows, frame-level meta PTE bytes, DPDE/MPDE bytes, pixel PTE request shape, vmpg size, DPTE row width/height, one-row-per-frame DPTE row values, and VM byte totals. `CalculateVMRowAndSwath()` calls it for chroma and luma, computes prefetch source lines, MALL-for-static-screen selection, PTE buffer mode, BIGK fragment size, use-one-row-for-frame flags, meta/PTE buffer support flags, and row bandwidths.
- DCC and mcache logic calculates request type and compressed block programming from DET fit limits, scan direction, byte depth, and chroma presence. MCache row bytes are then computed from VM page/tile alignment, metadata per channel, mcache line rounding, per-channel row bytes, and possible luma/chroma or iMALL mcache sharing. Offset arrays split the viewport into mcache-sized access segments.
- Bandwidth availability uses SoC derate tables. `dml_get_return_bandwidth_available()` computes ideal SDP, fabric, and DRAM bandwidth and applies average or urgent derates for sys-active and SVP-prefetch states, with HostVM-specific urgent DRAM derates. `calculate_bandwidth_available()` fills full state/type arrays plus min and VM-only variants.
- Required average bandwidth sums plane read bandwidths with DCC and MALL overhead factors, cursor bandwidth, and phantom-pipe exclusion for sys-active but inclusion for SVP-prefetch. `get_urgent_bandwidth_required()` builds per-plane urgent requirements as the max of VM-row, flip-and-active, flip-and-prefetch, active-plus-excess, and max-prefetch cases, with optional flip inclusion and qualified-row bandwidth behavior.
- Latency helpers choose between DCN4 QoS-cycle formulas and legacy latency inputs. `CalculateUrgentLatency()`, `CalculateTripToMemory()`, and `CalculateMetaTripToMemory()` convert FCLK/UCLK cycle budgets and margins into microseconds. `CalculateTarb()` adds arbitration bytes for chunks, metadata, 3DLUT groups, and DPTE groups, adjusted for HostVM inefficiency. `CalculateExtraLatency()` combines arbitration, return path, reordering/ROB/outstanding-request, HostVM trip, and prefetch variants.
- Cursor and urgent burst helpers size cursor chunks, cursor total buffer bytes, cursor urgent burst factors, luma/chroma DET urgent burst factors, and not-enough-latency-hiding flags.
- DCFCLK deep sleep calculation first derives per-plane delivery-time requirements from scaler ratios, throughput, DPPCLK, swath width, byte depth, and pixel rate. It then enforces return-bus read-bandwidth requirements and can raise deep-sleep DCFCLK for 3DLUT prefetch throughput.
- MALL and 3DLUT helpers calculate per-surface MALL footprint and exceeded-size flags, then calculate 3DLUT pitch, footprint, GPUVM PTE bytes, bytes per frame/group, delivery/drain rates, optional time, and bytes to deliver.
- The visible part of `CalculatePrefetchSchedule()` resets many output/local fields, computes dynamic metadata setup windows, calculates VM/meta trip timing and flip variants, checks whether dynamic metadata fits in VStartup, computes DPP/DISPCLK pipeline cycles, returns early when clocks are zero, and calculates `DSTXAfterScaler` including DSC delay, ODM, DPP split, and MSO/split offsets. The remainder is outside this chunk.

## Dependencies

- Local headers are `dml2_internal_shared_types.h`, `dml2_core_dcn4_calcs.h`, `dml2_debug.h`, `lib_float_math.h`, and `dml_top_types.h`.
- Math helpers from `lib_float_math.h` are central: `math_ceil2`, `math_floor2`, `math_round`, `math_log`, and `math_min2`/`math_max2` through `math_max5`.
- Logging/assertion behavior depends on `DML_LOG_VERBOSE`, `DML_ASSERT`, and optional `__DML_VBA_DEBUG__` blocks.
- Struct definitions for the large parameter blocks and scratch locals live in `dml2_core_shared_types.h`; the file-local helpers in this chunk are called later by mode-support/programming routines outside the line range.
- Hardware model dependencies include DCN4 return-buffer/DET/ROB concepts, DCHUB/SDP/fabric/DRAM bandwidth, HostVM/GPUVM page tables, DCC metadata, MALL/iMALL/SVP modes, mcache geometry, DSC/DSCC timing, ODM combine/split modes, DP/DP2/eDP/HDMI/FRL link rates, FEC, 3DLUT fetch, cursor buffer sizing, and dynamic metadata timing.

## Risks and Invariants

- Array bounds rely on callers keeping `NumberOfActiveSurfaces`, `num_planes`, `num_streams`, DPP counts, and mcache counts within `DML2_MAX_PLANES` and related maxima. Many loops do not add local bounds checks.
- Several helpers divide by caller-supplied sizes, clocks, widths, heights, bandwidths, and page sizes. Zero or inconsistent inputs can produce division by zero or invalid `math_log()` domains, especially in PTE row height, mcache, line-time, and prefetch timing paths.
- `dml_calc_pipe_plane_mapping()` writes sequentially according to `dpps_used`; if total DPPs exceed the pipe-plane array size, this chunk has no guard.
- The generated per-pipe getters assume `mode_lib->mp.pipe_plane[pipe_idx]` maps to a valid plane. A sentinel such as `__DML2_CALCS_PIPE_NO_PLANE__` would be unsafe if passed to these getters.
- `CalculateBytePerPixelAndBlockSizes()` logs `surf_linear128_l/c` before it initializes them in some paths, so callers should not depend on those log values unless outputs were preinitialized.
- `CalculateSwathWidth()` computes chroma surface aligned dimensions even when chroma block width/height may be zero for non-dual-plane formats; correctness relies on later guards and initialized plane1 descriptors.
- DET allocation mixes per-plane DET sizes with per-DPP multiplication. Override values can consume pool space without local validation against total capacity beyond subsequent support checks.
- `CalculateDETBufferSize()` uses unsigned pool subtraction. Bad overrides or DPP counts could underflow `DETBufferSizePoolInKByte`.
- `CalculateVMAndRowBytes()` uses formulas such as `meta_surface_bytes - meta_vmpg_bytes` and `Pitch * height * bytes - MacroTileSizeBytes` inside unsigned-oriented calculations. Small surfaces rely on floating math and ceil behavior to avoid underflow-like effects.
- `calculate_mcache_row_bytes()` asserts `*num_mcaches > 0` at the end even though it sets `num_mcaches = 0` when both full viewport dimensions are zero. Zero-sized viewport inputs can therefore assert.
- `CalculateVMRowAndSwath()` applies a forced PTE buffer mode override and then immediately overwrites `PTE_BUFFER_MODE[k]` with the computed expression. If intentional, the override is ineffective in this visible code.
- ODM validation checks HActive divisibility but carries a TODO that other horizontal timing fields also need divisibility checks. Link or timing programming may still fail later for modes that pass here.
- `TruncToValidBPP()` uses `0` and `__DML2_CALCS_DPP_INVALID__` sentinel values in a double-returning API. Callers must distinguish invalid from a valid zero-BPP failure path consistently.
- `CalculateOutputLink()` uses zero output BPP as the retry/failure sentinel. Any future valid zero representation would conflict with the control flow.
- DCC, mcache, and MALL calculations have several comments marked `FIXME_DCN4`, `VBA_DELTA`, or `VBA_ERROR`, indicating known divergence from prior VBA/reference behavior.
- `CalculatePrefetchSchedule()` is incomplete in this chunk. The visible early return on zero DPPCLK or DISPCLK returns `true`, but the final meaning of the boolean is resolved by the remainder of the function outside this line range.

## Unresolved Cross-Chunk References

- The public APIs declared in `dml2_core_dcn4_calcs.h`, including `dml2_core_calcs_mode_support_ex()`, `dml2_core_calcs_mode_programming_ex()`, and the register/programming getters, are implemented after this chunk and are needed to see how these helpers are sequenced and exposed.
- Calls to `calculate_bandwidth_available()`, `CalculateSwathAndDETConfiguration()`, `CalculateVMRowAndSwath()`, `get_urgent_bandwidth_required()`, `calculate_mcache_setting()`, `calculate_tdlut_setting()`, and `CalculatePrefetchSchedule()` occur later in this file, outside the range.
- `CalculatePrefetchSchedule()` continues past line 5280. The rest of that function should be reviewed with this chunk because it consumes the variables initialized here and decides final prefetch bandwidths, prefetch lines, 3DLUT row bytes, and no-time-to-prefetch status.
- The later mode-support and mode-programming passes determine when sys-active versus SVP-prefetch bandwidth arrays are checked, how phantom pipes and main pipes are paired, and how support booleans in `mode_lib->ms.support` are finalized.
- Struct and enum definitions in `dml2_core_shared_types.h`, `dml2_internal_shared_types.h`, and top-level DML headers are required to resolve all fields used in the pointer-heavy parameter blocks.
- Hardware register conversion routines after this chunk are needed to confirm how computed values such as request sizes, DET partitioning, mcache offsets, PTE buffer mode, BIGK fragment size, watermarks, VUpdate/VReady, and output link selections are programmed.


### chunk_d48134e7f3d6_0002 lines 5281-9675

# Chunk Research: chunk_d48134e7f3d6_0002

Source: `sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_core/dml2_core_dcn4_calcs.c`
Line range: 5281-9675

## Scope

This chunk begins in the middle of `CalculatePrefetchSchedule` and ends immediately after the public `dml2_core_calcs_mode_support_ex` wrapper, with the next helper (`CalculatePixelDeliveryTimes`) only introduced by its signature. It covers the tail of prefetch scheduling, global prefetch admission, peak/urgent bandwidth checks, immediate-flip scheduling, watermark and p-state/MALL support calculations, several bandwidth/QoS helpers, and most of the DCN4 mode-support pipeline.

## APIs And Entry Points

- `CalculatePrefetchSchedule(...)` tail, lines 5281-5954: completes prefetch timing/bandwidth calculations and returns `NoTimeToPrefetch`.
- `get_num_lb_source_lines(...)`, lines 5956-5975: computes source lines hidden by line buffer capacity.
- `find_max_impact_plane(...)`, lines 5977-5993: chooses the other plane with maximum return-path impact.
- `calculate_impacted_Tsw(...)`, lines 5995-6005: sums other planes' prefetch swath bytes and divides by bandwidth.
- `CheckGlobalPrefetchAdmissibility(...)`, lines 6007-6119: optional aggregate multi-plane prefetch check under `DML_GLOBAL_PREFETCH_CHECK`.
- `calculate_peak_bandwidth_required(...)`, lines 6121-6338: fills urgent, non-urgent, vactive, and qualifier bandwidth matrices.
- `check_urgent_bandwidth_support(...)`, lines 6340-6414: compares required urgent/vactive bandwidths against available SDP/DRAM bandwidth.
- `get_bandwidth_available_for_immediate_flip(...)`, lines 6416-6440: computes leftover bandwidth for immediate flip.
- `calculate_immediate_flip_bandwidth_support(...)`, lines 6442-6488: validates urgent bandwidth with flip included.
- `CalculateFlipSchedule(...)`, lines 6490-6703: derives per-pipe flip timings and bandwidth.
- `CalculateWatermarksMALLUseAndDRAMSpeedChangeSupport(...)`, lines 6705-6980: computes watermarks, active/vblank p-state support, MALL subviewport requirements, and G6 temp-read support.
- `calculate_bytes_to_fetch_required_to_hide_latency(...)`, lines 6982-7023: determines vactive fill bytes needed to hide blackout latency.
- `calculate_vactive_det_fill_latency(...)`, lines 7025-7074: computes informative DET fill delay from excess peak bandwidth.
- `calculate_excess_vactive_bandwidth_required(...)`, lines 7076-7099: derives required excess fill bandwidth from plane override delay.
- `uclk_khz_to_dram_bw_mbps(...)`, lines 7101-7118; `dram_bw_kbps_to_uclk_mhz(...)`, lines 7120-7127: DRAM bandwidth/frequency conversions.
- `get_qos_param_index(...)`, lines 7129-7150; `get_active_min_uclk_dpm_index(...)`, lines 7152-7173: select QoS/DPM table indices for current UCLK.
- `get_pipe_flip_bytes(...)`, lines 7175-7187: estimates flip VM/row/meta bytes.
- `calculate_hostvm_inefficiency_factor(...)`, lines 7189-7216: scales HostVM transfer cost when GPUVM and HostVM are enabled.
- `core_dcn4_g6_temp_read_blackout_table` and `get_g6_temp_read_blackout_us(...)`, lines 7218-7288: table-backed or SoC-overridden G6 blackout lookup.
- `get_max_urgent_latency_us(...)`, lines 7290-7303: computes DCN4x maximum urgent latency.
- `calculate_pstate_keepout_dst_lines(...)`, lines 7305-7325: converts DRAM clock-change watermark to stream destination-line keepout.
- `dml_core_ms_prefetch_check(...)`, lines 7327-7966: mode-support sub-pipeline for extra latency, prefetch, urgent bandwidth, flip, and watermarks.
- `dml_core_mode_support(...)`, lines 7968-9645: main mode-support evaluation.
- `dml2_core_calcs_mode_support_ex(...)`, lines 9647-9665: exported wrapper that calls `dml_core_mode_support` and copies support info on success.

## Control Flow

The tail of `CalculatePrefetchSchedule` finalizes OTO and EQU prefetch paths. It computes rounded VM/row trip times, no-bandwidth latency (`Tno_bw`), swath bytes, OTO bandwidth and time, then derives EQU prefetch time from `VStartup`, setup/calc/wait latency, and scaler delay. If enough time exists, it tries four bandwidth cases (`prefetch_bw1` through `prefetch_bw4`) representing VM+rows+swath, VM+swath, rows+swath, and swath-only pressure. It picks the case whose transfer times match rounded latency constraints, chooses OTO or EQU based on the smaller destination prefetch window, derives VM/row destination-line allocations, prefetch cursor bandwidth, VRatio prefetch values, and per-plane prefetch pixel data bandwidth. Failure clears all prefetch outputs and sets `NoTimeToPrefetch`.

`CheckGlobalPrefetchAdmissibility` models aggregate return-path pressure across planes. For each plane, it estimates detile fill burst bytes, converts that to accumulated return-path cycles, clamps to a ROB/CDB worst case, then computes each plane's `impacted_dst_y_pre` from the most impactful other plane plus remaining planes' prefetch swath time. When the impacted prefetch requirement exceeds the selected per-plane schedule, it requests a one-time prefetch schedule recalculation.

`dml_core_ms_prefetch_check` is a major sub-flow. It computes HostVM inefficiency, 3DLUT settings, extra latency, then enters a do/while that calls `CalculatePrefetchSchedule` for each active plane. After per-plane prefetch, it recomputes deep-sleep DCFCLK, rejects schedules that violate prefetch register limits or VRatio limits, computes prefetch urgent burst factors, calculates peak bandwidth, checks urgent bandwidth, optionally runs global prefetch admission, and repeats if a global-impact recalculation was requested. If prefetch remains supported, it computes available immediate-flip bandwidth, per-pipe flip bytes, lower-bound flip bandwidth, bandwidth-with-flip matrices, and immediate-flip support. It then constructs watermark parameters and calls `CalculateWatermarksMALLUseAndDRAMSpeedChangeSupport`.

`dml_core_mode_support` is the top-level mode-support pipeline for one minimum clock index. It resets scratch/mode-support state, initializes clocks and bandwidths from `min_clk_table`, validates scaler ratios/taps and source format/rotation, computes bytes-per-pixel/block geometry, vactive swath/cursor/writeback bandwidth, writeback support, viewport and pitch support, DSC/ODM/link choices, DPP/OPP counts, DISPCLK/DPPCLK requirements, output resource counts, DSC/DTBCLK/DSCCLK support, swath/DET allocation, MALL size, VM row/swath geometry, PTE/DCC meta buffers, vactive fill requirements, urgent and trip-to-memory latencies, cursor and vactive burst factors, deep-sleep clock, writeback delay, maximum vstartup, MALL/p-state invalid combinations, outstanding request latency support, mcache settings, available/average bandwidth, prefetch/flip/watermark checks, ROB support, and informative vactive DET fill delay. It finally ANDs all support flags into `ModeSupport`, copies selected programming/support fields, and returns the result.

`dml2_core_calcs_mode_support_ex` is a thin logging wrapper: it calls `dml_core_mode_support`, copies `mode_lib->ms.support` to `out_evaluation_info` only when supported, logs reserved vblank per plane, and returns the boolean result as `unsigned int`.

## State And Data Flow

The chunk uses `mode_lib->scratch` as transient storage and `mode_lib->ms` as the accumulated mode-support state. The main persistent output is `mode_lib->ms.support`, including booleans such as `PrefetchSupported`, `ImmediateFlipSupport`, `ModeSupport`, bandwidth matrices, watermarks, ODM/DSC/FEC/output fields, per-plane DPP and MPC flags, aligned pitches, and MALL/subviewport values.

Important per-plane arrays populated or consumed in this chunk include `NoOfDPP`, `NoOfOPP`, `SwathWidthY/C`, `SwathHeightY/C`, `DETBufferSizeY/C`, `BytePerPixelY/C`, `vactive_sw_bw_l/c`, `cursor_bw`, `RequiredPrefetchPixelDataBWLuma/Chroma`, `RequiredPrefetchBWMax`, `prefetch_vmrow_bw`, `prefetch_cursor_bw`, `VRatioPreY/C`, `LinesForVM`, `LinesForDPTERow`, `dst_y_prefetch`, `final_flip_bw`, `SurfaceSizeInMALL`, `DPTEBytesPerRow`, `meta_row_bytes`, `dpte_row_bw`, `meta_row_bw`, and mcache allocation fields.

The code repeatedly derives stream timing data through `display_cfg->plane_descriptors[k].stream_index`, so per-plane calculations depend on correct plane-to-stream mapping. Phantom pipes are skipped or zeroed in selected checks, but many loops still index by `num_active_planes` and rely on `dml_is_phantom_pipe` branches to avoid counting phantom resources.

## Dependencies

This chunk depends heavily on helpers defined before line 5281, including `dml_is_420`, `dml_is_vertical_rotation`, `CalculateBytePerPixelAndBlockSizes`, `CalculateSinglePipeDPPCLKAndSCLThroughput`, `CalculateSwathAndDETConfiguration`, `CalculateVMRowAndSwath`, `CalculateUrgentLatency`, `CalculateTripToMemory`, `CalculateExtraLatency`, `CalculateUrgentBurstFactor`, `CalculateDCFCLKDeepSleep`, `CalculateDCFCLKDeepSleepTdlut`, `CalculateOutputLink`, `CalculateODMMode`, `CalculateSurfaceSizeInMall`, `calculate_tdlut_setting`, `calculate_bandwidth_available`, `calculate_avg_bandwidth_required`, and `get_urgent_bandwidth_required`.

It also depends on math/log/assert utilities (`math_ceil`, `math_ceil2`, `math_floor2`, `math_max2`, `math_max3`, `math_min2`, `DML_LOG_VERBOSE`, `DML_ASSERT`), compile-time macros (`__DML_VBA_DEBUG__`, `DML_GLOBAL_PREFETCH_CHECK`, `DML_MODE_SUPPORT_USE_DPM_DRAM_BW`), constants (`DML2_MAX_PLANES`, `DML_MAX_CLK_TABLE_SIZE`, `DML_MAX_COMPRESSION_RATIO`, `__DML2_CALCS_MAX_VRATIO_PRE__`, `__DML2_CALCS_MAX_VRATIO_PRE_OTO__`, `__DML2_CALCS_MAX_VRATIO_PRE_EQU__`), and shared structures declared outside the chunk.

## Risks And Edge Cases

- The line range starts mid-`CalculatePrefetchSchedule`, so local variables such as `dcc_mrq_enable`, `Lo`, `vm_bytes`, `tdlut_row_bytes`, and the scratch pointer setup are established in the previous chunk.
- Several divisions assume nonzero timing, bandwidth, and geometry values: `LineTime`, pixel clock, `HTotal`, DCFCLK, SOCCLK, UCLK, FabricClock, available bandwidths, swath widths, bytes per pixel, and row heights. Some branches guard zero bandwidths, but many mode-support formulas rely on upstream validation.
- `find_max_impact_plane` asserts when no other plane is found, then falls back to `this_plane_idx` for `max_idx <= 0`. With plane 0 being the maximum other plane, the `<= 0` condition treats it as invalid and falls back to the current plane, which is surprising and should be cross-checked with intended global prefetch behavior.
- `CalculateFlipSchedule` uses bitwise `&` in boolean tests such as `dcc_mrq_enable & GPUVMEnable`; this works for bool-like inputs but differs from short-circuit `&&`.
- The OTO/EQU prefetch path enforces register-style limits (`dst_y_prefetch < 64`, VM lines `< 32`, row lines `< 16`) after several floating-point roundings. Boundary values near quarter-line increments can flip support decisions.
- `dml_core_ms_prefetch_check` can run the prefetch loop twice when global prefetch impact is enabled; stale per-plane arrays are explicitly reset only for some fields, so cross-iteration state relies on the called helpers overwriting all outputs.
- Several support flags are initialized inside loops or conditionally. For example `DSCSlicesODMModeSupported` is set to true inside the per-plane loop before checks, so a later plane could overwrite a prior failure if not guarded elsewhere.
- `dml_core_mode_support` copies `out_evaluation_info` only on success in the wrapper. Callers expecting failure diagnostics must inspect `mode_lib->ms.support` rather than the output pointer after a failed call.
- There is a visible assignment typo-like pattern in surface setup: `ViewportXStartC` is assigned from `composition.viewport.plane1.y_start` rather than `x_start`. This may be intentional due to rotation conventions, but it is suspicious within this chunk.
- `uclk_khz_to_dram_bw_mbps` with alternate conversion leaves `bw_mbps` at zero if no table entry satisfies `min_uclk_khz >= uclk_khz`, then asserts. Production behavior depends on assertion handling and table sentinel correctness.

## Unresolved Cross-Chunk References

- The beginning of `CalculatePrefetchSchedule` before line 5281 defines its parameters, scratch locals, early dynamic metadata calculations, `TSetup`, `TCalc`, scaler delays, `Tvm_trips`, `Tr0_trips`, `dcc_mrq_enable`, and `Lo` prerequisites.
- The structures used throughout this chunk (`dml2_core_internal_display_mode_lib`, `dml2_core_internal_mode_support`, `dml2_core_calcs_mode_support_locals`, all parameter structs) are declared outside this source range.
- `CalculatePixelDeliveryTimes` begins at the end of the range but its body is outside this chunk, so later mode-programming use of `VRatioPrefetchY/C`, swath widths, and urgent burst outputs is unresolved here.
- The final user-facing consumers of `mode_lib->ms.support`, watermarks, mcache data, DLG/RQ registers, and mode-programming state are outside this range.
- Compile-time behavior for `DML_GLOBAL_PREFETCH_CHECK`, `DML_MODE_SUPPORT_USE_DPM_DRAM_BW`, and `__DML_VBA_DEBUG__` depends on build configuration outside the chunk.


### chunk_3aa69e53188f_0003 lines 9676-13402

# Chunk Research: chunk_3aa69e53188f_0003

Source path: `sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_core/dml2_core_dcn4_calcs.c`
Line range: 9676-13402

## Scope

This chunk covers the tail of `CalculatePixelDeliveryTimes`, all of the local timing helpers that feed DLG/TTU programming, the large `dml_core_mode_programming` mode-programming pipeline, and the exported getter layer at the end of the file. The central state object is `mode_lib->mp`, a `struct dml2_core_internal_mode_program`, which is zeroed and rebuilt by mode programming and then consumed by the watermarks, pipe register, stream programming, FAMS2, mcache/MALL, support-info, and informative getters.

## APIs and Entry Points

- `dml2_core_calcs_mode_programming_ex(...)` is the public wrapper for `dml_core_mode_programming(...)`. It takes `struct dml2_core_calcs_mode_programming_ex`, runs the full programming pass, logs the boolean result, and returns `mode_lib->mp.PrefetchAndImmediateFlipSupported`.
- `dml2_core_calcs_get_dpte_row_height(...)` is a utility API that derives block sizes with `CalculateBytePerPixelAndBlockSizes`, seeds `mode_lib->scratch.calculate_vm_and_row_bytes_params`, calls `CalculateVMAndRowBytes`, and returns only the requested DPTE row height.
- `dml2_core_calcs_cursor_dlg_reg(...)` fills cursor DLG register fields, mainly `dst_x_offset`, fixed QoS levels, and ramp controls.
- `dml2_core_calcs_get_watermarks(...)`, `dml2_core_calcs_get_arb_params(...)`, and `dml2_core_calcs_get_pipe_regs(...)` expose DCHUBBUB watermark, ARB, RQ, DLG, TTU, and DET register programming derived from `mode_lib->mp`.
- `dml2_core_calcs_get_global_sync_programming(...)` and `dml2_core_calcs_get_stream_programming(...)` export vready/vstartup/vupdate/pstate-keepout programming for a pipe.
- `dml2_core_calcs_get_global_fams2_programming(...)` and `dml2_core_calcs_get_stream_fams2_programming(...)` translate core/meta state into DMUB FAMS2 global and per-stream command structures.
- `dml2_core_calcs_get_mcache_allocation(...)`, `dml2_core_calcs_get_mall_allocation(...)`, `dml2_core_calcs_get_plane_support_info(...)`, `dml2_core_calcs_get_stream_support_info(...)`, and `dml2_core_calcs_get_informative(...)` expose computed allocation, support, and diagnostic data.

Internal helpers introduced or completed in this chunk are `CalculateMetaAndPTETimes`, `CalculateVMGroupAndRequestTimes`, `CalculateStutterEfficiency`, `is_dual_plane`, `dml_get_plane_idx`, `rq_dlg_get_wm_regs`, `log_and_substract_if_non_zero`, `rq_dlg_get_rq_reg`, `rq_dlg_get_dlg_reg`, and `rq_dlg_get_arb_params`.

## Control Flow

- Lines 9676-9769 complete `CalculatePixelDeliveryTimes`. For each active surface it calculates luma/chroma line delivery times in active and prefetch phases. If vertical ratio is `<= 1`, timing is based on swath width, DPP count, horizontal ratio, and pixel clock; otherwise it is based on scaler throughput and DPPCLK. A second loop converts line times into request times by dividing by requests-per-swath.
- Lines 9771-9967 calculate metadata, PTE, and TDLUT group timing. The helper first derives nominal destination lines per PTE/meta row, then calculates meta chunk timing only when DCC and MRQ are enabled, then calculates PTE group timing only when GPUVM is enabled.
- Lines 9969-10111 calculate VM group/request delivery timing for vblank and flip. It counts lower-level VM groups and requests from DPDE0 bytes, DCC meta PTE bytes, and optional TDLUT PTE bytes, then divides destination-line budgets by those counts and halves times for more than two GPUVM page-table levels.
- Lines 10113-10400 calculate stutter and Z8 stutter efficiency. It aggregates compressed and zero-size bandwidth, estimates effective compressed-buffer capacity, picks the critical non-phantom surface by smallest DET buffering time, computes stutter burst time, suppresses stutter efficiency when writeback is active, adjusts with vblank only when timings are synchronized/single-OTG, and sets `DCHUBBUB_ARB_CSTATE_MAX_CAP_MODE`.
- Lines 10402-12076 implement `dml_core_mode_programming`. The pipeline initializes scratch and `mode_lib->mp`, maps pipes to planes, imports clocks from `programming`, resolves ODM/DPP/DSC state, computes byte/block/swath/DET configuration, computes MALL and VM row/swath attributes, computes mcache and bandwidth availability, computes TDLUT and latency terms, evaluates prefetch schedule, evaluates urgent and flip bandwidth, and only when prefetch/flip support succeeds performs DCC configuration, watermarks, delivery times, VM/meta/PTE timings, vstartup adjustments, writeback bandwidth, stutter efficiency, and final DCFCLK deep sleep hysteresis.
- Lines 12078-13402 are mostly accessors/converters from internal calculation state to externally consumed programming or informative structures. They do not recompute mode support except for `dml2_core_calcs_get_dpte_row_height`; they expect `mode_lib->mp` and `mode_lib->ms` to have already been populated by earlier support/programming passes.

## State and Data Dependencies

- `dml_core_mode_programming` consumes `in_display_cfg`, `min_clk_table`, `cfg_support_info`, and `programming`, and mutates `mode_lib->scratch` and `mode_lib->mp`.
- It depends heavily on helpers defined earlier in the file: swath/DET, byte/block, DCC, DSC, MALL, VM-row, mcache, bandwidth, urgent latency, prefetch, flip, watermark, pstate keepout, and QoS conversion helpers.
- Major input structures are `struct dml2_display_cfg`, `struct core_display_cfg_support_info`, `struct dml2_mcg_min_clock_table`, `struct dml2_core_internal_display_mode_lib`, and `struct dml2_display_cfg_programming`.
- Major output state arrays in `mode_lib->mp` include clocks, ODM mode, DPP count, swath dimensions, DET allocation, request sizes, VM/PTE/meta row sizes, prefetch schedule, urgent burst factors, bandwidth requirements/availability, watermarks, DCC programming, stutter efficiency, delivery times, vstartup/vupdate/vready timing, mcache/MALL allocations, and ARB/DLG/RQ register source values.
- Getter functions depend on generated static `dml_get_*` accessors defined earlier through macros, plus `mode_lib->mp.pipe_plane` for pipe-to-plane translation.

## Dependencies

- Math and utility dependencies include `math_ceil2`, `math_floor2`, `math_min2`, `math_max2`, `math_max3`, `math_pow`, `math_log2_approx`, `memset`, and `DML_ASSERT`.
- Display-format and topology dependencies include `dml_is_vertical_rotation`, `dml_is_phantom_pipe`, `dml_get_num_active_pipes`, `dml_calc_pipe_plane_mapping`, `dml_is_420`, `is_dual_plane`, source format enums, swizzle mode enums, ODM mode enums, pstate method enums, and FAMS2 DMUB structures.
- Hardware-programming dependencies include DCHUB reference clock selection, DLG fixed-point register scaling, DCHUBBUB watermark fields, RQ chunk/group size encodings, DET segment sizing, ARB outstanding request/rate-limit settings, and FAMS2 stream/global command formats.
- Compile-time debug paths are guarded by `__DML_VBA_DEBUG__`; best-case Z8 stutter recomputation is guarded by `__DML_VBA_ALLOW_DELTA__`.

## Risks and Edge Cases

- `CalculatePixelDeliveryTimes` divides by `pixel_clock_mhz`, horizontal ratios, scaler throughputs, `Dppclk`, and request-per-swath arrays without local zero checks. The caller relies on prior support validation and assertions.
- `CalculateMetaAndPTETimes` computes meta chunk thresholds as unsigned arithmetic. If `2 * min_meta_chunk_width` is smaller than a meta request dimension, the threshold underflows and can change chunk-count decisions.
- `CalculateVMGroupAndRequestTimes` declares `num_group_per_lower_vm_stage` and `num_req_per_lower_vm_stage` outside the surface loop and accumulates them across planes before writing per-plane outputs. That may be intentional global VM sharing, but it is a cross-plane coupling that should be verified against the DML formula. In the same helper, chroma DPDE0 request accounting adds `dpde0_bytes_per_frame_ub_c[k]` without `/ 64`, unlike luma, and the TDLUT group `math_ceil2(tdlut_pte_bytes_per_frame[k] / vm_group_bytes[k], 1)` performs integer division before the ceil.
- `CalculateStutterEfficiency` assumes nonzero total compressed/data bandwidth. All-phantom or zero-bandwidth configurations would risk divide-by-zero. It also indexes `stream_descriptors[k]` while checking writeback inside a loop over planes, although most surrounding code uses each plane's `stream_index`.
- Several chroma start-x assignments appear to use `plane1.y_start` where an x coordinate is expected in the mode-programming setup for VM row/mcache parameters. This may be a copy/paste typo unless the struct has unusual semantics.
- `dml_core_mode_programming` mutates shared scratch parameter structs without always clearing every field immediately before reuse. Most fields are assigned explicitly, but stale fields are a risk when helper structs evolve.
- `rq_dlg_get_rq_reg` divides `stored_swath_l_bytes / stored_swath_c_bytes` for dual-plane DET split selection. Dual-plane formats normally have chroma bytes, but the helper does not guard zero stored chroma size locally.
- `rq_dlg_get_dlg_reg` clamps some register-sized fields but asserts others. In production builds where assertions are disabled, out-of-range values may pass through for fields that are only asserted. Also, the clamp warning paths for `dst_y_per_pte_row_nom_*` update local variables after assigning register fields, so the register field itself may not be clamped as intended.
- `dml2_core_calcs_get_stream_support_info` comments say phantom vblank is the max of phantom requirement and main vblank, but the code caps it to `main_v_blank_lines`, effectively taking a minimum when the phantom requirement is larger.
- `dml2_core_calcs_get_informative` derives per-plane `PrefetchMode[k]` from `out->display_config.plane_descriptors->overrides` without indexing by `k`, so every plane appears to use plane 0's reserved-vblank override.

## Unresolved Cross-Chunk References

- The start of `CalculatePixelDeliveryTimes` is before line 9676, so the full function signature and first inputs are only partially visible in this chunk.
- Most calculation helpers called by `dml_core_mode_programming` are defined earlier in the same source file and need earlier chunks for formula-level validation.
- The definitions of `struct dml2_core_internal_mode_program`, scratch locals, parameter structs, and exported register/programming structs are in headers outside this chunk.
- The mode-support pass that populates `mode_lib->ms` is outside this range, but the informative and support getters read both `mode_lib->ms` and `mode_lib->mp`.
- The callers that decide ordering between support calculation, mode programming, and getter invocation are outside this chunk.
- Hardware register field widths, FAMS2 command semantics, and the intended global-vs-per-plane VM group accounting require external programming guides or adjacent DML implementations for confirmation.

