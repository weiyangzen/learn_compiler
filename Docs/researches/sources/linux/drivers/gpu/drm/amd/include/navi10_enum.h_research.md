# Research: sources/linux/drivers/gpu/drm/amd/include/navi10_enum.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_01b98976f52f_0001: lines 1-8446
- chunk_7977d1812d44_0002: lines 8447-14865
- chunk_2135bd09bcbd_0003: lines 14866-20401
- chunk_e8a0338aed7b_0004: lines 20402-22764

## Synthesized Findings

### chunk_01b98976f52f_0001 lines 1-8446

# Chunk Research: chunk_01b98976f52f_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/navi10_enum.h`
Line range: 1-8446

## Scope

This chunk is the opening portion of AMD's generated Navi10 enum header. It contains the file copyright/license block, the outer `_navi10_ENUM_HEADER` include guard, a non-driver-build OpenGL blend-name compatibility block, and the first 780 `typedef enum` declarations through the first line of `DCIO_DIO_OTG_EXT_VSYNC_MUX`.

The content is declaration-only. It defines symbolic constants for hardware register field values used by the AMD GPU/display driver stack; it does not define functions, structs, storage, or executable logic.

## APIs and Constants

- Header-level API:
  - `_navi10_ENUM_HEADER` protects the whole header from multiple inclusion.
  - When `_DRIVER_BUILD` is not defined and `GL_ZERO` is not defined, lines 24-42 define `GL__*` aliases such as `GL__ZERO`, `GL__ONE`, `GL__SRC_ALPHA`, and `GL__ONE_MINUS_CONSTANT_ALPHA` to corresponding `BLEND_*` symbols.
  - `ENUMS_GDS_PERFCOUNT_SELECT_H` protects the first `GDS_PERFCOUNT_SELECT` enum independently from the rest of the file.

- Performance and chip-level enums:
  - `GDS_PERFCOUNT_SELECT` enumerates GDS/GWS performance counter select values across shader engines/shader arrays and GDS operation categories.
  - Early "Chip Enums" include request/fault/cache/memory policy values: `GATCL1RequestType`, `UTCL1RequestType`, `UTCL1FaultType`, `UTCL0RequestType`, `UTCL0FaultType`, `VMEMCMD_RETURN_ORDER`, `GL0V_CACHE_POLICIES`, `GL1_CACHE_POLICIES`, `GL1_CACHE_STORE_POLICIES`, `TCC_CACHE_POLICIES`, `TCC_MTYPE`, `GL2_CACHE_POLICIES`, `MTYPE`, `RMI_CID`, `WritePolicy`, `ReadPolicy`, `PERFMON_COUNTER_MODE`, and `PERFMON_SPM_MODE`.
  - Surface and memory-layout enums include `SurfaceTiling`, `SurfaceArray`, `ColorArray`, `DepthArray`, `Hdp_SurfaceEndian`, and several DSM error-injection controls.

- Display/color pipeline enums:
  - `CNVC_CFG` and `CNVC_CUR` define converter enable/bypass/pending states, denorm/truncate, pixel expansion, cursor mode, and `SURFACE_PIXEL_FORMAT`.
  - `DSCL`, `CM`, `DPP_TOP`, `DC_PERFMON`, `HUBP`, `HUBPREQ`, `HUBPRET`, `CURSOR`, `HUBPXFC`, `XFC`, and `XFCP` sections define scaler, color-management LUT/CSC/gamut, display pipe CRC, display perf counter, hub pipe, flip, detile/crossbar, cursor, metadata, and XFC controls.
  - `MPC_CFG`, `MPC_OCSC`, `MPCC`, `MPCC_OGAM`, `DPG`, `FMT`, `OPP_PIPE`, `OPP_PIPE_CRC`, and `OPP_TOP` define multi-plane composition, output color space conversion, alpha/blending, output gamma RAM selection, pattern generation, formatter dithering/clamping/power, and output pipe CRC/clock controls.

- Timing, display output, and IO enums:
  - The `OTG` section is large and covers timing-generator start/disable points, vertical-total controls, trigger A/B source and polarity selection, force-count modes, flow control, stereo/interlace/field indications, snapshot/update locks, DRR, external timing sync, static screen, 3D structure, sync polarity, repetition count, master/update-lock selection, trigger edge/frequency detection, pipe abort, and GSL master mode.
  - `DMCUB`, `RBBMIF`, `IHC`, `DMU_MISC`, and `DCCG` sections define display microcontroller timers/interrupts, invalid-register access type, GPU timer read positions, clock-gating/clock-source selectors, DTO selectors, FIFO/reset status, and vsync counter controls.
  - `HPD`, `DP`, `DIG`, `DP_AUX`, `DOUT_I2C`, `DIO_MISC`, and the beginning of `DCIO` define hotplug interrupt controls, DisplayPort link/video/PHY/secondary-packet/FEC/DSC controls, HDMI/TMDS/DIG/AFMT controls, AUX physical/protocol controls, DDC/I2C arbitration/transaction controls, DIO memory/power/reset/mux controls, and DCIO generic clock/output/backlight/GSL controls.

## Control Flow

There is no runtime control flow. The only compile-time branching is preprocessor gating:

- The whole header is conditionally included by `_navi10_ENUM_HEADER`.
- `GL__*` aliases are only emitted outside `_DRIVER_BUILD` and when `GL_ZERO` is absent.
- `GDS_PERFCOUNT_SELECT` has its own local include guard.

All other declarations are unconditional within the outer header guard. Consumers select behavior by writing these numeric enum values into register bitfields elsewhere in the driver.

## State and Data Model

The chunk creates C enum types and global enumerator names in the translation unit namespace. The state modeled is hardware state, not software-owned memory:

- Boolean enable/disable, assert/deassert, clear/ack/mask, pending/done, and polarity states.
- Multi-choice selectors for clock sources, timing sources, trigger sources, pipe selection, pixel/component encodings, CRC sources, memory power states, tiling/swizzle modes, and cache policies.
- Hardware counter/performance monitor modes and event selectors.
- Display pipeline state for surfaces, flips, color conversion, scaling, composition, timing, link training, HDMI/TMDS/DP packet generation, AUX, I2C/DDC, backlight PWM, and genlock/swaplock.

Numeric assignments are explicit and must be treated as ABI/hardware contract values. Several enums contain gaps, reserved values, duplicate semantic labels, or hardware-specific spellings; those are part of the register contract rather than ordinary C-domain modeling.

## Dependencies

- The `GL__*` alias block depends on `BLEND_ZERO`, `BLEND_ONE`, `BLEND_SRC_COLOR`, `BLEND_ONE_MINUS_SRC_COLOR`, `BLEND_DST_COLOR`, `BLEND_ONE_MINUS_DST_COLOR`, `BLEND_SRC_ALPHA`, `BLEND_ONE_MINUS_SRC_ALPHA`, `BLEND_DST_ALPHA`, `BLEND_ONE_MINUS_DST_ALPHA`, `BLEND_SRC_ALPHA_SATURATE`, `BLEND_CONSTANT_COLOR`, `BLEND_ONE_MINUS_CONSTANT_COLOR`, `BLEND_CONSTANT_ALPHA`, and `BLEND_ONE_MINUS_CONSTANT_ALPHA` being defined by another header whenever the alias block is active.
- The enum values are intended to match Navi10 hardware register specifications and are likely consumed together with generated register offset/mask headers in the same AMDGPU include tree.
- The chunk itself includes no headers and declares no external symbols; dependency direction is primarily outward from other driver code to these enum names.

## Risks

- Global enumerator names are not namespaced beyond their spelling. Generic names such as `ENABLE`, `UNSIGNED`, `SIGNED`, `INT_MASK`, `ARRAY_MODE`, `MTYPE`, `NUM_BANKS`, and `PIPE_CONFIG` can collide with other headers if include ordering or guard coverage changes.
- Because every value is an explicit hardware encoding, changing names, numeric assignments, or reserved entries can silently program incorrect register values.
- The `GL__*` alias block can fail compilation if enabled without the expected `BLEND_*` definitions.
- The chunk boundary splits a declaration: line 8446 contains only `typedef enum DCIO_DIO_OTG_EXT_VSYNC_MUX {`. Parsing or summarizing this chunk in isolation as complete C would be invalid unless the next chunk supplies the enumerators and closing typedef.
- Generated spelling oddities appear in visible APIs, for example `ONE_SHADER_ENGIN`, `ONE_SHADER_ENGINS`, `SURFACE_INUSE_RAED_NO_LATCH`, and `OPP_PIPE_DIGTIAL_BYPASS_CONTROL`. These should not be "fixed" locally without checking all generated users.

## Unresolved Cross-Chunk References

- `DCIO_DIO_OTG_EXT_VSYNC_MUX` begins at line 8446 but its values and closing `} DCIO_DIO_OTG_EXT_VSYNC_MUX;` are outside this chunk.
- The outer `_navi10_ENUM_HEADER` guard is opened in this chunk and closes later in the file.
- Additional `DCIO` enums following external vsync mux, and all later ASIC block enum sections, are outside this chunk and may share naming patterns or semantic families with declarations reported here.
- The actual use sites for these enum values are not in this header chunk; validation requires cross-referencing AMDGPU register programming code and generated register field definitions.


### chunk_7977d1812d44_0002 lines 8447-14865

# Chunk Research: chunk_7977d1812d44_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/navi10_enum.h`
Line range: 8447-14865

## Scope

This chunk is a generated Navi10 hardware enumeration slice. It contains symbolic numeric values for display I/O, Azalia audio, display compression/writeback/link blocks, graphics pipeline blocks, caches, shader units, and performance-counter selectors.

The range is data-only C header content. It has no functions, structs, inline helpers, or executable statements. The requested range starts inside the body of `DCIO_DIO_OTG_EXT_VSYNC_MUX` and ends inside the body of `GL1C_PERF_SEL`, so it is not a syntactically complete standalone header fragment.

Visible section headers in this chunk cover `DCIO_CHIP`, `AZCONTROLLER`, `AZENDPOINT`, `AZF0CONTROLLER`, `AZF0ROOT`, `AZINPUTENDPOINT`, `AZROOT`, `AZF0STREAM`, `AZSTREAM`, `AZF0ENDPOINT`, `AZF0INPUTENDPOINT`, `DSCC`, `DSCCIF`, `DSC_TOP`, `CNV`, `WBSCL`, `DPCSRX`, `DPCSTX`, `RDPCSTX`, `CB`, `TC`, `GL2`, `SPI`, `SQ`, `COMP`, `GE`, `GB`, and `GLX`.

## APIs And Data Defined

- The public API surface is a large set of `typedef enum` types and `#define` constants consumed by AMDGPU code as hardware register-field values.
- The visible range contains 427 `typedef enum` declarations that begin in this range, 85 `#define` constants, and one enum body that began before the range (`DCIO_DIO_OTG_EXT_VSYNC_MUX`).
- Early DCIO values cover external VSYNC muxing/masking, soft-reset fields, PHY lane selection, DPCS interrupt type/mask, GPU timer read selection, impedance-calibration delay, and UNIPHY impedance-calibration source selection.
- `DCIO_CHIP` enums describe HPD sampling, DDC/DP and I2C/AUX pad modes, polarity inversion, GPIO masks/drives/enables, multi-bit mask constants, reference-clock source selection, DVO reference options, SPDIF test/output mode, AUX/I2C slew and receiver tuning, and AUX/I2C power/comparator receiver selection.
- Azalia/HDA controller and endpoint enums define controller register enable/status bits, global capabilities/control/status, stream synchronization flags for streams 0-15, CORB/RIRB reset/size/interrupt bits, immediate-command status, DMA position buffer enable, codec converter format fields, digital converter bits, pin widget control, unsolicited response enable, multichannel mute/enable flags, descriptor format fields, codec reset, latency counter, output stream descriptor status/control fields, and codec/widget capability flags.
- `DSCC`, `DSCCIF`, and `DSC_TOP` enums describe DSC reset/version, line-buffer depth, bits per component, enable and memory-power controls, input pixel format, clock gating, and test clock muxing.
- `CNV` and `WBSCL` enums describe display writeback enable/clock/memory-power state, output bpc, frame capture rate/enable, cropping, interlacing, stereo mode/polarity/split, update lock/pending state, CSC bypass, test CRC control, scaler coefficient RAM indexing, phase/filter/tap selection, overflow/conflict interrupt types, backpressure counting, and outside-pixel handling.
- DPCS/RDPCS enums describe RX/TX clock selection, DVI link mode, resets, FIFO lane enables, clock gates, interrupt masks, memory power state, PHY reference/rate/width/termination controls, DP TX power state, detect-RX result, clock divider values, and test clock selection.
- `CB`, `TC`, `GL2`, `SPI`, `SQ`, `GE`, `GB`, and `GLX` sections define graphics pipeline and performance selector values: color-buffer modes/blends/masks/formats/perf selectors, texture/cache operation masks and opcodes, SPI shader/fog/point-sprite/perf selections, SQ texture/resource formats, SQ wave/perf/debug/thread-trace/watch/scheduler controls, shader exception and wait-count macros, GE primitive/topology/tessellation/stage/draw and perf selectors, GB EDC mode, and GLX cache/arbiter perf selectors.
- The macro constants in the SQ and COMP areas define register-index windows, wave register-bank offsets/sizes, graphics decoder ranges, dispatcher constants, maximum SGPR/VGPR program values, exception encodings, privileged instruction IDs, `s_waitcnt` immediate bit layouts, EDC FUE source identifiers, and COMP data/control field widths.

## Control Flow

There is no runtime control flow in this chunk. It defines symbolic constants that are substituted at compile time into later register programming, packet construction, debug, and performance-counter selection code.

The typical consuming flow is:

1. AMDGPU source files include `navi10_enum.h` along with matching Navi10 register offset and shift/mask headers.
2. Driver code writes a register field, builds a packet, selects a performance counter, or decodes hardware state using one of these enum constants.
3. The numeric value is passed through register-field macros or command/register programming helpers to the GPU.
4. Hardware interprets the encoded value as a mode, status, reset bit, selector, format, topology, cache operation, shader debug setting, or perf-count source.

This chunk therefore affects control flow indirectly. A wrong enum value can select a different hardware path, route interrupts differently, reset or power-gate the wrong sub-block, encode an unsupported audio/display format, or gather the wrong performance counter.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Consumers use the constants to mutate GPU hardware state through MMIO writes, command packets, stream descriptors, audio codec verbs, display writeback/scaler controls, and shader/graphics pipeline setup.
- Display-related state affected by consumers includes DCIO pad behavior, VSYNC routing, DPCS/RDPCS clock/reset/PHY state, DSC enable/memory-power state, CNV writeback capture state, and WBSCL coefficient/filter/control state.
- Audio state affected by consumers includes Azalia global controller reset/flush/unsolicited-response state, CORB/RIRB DMA ring state, stream run/reset/interrupt/status bits, converter sample format, pin widget controls, mute flags, codec reset, and endpoint capability reporting.
- Graphics state affected by consumers includes primitive type, index type, draw source, tessellation mode, shader stage enablement, color-buffer format/blend/mask behavior, texture/cache request modes, shader resource format interpretation, shader exception/debug/thread-trace state, and perf-counter mux selections.
- Several enums intentionally encode reserved values. Consumers must preserve those values when matching hardware encodings, but should not assume reserved values are valid operational choices.

## Dependencies

- `navi10_enum.h` is included by multiple AMDGPU components, including `amdgpu/gfx_v10_0.c`, `amdgpu/gfx_v11_0.c`, `amdgpu/gmc_v10_0.c`, `amdgpu/gmc_v11_0.c`, `amdgpu/mmhub_*`, `amdgpu/gfxhub_*`, `amdgpu/athub_v3_0.c`, and `amdkfd/kfd_device_queue_manager_v10.c`.
- Register access depends on matching Navi10 generated headers such as offset and shift/mask headers. This chunk supplies encoded field values, not register addresses or bit positions.
- Display and audio meanings depend on the generated DCIO/Azalia/DCN register definitions and the code paths that program those registers.
- Graphics meanings depend on GFX10/Navi10 command processor, shader, cache, texture, color-buffer, geometry, and performance-counter register definitions.
- The numeric values are an ASIC contract. The authoritative source is the generated hardware register database used to produce this header, not local naming conventions.

## Risks And Invariants

- Exact numeric fidelity is the main invariant. Changing a constant can compile cleanly while programming a different hardware mode or selecting the wrong counter.
- Names are also API. Driver code may refer to these symbols directly; renaming a constant or typedef breaks compilation even if the value is unchanged.
- The range begins and ends inside enum definitions. Chunk-local parsers must account for `DCIO_DIO_OTG_EXT_VSYNC_MUX` starting before line 8447 and `GL1C_PERF_SEL` continuing after line 14865.
- Reserved constants are deliberate hardware encodings. Cleanup that removes or renumbers `_RESERVED` values would corrupt enum-to-field mapping.
- Several domains use similar value patterns, such as enable/disable, reset assert/deassert, interrupt mask enable/disable, stream format fields, and perf selectors. Similar names across domains are not interchangeable.
- Some generated names contain apparent typos or legacy spellings, for example `STEAM` in stream synchronization names and `MASIK` in `DCIOCHIP_MASIK_5BIT_*`. These should be treated as stable generated API unless the whole tree is updated consistently.
- Large performance selector enums such as `CBPerfSel`, `SPI_PERFCNT_SEL`, `SQ_PERF_SEL`, and `GE_PERFCOUNT_SELECT` are especially sensitive to insertion/removal because consumers and hardware expect fixed selector numbers.
- The non-enum SQ macros encode bit layouts, register windows, and sentinel instruction IDs. Treating them as arbitrary constants rather than packed hardware encodings can produce bad debug, trap, or wait-count behavior.

## Unresolved Cross-Chunk References

- Lines before 8447 contain the `typedef enum DCIO_DIO_OTG_EXT_VSYNC_MUX {` declaration and earlier DCIO enum sections needed for a complete syntactic view of the first visible enum.
- Lines after 14865 contain the remaining `GL1C_PERF_SEL` values, the closing `} GL1C_PERF_SEL;`, the following `GL1CG_PERF_SEL`, later `TP` and subsequent enum sections, and the file's final include-guard close.
- The matching register offset and shift/mask headers are outside this chunk, so the exact register fields that consume each enum cannot be resolved from this slice alone.
- The generated source database for Navi10 enum values is not visible, so the reason for reserved holes, duplicated patterns, and legacy spellings cannot be verified locally.
- Actual runtime call paths that program these values are in AMDGPU display, audio, GFX, GMC/MMHUB/GFXHUB, KFD, and performance-counter code outside this chunk.


### chunk_2135bd09bcbd_0003 lines 14866-20401

# Chunk Research: chunk_2135bd09bcbd_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/navi10_enum.h`
Line range: 14866-20401

## Scope

This chunk is a generated-style Navi10 AMDGPU register/header segment. It contains no executable functions, structs with mutable storage, or inline control logic. Its public surface is a large set of C `typedef enum` definitions plus a small group of `#define` constants. These symbols encode numeric values that other AMDGPU register programming, packet construction, performance counter, cache, tiling, texture, rasterization, depth/stencil, SDMA, and address-library code can place into hardware register fields or compare against decoded hardware state.

The first visible line is the tail of the previous `GL1C_PERF_SEL` enum, followed by a complete `GL1CG_PERF_SEL`. The requested range ends inside `ColorTransform`; only `DCC_CT_AUTO` and `DCC_CT_NONE` are visible in this chunk, with the rest of that enum in the next chunk.

## API Surface

### GL1/TP/TCP and GL2 Counter Selectors

- `GL1CG_PERF_SEL` defines GL1CG clock/gate/starvation/request performance event selectors.
- `TA_TC_REQ_MODES` and `TA_TC_ADDR_MODES` define texture-address to texture-cache request and address mode encodings.
- `TA_PERFCOUNT_SEL` defines texture address unit counters for FIFO pressure, gradient/LOD/addresser/aligner/write-path activity, image/buffer/flat wavefront classes, mip/aniso sample buckets, stall sources, XNACK phases, and clock-gating signals.
- `TD_PERFCOUNT_SEL` defines texture data unit counters for sampler/nofilter activity, RAM reads, FIFO fullness, stalls, wavefront instruction categories, border-color behavior, scoreboard pressure, poison reporting, and formatter conditions.
- `TCP_PERFCOUNT_SELECT` defines TCP counters for TA/TD/TCR/UTCL0/GL1/TCC traffic, cache hit/miss/writeback/invalidate classes, tag conflicts, atomic/read/write request classes, and latency events.
- `TCP_CACHE_POLICIES`, `TCP_CACHE_STORE_POLICIES`, `TCP_WATCH_MODES`, `TCP_DSM_DATA_SEL`, `TCP_DSM_SINGLE_WRITE`, `TCP_DSM_INJECT_SEL`, and `TCP_OPCODE_TYPE` provide small register-field enums for TCP cache policy, watch mode, diagnostic data select/injection, and opcode classification.
- `GL2C_PERF_SEL` is a large GL2 cache/performance selector table covering request type, client channels, coherency/cache policy, hit/miss states, memory/EA/MC traffic, GCR operations, MDC events, CM channel requests, and several FIFO/stall/timeout states.
- `GL2A_PERF_SEL` defines GL2A request/return counters per GL2C slice, including high-priority/burst/stall/return-client and arbitration-collision events.

### GRBM and CP Selectors

- `GRBM_PERF_SEL` and `GRBM_SE0_PERF_SEL` through `GRBM_SE3_PERF_SEL` provide global and shader-engine-local busy/clean/activity selectors for major GPU blocks such as CP, CB, DB, PA, SC, SPI, SX, TA, TCP, UTCL, GL2CC, SDMA, and GL1CC.
- `CP_RING_ID`, `CP_PIPE_ID`, and `CP_ME_ID` encode command processor ring/pipe/micro-engine IDs `0..3`.
- `SPM_PERFMON_STATE`, `CP_PERFMON_STATE`, and `CP_PERFMON_ENABLE_MODE` define performance monitor state transitions and context-gated enable modes.
- `CPG_PERFCOUNT_SEL`, `CPF_PERFCOUNT_SEL`, and `CPC_PERFCOUNT_SEL` define graphics/compute command processor frontend, prefetch, and control performance selectors for parser/fetch stalls, GRBM credit pressure, UTCL/TCIU/GCRIU activity, instruction cache hits/misses, packet filters, RCIU/MIU waits, queue activity, and XACK/XNACK events.
- `CP_ALPHA_TAG_RAM_SEL`, `CPF_PERFCOUNTWINDOW_SEL`, and `CPG_PERFCOUNTWINDOW_SEL` select tag RAMs and perfcount windows.
- `CPF_LATENCY_STATS_SEL`, `CPG_LATENCY_STATS_SEL`, and `CPC_LATENCY_STATS_SEL` select max/min/last latency statistic sources for XACK, XNACK, read/write/atomic, and invalidation paths.
- `CP_DDID_CNTL_MODE`, `CP_DDID_CNTL_SIZE`, and `CP_DDID_CNTL_VMID_SEL` define small DDID control field values.
- Macro constants define semaphore response values (`SEM_ECC_ERROR`, `SEM_TRANS_ERROR`, `SEM_RESP_FAILED`, `SEM_RESP_PASSED`), IQ retry/interrupt types, VMID size, and register address ranges for config, user-config, persistent, and context spaces.

### SX, DB, TA, TVX, and PA/Raster Enums

- `SX_BLEND_OPT`, `SX_OPT_COMB_FCN`, and `SX_DOWNCONVERT_FORMAT` encode shader export/blend/downconvert options.
- `SX_PERFCOUNTER_VALS` defines SX/DB/PA-related counters for idle, request, position/color starvation/stall, per-DB and per-MRT blend-bypass/destination-read/discard/single/double-quad counters, index path counters, clock gates, and split mode.
- DB state enums include `ForceControl`, `ZSamplePosition`, `ZOrder`, `ZpassControl`, `ZModeForce`, `ZLimitSumm`, `CompareFrag`, `StencilOp`, `ConservativeZExport`, `DbPSLControl`, and `DbPRTFaultBehavior`. These map depth/stencil, z-ordering, summary, conservative export, page state logic, and PRT fault behavior fields to numeric register values.
- `PerfCounter_Vals` is a large DB performance selector table spanning SC/DB tile and quad traffic, DB/CB/SX interfaces, depth/stencil/z/plane caches, flush/decompress/summarize operations, pre-z/post-z passes, DFSM stalls/flushes, PRT sends, lquad formats, and context/EOP completions.
- `RingCounterControl`, `DbMemArbWatermarks`, `DFSMFlushEvents`, `PixelPipeCounterId`, `PixelPipeStride`, and `FullTileWaveBreak` provide supporting DB counter and flush/register-field values.
- TA texture and vertex enums define sampler/resource fields: `TEX_BORDER_COLOR_TYPE`, `TEX_BC_SWIZZLE`, `TEX_CHROMA_KEY`, `TEX_CLAMP`, `TEX_COORD_TYPE`, `TEX_DEPTH_COMPARE_FUNCTION`, `TEX_DIM`, `TEX_FORMAT_COMP`, `TEX_MAX_ANISO_RATIO`, `TEX_MIP_FILTER`, `TEX_REQUEST_SIZE`, `TEX_SAMPLER_TYPE`, `TEX_XY_FILTER`, `TEX_Z_FILTER`, `VTX_CLAMP`, `VTX_FETCH_TYPE`, `VTX_FORMAT_COMP_ALL`, and `VTX_MEM_REQUEST_SIZE`.
- TVX enums define combined texture/vertex data format and instruction fields: `TVX_DATA_FORMAT`, `TVX_DST_SEL`, `TVX_ENDIAN_SWAP`, `TVX_INST`, `TVX_NUM_FORMAT_ALL`, `TVX_SRC_SEL`, `TVX_SRF_MODE_ALL`, and `TVX_TYPE`.
- `PH_PERFCNT_SEL` is a very large PA/primitive-hub performance selector table. It is organized as repeated `PH_SCn` and `PH_SCn_PAm` groups for SC instances and PA FIFOs, with counters for arbitration, FIFO read/write/full/empty, event/EOP/FPOV/LPOV signals, dealloc reads, graphics-pipe transitions, and credits.
- `SU_PERFCNT_SEL` defines PA/SU/clip/primitive assembly performance selectors for PASX, clipping/culling, SU input/output primitive categories, state-machine idle/busy/stall states, per-SE primitive/filter/output counters, small-primitive cull buckets, UTC/TC fetch path stalls, index/position return paths, latency bins, UTCL1 events, and NGG/CSB-related events.
- `SC_PERFCNT_SEL` defines scan-converter/per-packer/PBB performance selectors for quad/tiling histograms, HiZ/detail/early-Z counts, packer row/split/control events, PA/SC/SPI/dealloc events, PBB binning and batch-break reasons, POPS/PK overlap, tile interface credit/send events, and backend busy/stall conditions.
- Raster configuration enums (`SePairXsel`, `SePairYsel`, `SePairMap`, `SeXsel`, `SeYsel`, `SeMap`, `ScXsel`, `ScYsel`, `ScMap`, `PkrXsel2`, `PkrXsel`, `PkrYsel`, `PkrMap`, `RbXsel`, `RbYsel`, `RbXsel2`, `RbMap`) encode low-width tile, shader-engine, scan-converter, packer, and render-backend mapping fields.
- `BinningMode`, `BinSizeExtend`, `BinMapMode`, `BinEventCntl`, `CovToShaderSel`, and `ScUncertaintyRegionMode` encode binning, coverage forwarding, and raster uncertainty register fields.

### RMI, PMM/GCR, UTCL1, SDMA, and ADDRLIB

- `RMIPerfSel` defines render-memory-interface counters for busy/clock/window signals, invalidations per VMID, UTCL1 translation and stall states, RB/RMI read/write request and return flows per CID/NACK, TC request/return/credit events, XNACK/PRT/skid/latency FIFO states, ready/return handshakes, and early write acknowledgements.
- `GCRPerfSel` defines global cache request counters for SDMA0/SDMA1/CPG/CPC/CPF clients, split by GL2/GL1 range and size classes, metadata, SQC, TCP, TLB shootdown, virtual/physical/all requests, outstanding clocks, and UTCL2 request/return/credit/filter events.
- `UTCL1PerfSel` defines first-level translation cache counters for requests, hits, misses, bypasses, page-size buckets, UTCL2 requests/outstanding accumulation, credit stalls, MH FIFO/CAM stalls, and range/non-range invalidation requests.
- `SDMA_PERF_SEL` defines SDMA performance selectors for cycle/idle/ring-buffer/IB state, MC read/write, semaphore/interrupt responses, packet count, copy engine path idles/full/stalls, context change, doorbell, invalidation acknowledgements, UTCL2 returns/free/send, L1/L2/MC/meta/TLBI/GCR paths, and tag delay counters.
- ADDRLIB-oriented enums define tiling and memory layout encodings: `NUM_PIPES_BC_ENUM`, `NUM_BANKS_BC_ENUM`, `SWIZZLE_TYPE_ENUM`, `TC_MICRO_TILE_MODE`, `SWIZZLE_MODE_ENUM`, `SurfaceEndian`, `ArrayMode`, `NumPipes`, `NumBanksConfig`, `PipeInterleaveSize`, `BankInterleaveSize`, `NumShaderEngines`, `NumRbPerShaderEngine`, `NumGPUs`, `NumMaxCompressedFragments`, `ShaderEngineTileSize`, `MultiGPUTileSize`, `RowSize`, and `NumLowerPipes`.
- `ColorTransform` begins at line 20399. Only `DCC_CT_AUTO = 0` and `DCC_CT_NONE = 1` are within this chunk.

## Control Flow

There is no runtime control flow in this chunk. The only ordering semantics are declaration order and explicit numeric assignments. Consumers include this header and use the integer constants directly in register bitfields, perf counter mux selectors, packet fields, or decode logic.

The practical control flow is external: driver code chooses one of these constants, packs it into a register or packet field, submits it to hardware, and hardware interprets the exact numeric value. Performance-monitor control enums such as `SPM_PERFMON_STATE` and `CP_PERFMON_STATE` name state transitions, but this chunk only defines the constants, not the transition logic.

## State and Data Model

This chunk has no mutable state. Its state model is a collection of stable symbolic names bound to fixed integer values. Important patterns:

- Most small register-field enums are dense ranges from zero.
- Large performance selector enums are dense or mostly dense hardware event mux tables, often grouped by block, client, shader engine, cache, FIFO, or interface.
- Some enums intentionally contain reserved or spare holes, such as `TA_PERF_SEL_RESERVED_*`, `TD_PERF_SEL_RESERVED_*`, `Spare_*`, `SC_RESERVED_*`, and missing numeric regions in SDMA or PA-related selectors. These preserve hardware encodings.
- Many names are globally visible C enumerators, not scoped C++ enum members. Generic names such as `STALL`, `OVERRUN`, `RAW`, `FORCE_OFF`, and `FORCE_ENABLE` can collide with other headers if included into broad translation units.
- Macro constants are untyped and globally visible, so their names and values participate in the preprocessor namespace.

## Dependencies and Integration

This chunk depends only on C enum and preprocessor syntax. It has no includes in the visible range and no local helper macros.

Downstream dependencies are implicit and hardware-facing:

- Register header files likely define bit masks/shifts that expect these exact values.
- AMDGPU command submission, performance counter setup, tracing/debug tooling, and register programming code can use these symbols to avoid magic numbers.
- ADDRLIB and surface-layout code can use the tiling/swizzle/addressing enums to encode or decode GPU memory layout metadata.
- Perf tooling must use selector values that match the target ASIC; using these Navi10 selectors on a different generation may produce wrong counters or invalid programming.

## Risks

- Numeric ABI risk: these constants are hardware encodings. Renumbering, reordering without explicit values, deleting reserved placeholders, or filling apparent gaps can silently program the wrong register value.
- Namespace risk: C enumerators are globally scoped. This chunk includes very generic symbols (`STALL`, `OVERRUN`, `RAW`, `FORCE_*`, `SIZE_*`) and many broad perf names, so future additions can collide with other included headers.
- Type-safety risk: C allows enum constants to be used as integers; the compiler will not prevent a `GL2C_PERF_SEL` value from being passed to a `TCP_PERFCOUNT_SELECT` field if both are ultimately packed as integers.
- Generated-file drift risk: the file appears generated from hardware databases. Manual edits may be overwritten or may diverge from register XML/header generation inputs.
- Partial-chunk risk: this report covers only lines 14866-20401. The previous `GL1C_PERF_SEL` enum begins before this chunk, and `ColorTransform` continues after this chunk. A merged per-file report must reconcile these boundaries.
- Width/range risk: large selectors such as `PH_PERFCNT_SEL`, `SU_PERFCNT_SEL`, `SC_PERFCNT_SEL`, and `PerfCounter_Vals` exceed 8-bit ranges. Consumers must pack them into fields wide enough for the largest value, not assume byte-sized selector fields.
- Documentation risk: many selector names expose hardware abbreviations without comments. Correct semantic interpretation depends on external AMD register documentation or generated source metadata.

## Unresolved Cross-Chunk References

- `GL1C_PERF_SEL` is already in progress before line 14866; only its final entries and closing brace are visible here. Its full API belongs to an earlier chunk.
- `ColorTransform` begins at line 20399 but is incomplete in the requested range. Lines after 20401 add remaining entries and close the enum.
- The surrounding header likely has include guards, generation provenance, and earlier/later enum families outside this chunk. Those details are needed to describe whole-file ownership and inclusion behavior.
- No call sites are visible in this header chunk. Mapping these enums to concrete registers, masks, and driver paths requires cross-referencing other Navi10 register headers and AMDGPU source files.


### chunk_e8a0338aed7b_0004 lines 20402-22764

# Chunk Research: chunk_e8a0338aed7b_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/navi10_enum.h`
Line range: 20402-22764

## Scope

This chunk is the closing portion of the generated Navi10 enum header. It starts in the middle of `ColorTransform`, at the `ABGR_TO_A_BG_G_RB` and `BGRA_TO_BG_G_RB_A` enumerators, then defines graphics/depth/color/surface format enums, tiling/addressing enums, buffer/image format enums, IH and SEM performance selector enums, SMUIO/UVD constants, and the final include-guard terminator for `_navi10_ENUM_HEADER`.

The range is data-only C header content. It contains no functions, structs, inline helpers, executable statements, or runtime branching. Within the requested lines there are 47 visible `typedef enum` starts, 1,994 visible enumerator assignments, and two `#define` constants.

## APIs And Data Defined

- The public API is a set of named enum types and integer constants used by AMDGPU/Navi10 register programming code. Consumers include several AMDGPU files that directly include `navi10_enum.h`, such as `gmc_v10_0.c`, `gfx_v10_0.c`, `gfxhub_v2_0.c`, `mmhub_v2_0.c`, and related later hub variants.
- The chunk begins with a partial `ColorTransform` tail at lines 20402-20404. The enum opener and `DCC_CT_AUTO`/`DCC_CT_NONE` values are outside this chunk.
- Depth/color/render state enums at lines 20410-20674 define values for compare functions, read width, depth/stencil/Z formats, CMASK clear/expanded modes, color export formats, render target formats, surface formats, FMASK number formats, and packed N-in-16 number formats.
- Tiling and surface-layout enums at lines 20680-20885 define tile type, display vs non-display micro-tiling order, micro-tile mode, tile split, sample split, pipe configuration, shader-engine enable, bank counts and dimensions, macro-tile aspect, pipe/bank/group/row tiling, bank-swap byte size, and sample-split byte size.
- Surface interpretation enums at lines 20891-20920 define numeric interpretation (`SurfaceNumber`), component swizzle order (`SurfaceSwap`), and rounding mode (`RoundMode`).
- `BUF_FMT` at lines 20926-21055 defines packed buffer data+numeric formats from invalid through scalar/vector integer, normalized, scaled, and float formats, then explicitly reserves values `0x4e` through `0x7f`.
- `IMG_FMT` at lines 21061-21492 is the large image-format counterpart. It includes base scalar/vector formats, packed formats, depth/stencil-like formats, compressed BC formats, FMASK encodings, multimedia formats, and a large reserved range through `IMG_FMT_RESERVED_511`.
- `BUF_DATA_FORMAT`, `IMG_DATA_FORMAT`, `BUF_NUM_FORMAT`, and `IMG_NUM_FORMAT` at lines 21498-21677 split the combined buffer/image format concepts into separate data-shape and numeric-interpretation enums. `IMG_DATA_FORMAT` includes BC compression, FMASK, multimedia, and reserved slots; `IMG_NUM_FORMAT` extends the buffer numeric set with SRGB and unsigned-biased variants.
- The IH section starts at line 21679. `IH_PERF_SEL` at lines 21687-22406 is a large interrupt-handler performance counter selector enum covering global idle/full/overflow/stall events, ring-buffer events for RB0/RB1/RB2, many SR-IOV VF-specific ring events, client interrupt valid/drop events, writeback/load pointer events, and related internal IH signals. Smaller IH enums define client type, ring id, VF ring-buffer selection policy, and legacy vs register-write interface mode.
- The SEM section at lines 22450-22634 defines `SEM_PERF_SEL`, a semaphore/performance selector enum for request signals, request waits, offload engine waits, poll waits, memory-controller read/write events, and ATC request/return/XNACK/invalidation events.
- The SMUIO section defines `ROM_SIGNATURE` as `0x0000aa55` at line 22644.
- The UVD_EFC section defines `EFC_SURFACE_PIXEL_FORMAT` at lines 22654-22729, covering RGB/BGR/ARGB/RGBA formats, YCrCb/CbCr formats, 10/12/16-bit MSB/LSB variants, planar 4:2:0, packed 4:2:2, fixed/float RGB variants, and monochrome formats.
- The UVD section defines `UVDFirmwareCommand` at lines 22739-22751, with command selectors for fence/trap, decoded/macroblock/IT/display addresses, end-of-decode, display pitch/tiling, and bitstream address/size.
- The I2C_4_ section defines `IP_USB_PD_REVISION_ID` as `0x00000000` at line 22761, followed by the closing `#endif` at line 22763.

## Control Flow

There is no chunk-local control flow. The enums are compile-time symbolic constants that later C code writes into hardware register fields, command packets, firmware messages, or performance-counter selector fields.

The typical consuming flow is:

1. An AMDGPU source file includes `navi10_enum.h` alongside Navi10 register offset and mask headers.
2. Driver initialization or runtime paths choose one of these symbolic constants based on ASIC setup, format selection, tiling mode, ring setup, performance counter configuration, interrupt handling mode, or media command construction.
3. The chosen enum value is shifted/masked into a register field, command word, firmware command buffer, or debug/performance selector.
4. Hardware interprets the numeric value according to the Navi10 register specification.

This means the chunk influences control flow indirectly. A wrong enum value can make a later branch appear correct in C while programming a different hardware format, surface layout, interrupt source, or performance counter event.

## State And Data Effects

- The chunk has no mutable state and performs no reads or writes by itself.
- Its constants are ABI-like data contracts between the driver and Navi10 hardware blocks.
- Graphics state affected by consumers includes depth/stencil compare behavior, Z/stencil storage format, render-target export packing, color buffer format, FMASK/CMASK handling, buffer and image view formats, numeric interpretation, swizzles, and rounding behavior.
- Memory-layout state affected by consumers includes tile type, micro-tiling mode, tile split, sample split, pipe configuration, bank geometry, macro-tile aspect, row tiling, bank swap, and sample split bytes.
- Interrupt-handler state affected by consumers includes IH client/ring classification, VF ring-buffer routing, interface mode, and performance monitor event selection for PF/VF ring-buffer conditions.
- Semaphore/performance-monitor state affected by consumers includes request/wait/offload/poll signals, MC read/write event selection, and ATC event selection.
- Media/firmware state affected by consumers includes EFC surface pixel format selection, UVD firmware command word interpretation, ROM signature matching, and USB-PD revision-id constant use.

## Dependencies

- The surrounding header context is required for syntactic completeness: the file-level include guard opens near the top of `navi10_enum.h`, and this chunk closes it at line 22763.
- The `ColorTransform` enum is not complete in this chunk; its `typedef enum ColorTransform {` opener and first two values are at lines 20399-20401.
- Register offsets and bit masks are defined in neighboring generated Navi10 headers, not here. These enum constants are meaningful when paired with `*_offset.h` and `*_sh_mask.h` definitions that identify the fields receiving these values.
- AMDGPU IP implementations include this header directly for Navi10-family programming, including graphics, GMC, GFXHUB, MMHUB, and ATHUB source files.
- Several enum families mirror concepts found in other generated AMD enum headers, such as `soc24_enum.h` and older `asic_reg/*/*_enum.h` files. Similar names do not prove cross-ASIC numeric compatibility; Navi10 values here remain the local contract.

## Risks And Invariants

- Numeric values are hardware contracts. Renumbering, sorting, or deleting apparently reserved entries can silently program the wrong register field value.
- Reserved enumerators are intentional placeholders. They preserve field-width coverage and documented holes; cleanup tools must not collapse them.
- The chunk starts mid-enum. Any per-chunk parser that expects every `}` to have a visible `typedef enum` opener will flag `ColorTransform` incorrectly unless it accounts for the previous chunk.
- `BUF_FMT` and `IMG_FMT` are similar but not interchangeable. `IMG_FMT` has a much wider value space and includes image-only compressed, FMASK, multimedia, and reserved entries.
- Split data/numeric enums (`BUF_DATA_FORMAT` plus `BUF_NUM_FORMAT`, `IMG_DATA_FORMAT` plus `IMG_NUM_FORMAT`) are not equivalent to combined `BUF_FMT`/`IMG_FMT` values. Mixing those APIs would compile as integers but produce wrong hardware programming.
- IH and SEM performance selector enums are large contiguous selector tables. Off-by-one errors in generated values are hard to detect by type checking because the enum type is normally represented as an integer.
- Many IH values are patterned by ring buffer and VF index. Copy/paste changes can compile while shifting a selector from PF to VF, RB0 to RB1/RB2, or full/overflow/writeback/load-pointer event classes.
- EFC pixel formats encode component order, bit depth, packing, planar/packed layout, and MSB/LSB interpretation in names. Similar-looking constants such as `EFC_Y8_CrCb88_420_PLANAR` and `EFC_Y8_CbCr88_420_PLANAR` must not be normalized by name-only tooling.
- The closing `#endif` belongs to the file-level `_navi10_ENUM_HEADER` guard. Removing or moving it affects all earlier chunks of the header, not only this tail chunk.

## Unresolved Cross-Chunk References

- Lines 20399-20401 from the previous chunk are required to see the full `ColorTransform` enum.
- The include guard opening, license, `_DRIVER_BUILD`/`GL__*` compatibility aliases, and all earlier enum sections are outside this chunk.
- The exact register fields that consume each enum value are in generated offset/mask headers and AMDGPU implementation files outside this requested range.
- The hardware documentation or generator source that explains why particular values are reserved, aliased, or grouped is not visible in this chunk.
- No chunk-local evidence shows which constants are still actively used versus retained for generated completeness; that requires cross-file use analysis outside this range.

