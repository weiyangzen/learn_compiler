# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_7_2_enum.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_a64187b8f046_0001: lines 1-4780
- chunk_58d125a0e8ae_0002: lines 4781-6280

## Synthesized Findings

### chunk_a64187b8f046_0001 lines 1-4780

# Chunk Research: chunk_a64187b8f046_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_7_2_enum.h`  
Line range: 1-4780

## Scope and Purpose

This chunk is the opening 4780 lines of a generated AMD GFX 7.2 register enum header. It starts with the AMD MIT-style license, opens the `GFX_7_2_ENUM_H` include guard, and defines a large compile-time namespace of numeric values for GFX7.2 color/depth backend controls, command processor identifiers, performance-counter selectors, shader/SQ resources and opcodes, texture/cache controls, and early VGT draw/event constants.

The range is data-only C header content. It contains no functions, structs, global variables, inline helpers, or executable statements. Its public surface is made of `typedef enum ...` declarations and plain `#define` constants whose numeric values match hardware register fields, event selectors, packet/register values, or shader instruction encodings.

The requested chunk ends inside the `VGT_EVENT_TYPE` enum. Only the enum opening and values through `CACHE_FLUSH = 0x6` are inside the range; the rest of `VGT_EVENT_TYPE`, the closing brace for that enum, later enums, and the final include-guard `#endif` are outside this chunk.

## APIs and Data Defined

The API surface is a set of globally visible enum type names, enumerator names, and preprocessor constants. Consumers include this header and write these exact numeric values into GFX/GC register fields or compare them against decoded hardware state.

Major enum groups visible in this chunk include:

- Color buffer and blending definitions: `SurfaceNumber`, `SurfaceSwap`, `CBMode`, `RoundMode`, `SourceFormat`, `BlendOp`, `CombFunc`, `BlendOpt`, `CmaskCode`, `CBPerfSel`, `CBPerfOpFilterSel`, and `CBPerfClearFilterSel`.
- Command processor and perfmon selectors: `CP_RING_ID`, `CP_PIPE_ID`, `CP_ME_ID`, `SPM_PERFMON_STATE`, `CP_PERFMON_STATE`, `CP_PERFMON_ENABLE_MODE`, `CPG_PERFCOUNT_SEL`, `CPF_PERFCOUNT_SEL`, `CPC_PERFCOUNT_SEL`, and `CP_ALPHA_TAG_RAM_SEL`.
- Depth/stencil and DB controls: `ForceControl`, `ZSamplePosition`, `ZOrder`, `ZpassControl`, `ZModeForce`, `ZLimitSumm`, `CompareFrag`, `StencilOp`, `ConservativeZExport`, `DbPSLControl`, `PerfCounter_Vals`, `RingCounterControl`, `PixelPipeCounterId`, `PixelPipeStride`, and `GB_EDC_DED_MODE`.
- Global/raster/per-shader-engine performance selectors and raster mapping enums: `GRBM_PERF_SEL`, `GRBM_SE0_PERF_SEL` through `GRBM_SE3_PERF_SEL`, `SU_PERFCNT_SEL`, `SC_PERFCNT_SEL`, `SePairXsel`, `SePairYsel`, `SePairMap`, `SeXsel`, `SeYsel`, `SeMap`, `ScXsel`, `ScYsel`, `ScMap`, `PkrXsel2`, `PkrXsel`, `PkrYsel`, `PkrMap`, `RbXsel`, `RbYsel`, `RbXsel2`, and `RbMap`.
- SPI and SQ descriptor/control enums: `CSDATA_TYPE`, `SPI_SAMPLE_CNTL`, `SPI_FOG_MODE`, `SPI_PNT_SPRITE_OVERRIDE`, `SPI_PERFCNT_SEL`, `SPI_SHADER_FORMAT`, `SPI_SHADER_EX_FORMAT`, `CLKGATE_SM_MODE`, `CLKGATE_BASE_MODE`, texture filter/wrap enums under `SQ_TEX_*`, resource descriptor enums under `SQ_RSRC_*`, `SQ_IMG_FILTER_TYPE`, `SQ_SEL_XYZW01`, and `SQ_WAVE_TYPE`.
- SQ thread trace, SQ performance, command, debug, and memory-mode enums: `SQ_THREAD_TRACE_TOKEN_TYPE`, `SQ_THREAD_TRACE_MISC_TOKEN_TYPE`, `SQ_THREAD_TRACE_INST_TYPE`, `SQ_THREAD_TRACE_REG_TYPE`, `SQ_THREAD_TRACE_REG_OP`, `SQ_THREAD_TRACE_MODE_SEL`, `SQ_THREAD_TRACE_CAPTURE_MODE`, `SQ_THREAD_TRACE_VM_ID_MASK`, `SQ_THREAD_TRACE_WAVE_MASK`, `SQ_THREAD_TRACE_ISSUE`, `SQ_THREAD_TRACE_ISSUE_MASK`, `SQ_PERF_SEL`, `SQC_DATA_CACHE_POLICIES`, `SQ_CAC_POWER_SEL`, `SQ_IND_CMD_CMD`, `SQ_IND_CMD_MODE`, `SQ_DED_INFO_SOURCE`, `SQ_ROUND_MODE`, `SQ_INTERRUPT_WORD_ENCODING`, `ENUM_SQ_EXPORT_RAT_INST`, `SQ_IBUF_ST`, `SQ_INST_STR_ST`, `SQ_WAVE_IB_ECC_ST`, and `SH_MEM_ALIGNMENT_MODE`.
- Texture/vertex/cache/performance enums after the large SQ macro block: `TEX_BORDER_COLOR_TYPE`, `TEX_CHROMA_KEY`, `TEX_CLAMP`, `TEX_COORD_TYPE`, `TEX_DEPTH_COMPARE_FUNCTION`, `TEX_DIM`, `TEX_FORMAT_COMP`, `TEX_MAX_ANISO_RATIO`, `TEX_MIP_FILTER`, `TEX_REQUEST_SIZE`, `TEX_SAMPLER_TYPE`, `TEX_XY_FILTER`, `TEX_Z_FILTER`, `VTX_CLAMP`, `VTX_FETCH_TYPE`, `VTX_FORMAT_COMP_ALL`, `VTX_MEM_REQUEST_SIZE`, `TVX_DATA_FORMAT`, `TVX_DST_SEL`, `TVX_ENDIAN_SWAP`, `TVX_INST`, `TVX_NUM_FORMAT_ALL`, `TVX_SRC_SEL`, `TVX_SRF_MODE_ALL`, `TVX_TYPE`, `TC_OP_MASKS`, `TC_OP`, `TC_CHUB_REQ_CREDITS_ENUM`, `CHUB_TC_RET_CREDITS_ENUM`, `TC_NACKS`, `TCC_PERF_SEL`, `TCA_PERF_SEL`, `TCS_PERF_SEL`, `TA_TC_ADDR_MODES`, `TA_PERFCOUNT_SEL`, `TD_PERFCOUNT_SEL`, `TCP_PERFCOUNT_SELECT`, `TCP_CACHE_POLICIES`, `TCP_CACHE_STORE_POLICIES`, and `TCP_WATCH_MODES`.
- Early VGT draw/event enums: `VGT_OUT_PRIM_TYPE`, `VGT_DI_PRIM_TYPE`, `VGT_DI_SOURCE_SELECT`, `VGT_DI_MAJOR_MODE_SELECT`, `VGT_DI_INDEX_SIZE`, and the beginning of `VGT_EVENT_TYPE`.

Important preprocessor constant groups include:

- SEM/IQ status and interrupt values: `SEM_ECC_ERROR`, `SEM_RESERVED`, `SEM_FAILED`, `SEM_PASSED`, `IQ_QUEUE_SLEEP`, `IQ_OFFLOAD_RETRY`, `IQ_SCH_WAVE_MSG`, `IQ_SEM_REARM`, `IQ_DEQUEUE_RETRY`, and `IQ_INTR_TYPE_*`.
- GFX register-space boundaries: `VMID_SZ`, `CONFIG_SPACE_START/END`, `CONFIG_SPACE1_START/END`, `CONFIG_SPACE2_START/END`, `UCONFIG_SPACE_START/END`, `PERSISTENT_SPACE_START/END`, and `CONTEXT_SPACE_START/END`.
- GB and CS data widths: `GB_TILING_CONFIG_TABLE_SIZE`, `GB_TILING_CONFIG_MACROTABLE_SIZE`, `CSDATA_TYPE_WIDTH`, `CSDATA_ADDR_WIDTH`, and `CSDATA_DATA_WIDTH`.
- SQ thread-trace LFSR seeds, indirect-register window sizes, decoder address ranges, exception ids, instruction ids, encoding bit/mask/field triples, waitcnt/sendmsg field sizes and shifts, register counts, export counts, SGPR/VGPR/TTMP names, scalar/vector condition codes, source literals, and hardware register ids.
- Large SQ instruction opcode tables for scalar, vector, buffer, LDS/DS, flat, image, export, interpolation, comparison, memory, cache invalidate, send-message, and ALU operations.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time flow is the include guard:

1. `GFX_7_2_ENUM_H` is defined near the top of the file.
2. The body exposes enum and macro constants.
3. The closing `#endif` is outside this chunk because the full header continues after line 4780.

The effective runtime flow happens in external consumers. Driver code includes this header, selects one of these numeric constants, and writes or decodes a register field. For example, a consumer may use `BLEND_SRC_ALPHA` in a color-buffer blend-control field, a `CP_PERFMON_STATE_*` value when programming command-processor performance counters, an `SQ_TEX_*` value in a texture sampler descriptor, or a `VGT_DI_PRIM_TYPE` value in a draw-index primitive field.

Because enum constants and macros are plain integer constants, there is no runtime validation or dispatch here. Any control-flow effect is indirect: hardware behavior changes after another source file programs a register with one of these values.

## State and Data Effects

This chunk has no mutable C state and performs no reads or writes. Its state model is a hardware ABI table encoded as compile-time constants.

The constants represent several kinds of hardware state:

- Register field values for render backend color/depth/stencil, primitive assembly, shader export, texture filtering, descriptor formats, cache policy, and draw-index source selection.
- Performance counter selector ids for CB, DB, CP, GRBM, SU, SC, SPI, SQ/SQC, texture/cache blocks, TA, TD, TCP, TCC, TCA, and TCS.
- Shader processor instruction encodings and operand/register ids used by low-level debugging, disassembly, shader control, trap, thread trace, or firmware-facing paths.
- Register-space and decoder range constants that classify GFX context/config/persistent/user-config spaces and SQ decoder ranges.
- Cache and memory-operation opcode values for texture cache, TCP, TCC/TCA/TCS, image/buffer/flat memory instructions, atomics, and invalidate/writeback operations.

The values are part of an external hardware contract. The C compiler only checks syntax and enum typing weakly; it does not know whether a value is valid for the register field or ASIC generation where a consumer uses it.

## Dependencies

Direct dependencies inside the chunk are minimal:

- Standard C enum syntax and preprocessor constants.
- No included headers are required by this header itself.
- No functions, structs, typedefs from other headers, or external symbols are referenced.

Repository-level dependencies are external and mostly generated:

- Matching GFX 7.2 register offset and bitfield headers are expected elsewhere under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/`. This enum header supplies value meanings, while register offset and `*_sh_mask.h` headers supply addresses, masks, and shifts.
- AMDGPU GFX/GC driver code and register-table code use these names when programming command processor, render backend, shader processor, texture/cache, and VGT state for GFX 7.2 ASICs.
- Performance monitoring and debug/thread-trace paths depend on the selector enums matching the hardware counter muxes exactly.
- Shader debug, trap, wave, or disassembly-related code may depend on the SQ opcode/register constants, but this chunk does not show the consumers or any validation path.

## Risks and Invariants

The primary invariant is exact numeric fidelity to the generated GFX 7.2 hardware database. Changing a value can compile cleanly while causing wrong register programming, bad perf counter selection, incorrect texture/sample behavior, GPU hangs, invalid shader debug output, or silent performance/debug misreporting.

Names are also ABI-like within the driver source. Token-based consumers, switch statements, generated tables, and debugging code may rely on exact enumerator or macro names, not just values. Renaming a constant can break compilation even if the numeric value stays correct.

Several values intentionally overlap across unrelated domains. For example, many enums start at `0x0`, SQ condition-code macros reuse short names such as `SQ_F`, `SQ_LT`, and `SQ_EQ`, and multiple opcode groups have their own zero-based numbering. Duplicate values are not errors unless they occur in a domain where uniqueness is required.

Reserved names are meaningful. Enumerators such as `*_RESERVED_*` document holes or unsupported encodings that consumers may still need to preserve or reject explicitly.

The file is generated and very broad. Manual edits risk introducing inconsistencies between enum values, register masks, and external hardware documentation. There are visible spelling oddities inherited from generation data, such as `CPF_PERF_SEL_CSF_BUSY_FOR_FECTHINC_STATE` and `DB_PEFF_SEL_prezl_tile_mem_stall`; these may be deliberate API names and should not be normalized casually.

Macro constants do not carry enum types. Passing an SQ opcode macro into a texture, VGT, or cache field is syntactically valid C if the consumer accepts an integer. Correct domain pairing is the responsibility of calling code.

This requested range is not a complete standalone header. The include guard and `VGT_EVENT_TYPE` enum remain open beyond line 4780, so parsing only this chunk as an independent C file would fail.

## Unresolved Cross-Chunk References

- `VGT_EVENT_TYPE` starts at line 4773 and is incomplete at line 4780. Later event constants, the enum closing brace, and any consumers of VGT event values must be researched in the following chunk.
- The closing `#endif` for `GFX_7_2_ENUM_H` is outside this chunk.
- Later lines of the same file may define additional VGT, IA, PA, SX, memory, surface, tiling, or other GFX 7.2 enums that complete the source file's exported API.
- Register offsets and masks/shifts are not visible here. Any statement about which exact register field consumes a constant requires cross-reference to the matching GCA offset and `sh_mask` headers plus AMDGPU source call sites.
- The hardware-generation source data that produced this file is not present in this chunk, so gaps, reserved encodings, duplicate numeric values, and spelling anomalies can only be reported, not independently validated here.


### chunk_58d125a0e8ae_0002 lines 4781-6280

# Chunk Research: chunk_58d125a0e8ae_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_7_2_enum.h`  
Line range: 4781-6280

## Scope

This chunk is the final 1,500 lines of `gfx_7_2_enum.h`, a C header of AMD GFX 7.2 ASIC register enumeration values. It starts in the middle of `typedef enum VGT_EVENT_TYPE` and runs through the final `#endif /* GFX_7_2_ENUM_H */`, so this chunk includes both completed enum definitions and the file's include-guard close.

The chunk exports compile-time constants only. There are no functions, structs, dynamic state, or executable control-flow blocks.

## APIs and Declarations

### VGT draw, event, tessellation, and stage enums

- `VGT_EVENT_TYPE` is completed at the start of the chunk. The chunk-visible values cover event opcodes from `CS_PARTIAL_FLUSH = 0x7` through `CONTEXT_SUSPEND = 0x3b`, including cache flush/invalidate events, streamout events, perf counter start/stop/sample events, pipeline-stat events, shader-stage flushes, thread-trace events, pixel-pipe-stat controls, and context suspend.
- `VGT_DMA_SWAP_MODE` maps DMA swap modes: none, 16-bit, 32-bit, and word swap.
- `VGT_INDEX_TYPE_MODE`, `VGT_DMA_BUF_TYPE`, `VGT_OUTPATH_SELECT`, `VGT_GRP_PRIM_TYPE`, `VGT_GRP_PRIM_ORDER`, and `VGT_GROUP_CONV_SEL` define vertex/index DMA and primitive grouping mode fields.
- `VGT_GS_MODE_TYPE`, `VGT_GS_CUT_MODE`, and `VGT_GS_OUTPRIM_TYPE` define geometry-shader operating modes, cut sizes, and output primitive kinds.
- `VGT_CACHE_INVALID_MODE`, `VGT_TESS_TYPE`, `VGT_TESS_PARTITION`, `VGT_TESS_TOPOLOGY`, and `VGT_RDREQ_POLICY` define VGT cache invalidation, tessellation, and read-request policy values.
- `VGT_STAGES_LS_EN`, `VGT_STAGES_HS_EN`, `VGT_STAGES_ES_EN`, `VGT_STAGES_GS_EN`, and `VGT_STAGES_VS_EN` define the enabled/repurposed state for local, hull, export, geometry, and vertex shader stages.

### Performance counter selectors

- `VGT_PERFCOUNT_SELECT` is a large selector enum for VGT performance counters. It covers SPI ES/GS/VS/LS/HS vertex or wave events, PA clip events, cache hits, stall reasons, busy signals, shader-stage flush/done latency, tessellation signals, and high-water marks.
- `IA_PERFCOUNT_SELECT` defines input-assembler performance events such as MC latency bins, IA busy/stalled signals, DMA return, and shift-starved pipe events.
- `WD_PERFCOUNT_SELECT` defines work distributor events for RBIU FIFO starvation/stalls and WD busy/stalled clock-domain signals.
- `PERFMON_COUNTER_MODE` defines generic performance counter accumulation/sample/window modes.
- `PERFMON_SPM_MODE` defines streaming performance monitor packing and clamp modes.

### Draw and thread constants

- `WD_IA_DRAW_TYPE` defines work-distributor to input-assembler draw packet categories such as DI MM0/MM1, event init/address, min/max index, index offset, and immediate data.
- `GSTHREADID_SIZE` is a macro constant with value `0x2`.

### Surface, tiling, and address configuration enums

- `SurfaceEndian` defines surface endian swap interpretation.
- `ArrayMode` defines linear, 1D/2D/3D tiled, thick/xthick, and partially resident texture array modes.
- `PipeTiling`, `BankTiling`, `GroupInterleave`, `RowTiling`, `BankSwapBytes`, `SampleSplitBytes`, `NumPipes`, `PipeInterleaveSize`, `BankInterleaveSize`, `NumShaderEngines`, `ShaderEngineTileSize`, `NumGPUs`, `MultiGPUTileSize`, `RowSize`, and `NumLowerPipes` define address-library style tiling and pipe/bank layout encodings.
- `TileType`, `NonDispTilingOrder`, `MicroTileMode`, `TileSplit`, `SampleSplit`, `PipeConfig`, `NumBanks`, `BankWidth`, `BankHeight`, `BankWidthHeight`, `MacroTileAspect`, `SurfaceTiling`, `SurfaceArray`, `ColorArray`, and `DepthArray` define later surface/address layout encodings.

### Debug block ID enums

- `DebugBlockId` maps debug client block IDs for the GFX 7.2 hardware generation. It includes graphics, command processor, memory controller, video, DMA, cache, shader, display, and monitoring blocks, ending at `DBG_CLIENT_BLKID_RESERVED_LAST = 0x94`.
- `DebugBlockId_OLD` provides an older debug block namespace with `DBG_BLOCK_ID_*` names and a larger historical layout up to `DBG_BLOCK_ID_UNUSED52 = 0xe7`.
- `DebugBlockId_BY2`, `DebugBlockId_BY4`, `DebugBlockId_BY8`, and `DebugBlockId_BY16` provide reduced debug block selector tables at coarser grouping factors. These enums retain only every grouped representative from the older block map, with suffixes that identify the grouping granularity.

### Depth, color, buffer, and image formats

- `CompareRef` provides depth/stencil comparison operators: never, less, equal, less/equal, greater, not equal, greater/equal, and always.
- `ReadSize` distinguishes 256-bit and 512-bit reads.
- `DepthFormat`, `ZFormat`, and `StencilFormat` define depth and stencil storage encodings.
- `CmaskMode` defines CMASK clear/expanded/alpha fragment states.
- `QuadExportFormat` and `QuadExportFormatOld` define color export packing modes.
- `ColorFormat`, `SurfaceFormat`, `BUF_DATA_FORMAT`, and `IMG_DATA_FORMAT` define render-target, surface, buffer, and image data format values. The image format enum includes block-compression formats and FMASK encodings.
- `BUF_NUM_FORMAT` and `IMG_NUM_FORMAT` define numeric interpretation for buffer and image data, including normalized, scaled, integer, float, SRGB, and UB variants.

### Cache and memory type enums

- `TCC_CACHE_POLICIES` defines LRU, stream, and bypass policies.
- `MTYPE` defines memory-type encodings: `MTYPE_NC_NV`, `MTYPE_NC`, `MTYPE_CC`, and `MTYPE_UC`.

## Control Flow

There is no runtime control flow. The only syntactic progression is a sequence of independent `typedef enum` declarations plus one `#define`, ending with the header guard close. Consumers decide control flow elsewhere by writing these constants into GPU packet/register fields or by comparing hardware field values against these enum names.

The chunk does have compile-time dependency ordering in the plain C sense: each enum type and enumerator becomes visible after its declaration. There are no forward declarations, conditionals, or feature gates inside this line range.

## State and Data Model

The state represented by this chunk is hardware ABI state:

- Enum integer assignments are explicit hexadecimal encodings for GFX 7.2 register fields, packet fields, debug selector IDs, tiling descriptors, surface/image formats, and performance counter selectors.
- The declarations live in C's global enumerator namespace. Type names and enumerator names are exported to every translation unit that includes this header.
- The values are intended to be stable ABI-like constants rather than locally computed program state.
- Reserved entries are intentionally retained in several enums to preserve numeric spacing and hardware encoding compatibility.

## Dependencies

Visible dependencies in this chunk:

- The initial `VGT_EVENT_TYPE` declaration begins before line 4781, so this chunk depends on the preceding chunk for the `typedef enum VGT_EVENT_TYPE {` opener and the low event values `0x0` through `0x6`.
- The `#endif /* GFX_7_2_ENUM_H */` at line 6280 depends on the include guard opened earlier in the file.
- The names and values are hardware-spec dependencies for AMD GFX 7.2. Correctness depends on matching the ASIC register database used by the DRM driver, not on local algorithms in this header.

Likely external consumers, inferred from the header path and naming:

- AMDGPU DRM register programming and packet-building code that includes `gfx_7_2_enum.h` directly or through generation wrappers.
- Code that programs VGT events, performance counters, debug muxes, surface formats, tiling descriptors, cache policy fields, memory type fields, and image/buffer format descriptors.
- Other generated ASIC headers in the same include tree that pair enum values with register field masks and shifts.

## Risks

- Numeric value drift is the main risk. These constants encode hardware-visible values; changing a number, removing a reserved entry, or renaming a selector can silently misprogram registers while still compiling.
- The chunk begins inside `VGT_EVENT_TYPE`. A merged report must combine this with the preceding chunk to avoid presenting the event enum as starting at `CS_PARTIAL_FLUSH = 0x7`.
- The enum names are global C enumerators, not scoped C++ enum classes. Generic names such as `POINTLIST`, `LINESTRIP`, `ARRAY_LINEAR`, `ARRAY_2D`, `FMT_8`, and `EXPORT_UNUSED` may collide with other headers if included in broad contexts.
- Several concepts have overlapping or similar names with different encodings, such as `ColorFormat`, `SurfaceFormat`, `BUF_DATA_FORMAT`, and `IMG_DATA_FORMAT`; using the right enum for the right register field is critical.
- Debug block mappings are especially easy to misuse because `DebugBlockId`, `DebugBlockId_OLD`, and the `BY2`/`BY4`/`BY8`/`BY16` variants expose related but non-identical numbering schemes.
- Reserved values are part of the encoding surface. Code that assumes dense valid ranges may accidentally treat reserved values as usable.
- Since this is a generated-style hardware header, manual cleanup or style refactoring could break synchronization with upstream register-generation sources.

## Unresolved Cross-Chunk References

- The opening of `VGT_EVENT_TYPE` and its first constants are outside this chunk, immediately before line 4781.
- The file-level include guard and any license/provenance comments are outside this chunk, above the requested range.
- Consumers that map these enum constants to specific register field masks and shifts are outside this chunk, likely in neighboring generated headers and AMDGPU driver source files.
- No following chunk exists for this file because line 6280 is the final line and closes the include guard.

