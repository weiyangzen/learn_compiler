# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_1_enum.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_21e46416076e_0001: lines 1-4754
- chunk_aac2e6ca1f82_0002: lines 4755-6808

## Synthesized Findings

### chunk_21e46416076e_0001 lines 1-4754

# Chunk Research: chunk_21e46416076e_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_1_enum.h`
Line range: 1-4754

## Scope

This chunk covers the opening 4,754 lines of the generated AMD GFX 8.1 register documentation header. It begins with the license/header guard and then exposes hardware register field values as C `typedef enum` types and preprocessor `#define` constants. There are no functions, structs, runtime branches, or mutable storage in this range; the behavioral surface is the compile-time API of symbolic names mapped to fixed numeric register encodings.

The file continues beyond this chunk to line 6808. Most enum declarations in this chunk are complete, but `TCC_PERF_SEL` starts at line 4576 and continues past the chunk boundary, so the definition is not syntactically complete inside this range.

## APIs And Constants

The public API is a large set of globally visible enum tags, typedef names, enum constants, and macros. Important groups in this range:

- Lines 27-124 define color-buffer and surface-control enums: `SurfaceNumber`, `SurfaceSwap`, `CBMode`, `RoundMode`, `SourceFormat`, `BlendOp`, `CombFunc`, `BlendOpt`, `CmaskCode`, and `CmaskAddr`.
- Lines 125-543 define color-buffer performance and filter selectors: `CBPerfSel`, `CBPerfOpFilterSel`, and `CBPerfClearFilterSel`. `CBPerfSel` is large and maps CB pipeline, cache, DCC, fragment-count, blending, and RBP split events through `CB_PERF_SEL_RBP_INSERT_MISSING_LAST_QUAD = 0x194`.
- Lines 544-689 define command-processor identifiers and perfmon selector/state enums: `CP_RING_ID`, `CP_PIPE_ID`, `CP_ME_ID`, `SPM_PERFMON_STATE`, `CP_PERFMON_STATE`, `CP_PERFMON_ENABLE_MODE`, `CPG_PERFCOUNT_SEL`, `CPF_PERFCOUNT_SEL`, `CPC_PERFCOUNT_SEL`, and `CP_ALPHA_TAG_RAM_SEL`.
- Lines 690-714 define scalar CP/queue/register-space macros such as `SEM_*`, `IQ_*`, `VMID_SZ`, `CONFIG_SPACE*`, `UCONFIG_SPACE*`, `PERSISTENT_SPACE*`, and `CONTEXT_SPACE*`.
- Lines 715-1083 define DB/depth/stencil, occlusion, pixel-pipe, EDC, and GB tiling constants: `ForceControl`, `ZSamplePosition`, `ZOrder`, `ZpassControl`, `ZModeForce`, `ZLimitSumm`, `CompareFrag`, `StencilOp`, `ConservativeZExport`, `DbPSLControl`, `PerfCounter_Vals`, `RingCounterControl`, `PixelPipeCounterId`, `PixelPipeStride`, `GB_EDC_DED_MODE`, `GB_TILING_CONFIG_TABLE_SIZE`, and `GB_TILING_CONFIG_MACROTABLE_SIZE`.
- Lines 1084-1848 define GRBM, shader-engine, primitive/raster mapping, scan converter, and CSDATA selectors: `GRBM_PERF_SEL`, `GRBM_SE0_PERF_SEL` through `GRBM_SE3_PERF_SEL`, `SU_PERFCNT_SEL`, `SC_PERFCNT_SEL`, raster config enums such as `SePairXsel`, `SeMap`, `ScMap`, `PkrMap`, `RbMap`, and `CSDATA_*` constants.
- Lines 1849-2727 define SPI and SQ enums: `SPI_SAMPLE_CNTL`, `SPI_FOG_MODE`, `SPI_PNT_SPRITE_OVERRIDE`, `SPI_PERFCNT_SEL`, shader export formats, clock-gate modes, texture clamp/filter/resource enums, SQ selector/wave/thread-trace enums, `SQ_PERF_SEL`, SQ indirect command enums, EDC info source, rounding, interrupt encoding, export RAT instruction encodings, instruction-buffer states, and shader memory modes.
- Lines 2728-4147 are a macro-heavy SQ instruction/register encoding table. It includes SQ indirect register ranges, decoder ranges, maximum SGPR/VGPR counts, exception IDs, instruction encoding masks/fields (`SQ_ENC_*`), waitcnt/sendmsg/hwreg bitfield sizes and shifts, scalar/vector/DS/buffer/image/flat opcode values, source register aliases, DPP controls, hardware register IDs, and system message opcodes.
- Lines 4148-4575 define SX, texture/vertex/TVX, and TC operation enums: `SX_BLEND_OPT`, `SX_OPT_COMB_FCN`, `SX_DOWNCONVERT_FORMAT`, `TEX_*`, `VTX_*`, `TVX_*`, `TC_OP_MASKS`, `TC_OP`, credit enums, and `TC_NACKS`.
- Lines 4576-4754 are the first part of `TCC_PERF_SEL`, covering values from `TCC_PERF_SEL_NONE = 0x0` through `TCC_PERF_SEL_CLIENT69_REQ = 0xc5` inside this chunk.

## Control Flow

There is no runtime control flow. Inclusion flow is controlled only by the header guard:

- `#ifndef GFX_8_1_ENUM_H` / `#define GFX_8_1_ENUM_H` starts at lines 24-25.
- The matching `#endif` is outside this chunk because the full file extends beyond line 4754.

All declarations are processed linearly by the C preprocessor/compiler when the header is included. Enum values and macros are compile-time constants, so downstream control flow exists only in consumers that compare, switch on, or write these constants into hardware register fields.

## State And Data Model

This chunk defines no mutable runtime state. Its state model is a static mapping from symbolic names to hardware-specified numeric encodings.

The numeric values are hardware ABI. They encode register bitfield values, performance counter selectors, shader instruction opcodes, cache operation selectors, texture/resource format values, and address-space ranges. Many groups use contiguous value runs, but some intentionally contain holes, reserved names, repeated short names in different conceptual groups, or alias-like patterns. Consumers must treat the numeric values as authoritative rather than recomputing them from enum order.

## Dependencies

This chunk has no local `#include` directives and does not reference external C types. It depends only on the C preprocessor and compiler support for enums and integer constants.

The constants are coupled to AMD GFX 8.1 hardware register documentation and sibling generated register headers under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/`. A search in the local AMD source tree did not find a direct `#include` of this exact `gfx_8_1_enum.h`, so dependency edges may be via generated bundles, external build configurations, or unused/generated documentation artifacts in this subset.

Related cross-generation enum headers exist in the tree, including `gfx_8_0_enum.h` and larger SoC enum bundles. Names such as `CB_PERF_SEL_*` also appear in other generated enum headers with generation-specific numeric values, so include ordering and target ASIC selection matter.

## Risks

- Numeric-value drift is the primary risk. Any edit to a constant can silently program the wrong register field or select the wrong performance counter.
- Global namespace pollution is high. Enum constants and macros are unscoped C identifiers, and broad names such as `SQ_F`, `SQ_LT`, `SQ_EQ`, `SQ_GT`, `SQ_GE`, `SQ_SRC_*`, and `CB_PERF_SEL_*` can collide with other generated headers if included together.
- The chunk boundary bisects `TCC_PERF_SEL`. Any per-chunk parser that expects complete declarations will see an unterminated enum at line 4754.
- Several macro groups use repeated names with changed semantics nearby. For example, comparison-condition macros define `SQ_F`, `SQ_LT`, `SQ_EQ`, and related names more than once in the chunk. Because they are macros with the same values in the observed duplicates, this may compile without behavior change, but it is still a redefinition-sensitive area.
- Some names preserve generated/documentation spelling, including apparent typos such as `TC_OP_MASK_FLUSH_DENROM` and `DB_PEFF_SEL_prezl_tile_mem_stall`. Renaming would break consumers that rely on the generated identifiers.
- The full header guard closes outside this chunk. Isolated compilation of only lines 1-4754 would fail because both the guard and `TCC_PERF_SEL` remain open.

## Unresolved Cross-Chunk References

- `TCC_PERF_SEL` is incomplete in this chunk. The continuation after line 4754 must supply the remaining `TCC_PERF_SEL_CLIENT*` constants and closing `} TCC_PERF_SEL;`.
- The header guard closes after this chunk; the final `#endif` must be covered by a later chunk.
- Later chunks likely define additional texture, VGT, debug-block, surface format, tiling, memory type, and perfmon enums listed after `TCC_PERF_SEL` in the full-file enum map. Those later declarations are not summarized here except where they are needed to explain the incomplete boundary.
- Consumer behavior is unresolved in this chunk because no direct include users were found in the local AMD tree. Downstream chunks or merged research should determine whether this header is included indirectly, generated for documentation parity, or consumed outside the checked subset.


### chunk_aac2e6ca1f82_0002 lines 4755-6808

# Chunk Research: chunk_aac2e6ca1f82_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_1_enum.h`  
Line range: 4755-6808

## Scope

This chunk is the final slice of the generated AMD GFX 8.1 ASIC register enum header. It begins inside the large `TCC_PERF_SEL` enum, continues with texture/cache/VGT/IA/WD performance selector enums, graphics primitive and event selector enums, debug block ID maps, surface tiling and format enums, cache/memory/perfmon controls, and memory power controls, then closes the file with `#endif /* GFX_8_1_ENUM_H */`.

The chunk contains no functions, structs, macros, or executable statements. Its API surface is a set of `typedef enum` type names plus enumerator constants whose numeric values are hardware register field encodings.

## APIs And Data Defined

- Completes the tail of `TCC_PERF_SEL`, visible here as `TCC_PERF_SEL_CLIENT70_REQ = 0xc6` through `TCC_PERF_SEL_CLIENT127_REQ = 0xff`. The typedef opening and earlier TCC selector values are outside this chunk.
- Defines texture/cache performance and control enums: `TCA_PERF_SEL`, `TA_TC_ADDR_MODES`, `TA_PERFCOUNT_SEL`, `TD_PERFCOUNT_SEL`, `TCP_PERFCOUNT_SELECT`, `TCP_CACHE_POLICIES`, `TCP_CACHE_STORE_POLICIES`, `TCP_WATCH_MODES`, `TCP_DSM_DATA_SEL`, and `TCP_DSM_SINGLE_WRITE`.
- Defines VGT draw, primitive, tessellation, geometry shader, cache invalidation, shader-stage, event, and performance selector enums: `VGT_OUT_PRIM_TYPE`, `VGT_DI_PRIM_TYPE`, `VGT_DI_SOURCE_SELECT`, `VGT_DI_MAJOR_MODE_SELECT`, `VGT_DI_INDEX_SIZE`, `VGT_EVENT_TYPE`, `VGT_DMA_SWAP_MODE`, `VGT_INDEX_TYPE_MODE`, `VGT_DMA_BUF_TYPE`, `VGT_OUTPATH_SELECT`, `VGT_GRP_PRIM_TYPE`, `VGT_GRP_PRIM_ORDER`, `VGT_GROUP_CONV_SEL`, `VGT_GS_MODE_TYPE`, `VGT_GS_CUT_MODE`, `VGT_GS_OUTPRIM_TYPE`, `VGT_CACHE_INVALID_MODE`, `VGT_TESS_TYPE`, `VGT_TESS_PARTITION`, `VGT_TESS_TOPOLOGY`, `VGT_RDREQ_POLICY`, `VGT_DIST_MODE`, `VGT_STAGES_LS_EN`, `VGT_STAGES_HS_EN`, `VGT_STAGES_ES_EN`, `VGT_STAGES_GS_EN`, `VGT_STAGES_VS_EN`, and `VGT_PERFCOUNT_SELECT`.
- Defines input assembler and work distributor enums: `IA_PERFCOUNT_SELECT`, `WD_PERFCOUNT_SELECT`, `WD_IA_DRAW_TYPE`, and `WD_IA_DRAW_SOURCE`.
- Defines debug block selector maps: `DebugBlockId` and reduced selector variants `DebugBlockId_BY2`, `DebugBlockId_BY4`, `DebugBlockId_BY8`, and `DebugBlockId_BY16`.
- Defines surface addressing, tiling, pipe, bank, and multi-GPU configuration enums: `SurfaceEndian`, `ArrayMode`, `PipeTiling`, `BankTiling`, `GroupInterleave`, `RowTiling`, `BankSwapBytes`, `SampleSplitBytes`, `NumPipes`, `PipeInterleaveSize`, `BankInterleaveSize`, `NumShaderEngines`, `ShaderEngineTileSize`, `NumGPUs`, `MultiGPUTileSize`, `RowSize`, `NumLowerPipes`, `TileType`, `NonDispTilingOrder`, `MicroTileMode`, `TileSplit`, `SampleSplit`, `PipeConfig`, `NumBanks`, `BankWidth`, `BankHeight`, `BankWidthHeight`, and `MacroTileAspect`.
- Defines render/data format and comparison enums: `ColorTransform`, `CompareRef`, `ReadSize`, `DepthFormat`, `ZFormat`, `StencilFormat`, `CmaskMode`, `QuadExportFormat`, `QuadExportFormatOld`, `ColorFormat`, `SurfaceFormat`, `BUF_DATA_FORMAT`, `IMG_DATA_FORMAT`, `BUF_NUM_FORMAT`, and `IMG_NUM_FORMAT`.
- Defines cache, memory type, perfmon, array, SIMD, and memory power enums: `GATCL1RequestType`, `TCC_CACHE_POLICIES`, `MTYPE`, `PERFMON_COUNTER_MODE`, `PERFMON_SPM_MODE`, `SurfaceTiling`, `SurfaceArray`, `ColorArray`, `DepthArray`, `ENUM_NUM_SIMD_PER_CU`, `MEM_PWR_FORCE_CTRL`, `MEM_PWR_FORCE_CTRL2`, `MEM_PWR_DIS_CTRL`, `MEM_PWR_SEL_CTRL`, and `MEM_PWR_SEL_CTRL2`.

## Control Flow

There is no runtime control flow in this range. The only C structure is declaration order:

1. The chunk resumes and closes a `TCC_PERF_SEL` declaration that started at line 4576.
2. It declares complete enum typedefs for GFX texture/cache blocks, VGT/IA/WD command and performance domains, debug block IDs, address/format domains, and power/performance controls.
3. It terminates the header include guard at line 6808.

Runtime behavior is indirect: driver code that includes this header can write these values into register fields, compare decoded field values against them, or use them in register programming tables.

## State And Data Effects

- The chunk itself has no storage, mutable state, or side effects.
- Each enumerator is stable hardware-facing metadata. The values are not arbitrary C ordinals; they represent ASIC field encodings for GFX 8.1 register programming.
- Performance selector enums encode observable hardware events, stalls, requests, latencies, wavefront counts, cache events, memory formats, power stalls, clock-gating signals, and XNACK/GATCL1 events.
- VGT/IA/WD enums encode draw sources, primitive topology, index size, DMA buffer type, shader-stage routing, tessellation parameters, geometry shader modes, synchronization events, cache flush events, thread trace events, and performance counters.
- `DebugBlockId` maps debug/performance infrastructure block IDs across many GPU blocks, including GRBM, SQ, SDMA, SPI, PA, CP, SX, TCA/TCC, MCC, CB, DB, TCP, SPS, TA, TD, LDS, and reserved/unused slots. The reduced `*_BY2`, `*_BY4`, `*_BY8`, and `*_BY16` variants expose coarser block selections rather than aliasing every base member.
- Format and tiling enums describe memory layout and interpretation for color, depth/stencil, buffer, image, FMASK, compressed BC/ETC/APC/CTX formats, tile split, pipe/bank layout, endian swapping, numeric conversion, and color transform behavior.
- Memory and perfmon enums encode cache policy, memory type, counter mode, streaming performance monitor mode, surface arrays, SIMD count, and memory power force/disable/selection controls.

## Dependencies

- This range depends on the rest of `gfx_8_1_enum.h` for the license/prologue, include guard opening, and all enum definitions before line 4755.
- The first visible lines are not syntactically standalone C because they are inside the `TCC_PERF_SEL` enum opened at line 4576.
- Consumers are expected to be AMDGPU GFX 8.1 register programming code and generated register headers under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/`, especially companion offset, shift, and mask headers that identify fields where these enum values are written.
- Several enum names and enumerator names are generic across AMD generated headers, such as `PERFMON_COUNTER_MODE`, `VGT_EVENT_TYPE`, `SurfaceFormat`, `ArrayMode`, `DebugBlockId`, and `MTYPE`. Inclusion strategy must avoid combining conflicting generated enum headers in a single C namespace.
- Numeric values must match the ASIC register database used to generate GFX 8.1 headers. No local assertions in this chunk verify that values fit the target bitfield masks.

## Risks And Invariants

- Numeric stability is the primary invariant. Reordering, renumbering, deleting reserved values, or "cleaning up" spelling/case would silently change hardware programming semantics or break source compatibility.
- The chunk boundary can mislead standalone parsers: line 4755 is a continuation of `TCC_PERF_SEL`, while the `#endif` at line 6808 belongs to an include guard opened outside the chunk.
- Many enums are sparse or contain reserved values, including `PERFMON_COUNTER_MODE_RESERVED = 0xf`, `ColorArray` with no `0x2` member, format reserved slots, and numerous `DBG_BLOCK_ID_UNUSED*`/`RESERVED*` entries. Consumers must not assume dense ranges unless the specific field defines them that way.
- Similarly named format domains are not interchangeable. `ColorFormat`, `SurfaceFormat`, `BUF_DATA_FORMAT`, and `IMG_DATA_FORMAT` overlap in names and sometimes numeric values, but each targets different register fields.
- Reduced debug block ID enums are not arithmetic projections that can be generated safely from `DebugBlockId` without the hardware map. They preserve specific representative and reserved positions for different selection granularities.
- Some constants represent active GPU operations or synchronization events, such as cache flushes, partial flushes, context done, thread trace start/stop, and memory power force states. Incorrect use can cause hangs, lost synchronization, bad profiling data, display/render corruption, or power-management failures.
- Public enumerator names are unscoped C identifiers. Names like `POINTLIST`, `LINESTRIP`, `TRISTRIP`, `ARRAY_LINEAR`, and `FMT_INVALID` are collision-prone when this generated header is included with other enum headers.

## Unresolved Cross-Chunk References

- The beginning of `TCC_PERF_SEL` is outside this chunk. It starts at line 4576 and includes selectors before `TCC_PERF_SEL_CLIENT70_REQ`; line 4754 immediately before this range is `TCC_PERF_SEL_CLIENT69_REQ = 0xc5`.
- The file prologue, include guard opening, and all earlier enum families in `gfx_8_1_enum.h` are outside the requested range.
- Actual register fields that consume these values are not visible here. They require sibling GCA/GFX 8.1 offset, shift, and mask headers plus AMDGPU code that writes those fields.
- The hardware specification or generator source that proves these encodings is not included in the chunk.
- No compile-time checks in this range tie enum values to field widths, mask constants, or supported ASIC variants.

