# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_enum.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_4758dfee2a02_0001: lines 1-4750
- chunk_42e36e8cec15_0002: lines 4751-6858

## Synthesized Findings

### chunk_4758dfee2a02_0001 lines 1-4750

# Chunk Research: chunk_4758dfee2a02_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_enum.h`
Line range: 1-4750

## Scope And Role

This chunk is the opening and large middle slice of the generated AMD GFX 8.0 enum header. It contains the file license, include guard opening, 140 visible `typedef enum` declarations, and 1,447 visible `#define` constants. There are no functions, structs, executable statements, or mutable data.

The API surface is numeric hardware vocabulary for AMD GCN/GFX8 register fields, packet encodings, shader-resource descriptors, texture/vertex formats, cache operations, counter selectors, queue identifiers, and thread-trace/debug encodings. Consumers include the matching GFX8 register offset and mask headers to write actual registers or memory queue descriptors; this file supplies the enum values inserted into those fields.

The requested range begins at the top of the file and ends in the middle of `typedef enum TCC_PERF_SEL`, at `TCC_PERF_SEL_CLIENT120_REQ = 0xf8`. The enum closes after this chunk at line 4758, so the requested slice is not independently syntactically complete.

## APIs And Data Defined

Header framing:

- Lines 1-22 carry the AMD/MIT-style generated-register documentation license comment.
- Lines 24-25 open the `GFX_8_0_ENUM_H` include guard. The matching `#endif` is outside this chunk.

Color buffer, render target, and blend enums:

- `SurfaceNumber`, `SurfaceSwap`, `CBMode`, `RoundMode`, and `SourceFormat` describe render-target number formats, byte/channel swap modes, CB operation modes, rounding behavior, and export-source packing.
- `BlendOp`, `CombFunc`, and `BlendOpt` provide blend factors, blend combine functions, and fixed blend-optimization selectors.
- `CmaskCode` and `CmaskAddr` define CMASK clear/compression codes and CMASK addressing modes.
- `CBPerfSel`, `CBPerfOpFilterSel`, and `CBPerfClearFilterSel` expose a large set of color-buffer performance counter selectors, operation filters, and clear filters.

Command processor and queue identifiers:

- `CP_RING_ID`, `CP_PIPE_ID`, and `CP_ME_ID` enumerate compute-ring, pipe, and micro-engine identifiers.
- `SPM_PERFMON_STATE`, `CP_PERFMON_STATE`, and `CP_PERFMON_ENABLE_MODE` define performance-monitor state-machine and enable modes.
- `CPG_PERFCOUNT_SEL`, `CPF_PERFCOUNT_SEL`, and `CPC_PERFCOUNT_SEL` provide performance counter event selections for CP graphics, fetch, and compute front-end blocks.
- `CP_ALPHA_TAG_RAM_SEL` names CP alpha tag RAM destinations.
- The macro block at lines 681-705 defines CP/queue status and address-space constants: semaphore test outcomes, IQ message/interrupt types, `VMID_SZ`, config/uconfig/persistent/context register-space boundaries.

Depth, stencil, and DB performance data:

- `ForceControl`, `ZSamplePosition`, `ZOrder`, `ZpassControl`, `ZModeForce`, `ZLimitSumm`, `CompareFrag`, `StencilOp`, `ConservativeZExport`, and `DbPSLControl` define depth/stencil comparison, ordering, z-pass, forced z-mode, stencil operations, conservative-Z export, and PSL control values.
- `PerfCounter_Vals`, `RingCounterControl`, `PixelPipeCounterId`, and `PixelPipeStride` define DB/pixel-pipe performance selections and addressing/stride helpers.
- `GB_EDC_DED_MODE` and `GB_TILING_CONFIG_TABLE_SIZE`/`GB_TILING_CONFIG_MACROTABLE_SIZE` define graphics-block error correction and tiling table sizing constants.

GRBM, rasterizer, and scan converter selections:

- `GRBM_PERF_SEL` plus `GRBM_SE0_PERF_SEL` through `GRBM_SE3_PERF_SEL` define global graphics register bus manager performance events and shader-engine-specific selections.
- `SU_PERFCNT_SEL` and `SC_PERFCNT_SEL` define setup unit and scan converter performance events.
- `SePairXsel`, `SePairYsel`, `SePairMap`, `SeXsel`, `SeYsel`, `SeMap`, `ScXsel`, `ScYsel`, `ScMap`, `PkrXsel2`, `PkrXsel`, `PkrYsel`, `PkrMap`, `RbXsel`, `RbYsel`, `RbXsel2`, and `RbMap` encode shader-engine, scan-converter, packer, and render-backend mapping selectors.

SPI and shader-processor enums:

- `CSDATA_TYPE` plus width macros define command-stream data typing and bit widths.
- `SPI_SAMPLE_CNTL`, `SPI_FOG_MODE`, `SPI_PNT_SPRITE_OVERRIDE`, and `SPI_PERFCNT_SEL` cover shader processor interpolator/sample controls, fog behavior, point-sprite overrides, and SPI performance events.
- `SPI_SHADER_FORMAT` and `SPI_SHADER_EX_FORMAT` define shader export packing formats.
- `CLKGATE_SM_MODE` and `CLKGATE_BASE_MODE` define clock-gating modes.

SQ texture/resource/debug/performance data:

- `SQ_TEX_CLAMP`, `SQ_TEX_XY_FILTER`, `SQ_TEX_Z_FILTER`, `SQ_TEX_MIP_FILTER`, `SQ_TEX_ANISO_RATIO`, `SQ_TEX_DEPTH_COMPARE`, and `SQ_TEX_BORDER_COLOR` describe sampler state values.
- `SQ_RSRC_BUF_TYPE`, `SQ_RSRC_IMG_TYPE`, `SQ_RSRC_FLAT_TYPE`, `SQ_IMG_FILTER_TYPE`, and `SQ_SEL_XYZW01` define buffer/image/flat resource descriptor values and channel selectors.
- `SQ_WAVE_TYPE`, `SQ_THREAD_TRACE_TOKEN_TYPE`, `SQ_THREAD_TRACE_MISC_TOKEN_TYPE`, `SQ_THREAD_TRACE_INST_TYPE`, `SQ_THREAD_TRACE_REG_TYPE`, `SQ_THREAD_TRACE_REG_OP`, `SQ_THREAD_TRACE_MODE_SEL`, `SQ_THREAD_TRACE_CAPTURE_MODE`, `SQ_THREAD_TRACE_VM_ID_MASK`, `SQ_THREAD_TRACE_WAVE_MASK`, `SQ_THREAD_TRACE_ISSUE`, and `SQ_THREAD_TRACE_ISSUE_MASK` define wave and thread-trace packet/control encodings.
- `SQ_PERF_SEL` is a large shader queue performance-selection enum.
- `SQ_CAC_POWER_SEL`, `SQ_IND_CMD_CMD`, `SQ_IND_CMD_MODE`, `SQ_EDC_INFO_SOURCE`, `SQ_ROUND_MODE`, `SQ_INTERRUPT_WORD_ENCODING`, `ENUM_SQ_EXPORT_RAT_INST`, `SQ_IBUF_ST`, `SQ_INST_STR_ST`, `SQ_WAVE_IB_ECC_ST`, `SH_MEM_ADDRESS_MODE`, `SH_MEM_ALIGNMENT_MODE`, and `SQ_THREAD_TRACE_WAVE_START_COUNT_PREFIX` define power, indirect-command, error-source, rounding, interrupt encoding, RAT export, instruction-buffer/string/ECC, memory-address, alignment, and trace prefix constants.
- The macro block at lines 2710-4125 defines SQ indexed register-window layout (`SQIND_*` offsets/sizes), SQ address decoder ranges, dispatcher limits, max SGPR/VGPR counts, exception encodings, private instruction IDs, scalar instruction encoding masks/fields, scalar opcode constants, and SQ message IDs.

Texture, vertex, and TC data formats:

- `TEX_BORDER_COLOR_TYPE`, `TEX_CHROMA_KEY`, `TEX_CLAMP`, `TEX_COORD_TYPE`, `TEX_DEPTH_COMPARE_FUNCTION`, `TEX_DIM`, `TEX_FORMAT_COMP`, `TEX_MAX_ANISO_RATIO`, `TEX_MIP_FILTER`, `TEX_REQUEST_SIZE`, `TEX_SAMPLER_TYPE`, `TEX_XY_FILTER`, and `TEX_Z_FILTER` define texture sampler/resource descriptor fields.
- `VTX_CLAMP`, `VTX_FETCH_TYPE`, `VTX_FORMAT_COMP_ALL`, and `VTX_MEM_REQUEST_SIZE` define vertex fetch behavior.
- `TVX_DATA_FORMAT`, `TVX_DST_SEL`, `TVX_ENDIAN_SWAP`, `TVX_INST`, `TVX_NUM_FORMAT_ALL`, `TVX_SRC_SEL`, `TVX_SRF_MODE_ALL`, and `TVX_TYPE` define combined texture/vertex instruction, format, selector, endian, numeric-format, and type encodings.
- `TC_OP_MASKS`, `TC_OP`, `TC_CHUB_REQ_CREDITS_ENUM`, `CHUB_TC_RET_CREDITS_ENUM`, and `TC_NACKS` define texture-cache/cache-operation masks, read/write/atomic/flush/invalidate opcodes, CHUB credit constants, and TC NACK causes.

TCC performance selectors:

- `TCC_PERF_SEL` starts at line 4521 and is partially visible through line 4750. The visible values cover TCC cycle/busy/request, cached and uncached request classes, read/write/atomic/hit/miss/writeback/evict/stall events, memory-controller request/return/nack events, TC operation writeback/invalidate timing, MDC events, probe-filter events, and client request selectors `CLIENT0_REQ` through `CLIENT120_REQ`.
- The tail `CLIENT121_REQ` through `CLIENT127_REQ` and the closing `} TCC_PERF_SEL;` are outside this chunk.

## Control Flow

There is no runtime control flow in this chunk. The values influence runtime control flow only through other driver code that includes the header:

1. A GFX8 consumer includes `gfx_8_0_enum.h` with `gfx_8_0_sh_mask.h` and register offset headers.
2. The consumer selects one of these enum constants or macros when composing a register value, a queue descriptor field, a performance-counter selector, a shader debug command, or a packet/control word.
3. The consumer writes that composed value through MMIO helpers, command packets, KFD MQD fields, SDMA setup paths, or debug/trace register accessors.
4. Hardware interprets the numeric encoding. This header contributes no validation, dispatch, branching, or side effects by itself.

Visible repository examples include KFD VI MQD setup using `MTYPE_UC`, queue and memory masks from sibling headers, KFD/GFX setup using `SH_MEM_ALIGNMENT_MODE_UNALIGNED`, and `gfx_v8_0.c` SQ indirect-register debug paths using SQ indexed register concepts. The actual read/write ordering and error handling live in those C files, not here.

## State And Data Effects

The chunk has no mutable C state. It defines compile-time constants that map directly to GPU hardware state domains:

- Render backend state: color buffer formats, swaps, blend modes, CMASK behavior, depth/stencil operations, conservative-Z, and DB/CB performance selector values.
- Command processor state: ring, pipe, ME, performance monitor, queue/IQ, semaphore, and register-space boundary values.
- Pipeline topology and counters: GRBM, shader-engine, setup, scan-converter, packer, render backend, pixel-pipe, and graphics-block tiling/error constants.
- Shader and memory state: SQ sampler/resource descriptors, wave/thread-trace encodings, shader export formats, exception IDs, instruction encodings, memory address/alignment modes, and max resource constants.
- Texture/vertex/cache state: texture sampler fields, vertex fetch fields, TVX instruction/data formats, TC operation opcodes, TC NACK causes, and TCC performance selections.

The most important state invariant is numeric fidelity. These constants are ABI-like hardware encodings. A wrong value can configure a different hardware mode, select a different performance event, misprogram a queue descriptor, decode a wave incorrectly, or issue the wrong cache operation.

## Dependencies

- Direct include users visible in this tree are:
  - `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_vi.c`
  - `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_vi.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v8_0.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v8.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v2_4.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v3_0.c`
- Field masks and shifts come from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_sh_mask.h`. This enum header usually supplies field values, while the mask header supplies bit positions.
- Register addresses come from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_d.h` and related GFX8 offset headers. This chunk does not define `mm*` register addresses.
- Consumers depend on AMDGPU/KFD register helpers and macros such as `RREG32`, `WREG32`, `REG_SET_FIELD`, packet builders, and MQD structure layouts.
- Many symbol names overlap across sibling ASIC generated headers such as `gfx_8_1_enum.h` and newer `gc_*_enum.h` files. The correct dependency is ASIC-specific; same spelling does not imply interchangeable semantics across ASIC generations.

## Risks And Invariants

- Do not renumber or reorder values without regenerating from the authoritative ASIC register database. Consumers often store only the numeric encoding in hardware-visible fields.
- Some enum namespaces are very broad and have generic names such as `TC_OP`, `BlendOp`, `StencilOp`, and `TEX_DIM`; including multiple generated ASIC enum headers in one translation unit can cause redefinition conflicts.
- The requested line range ends inside `TCC_PERF_SEL`. Any per-chunk parser or report merger must combine with the following chunk before evaluating whole-file syntax.
- Reserved values are meaningful placeholders. Removing `RESERVED_*` entries can shift human interpretation of later values and make hardware-table comparisons harder.
- `#define` constants in this file are not register addresses unless explicitly documented by the consuming code. For example, SQ decoder ranges, instruction encodings, and opcodes are immediate constants used inside other register or packet fields.
- Cache and memory operation values (`TC_OP`, `TC_OP_MASKS`, `SH_MEM_*`, TCC selectors) are high risk because a wrong encoding can affect coherency, address interpretation, or cache flush/invalidate behavior.
- Performance selector names are not passive documentation; they are values programmed into performance-monitor select registers. Selecting the wrong event can produce misleading diagnostics without an obvious runtime failure.
- Thread-trace and SQ indirect constants are tied to hardware debug layouts. Incorrect offsets, sizes, or token encodings can corrupt wave debug reads or make trace streams undecodable.

## Unresolved Cross-Chunk References

- The `TCC_PERF_SEL` enum is incomplete in this chunk. Lines 4751-4758 contain `TCC_PERF_SEL_CLIENT121_REQ` through `TCC_PERF_SEL_CLIENT127_REQ` and the closing typedef.
- The next chunk begins additional cache/performance enums, starting with `TCA_PERF_SEL` after `TCC_PERF_SEL` closes.
- The file-level include guard closes after line 4750, outside this requested range.
- Field-level bit placement for most values requires `gfx_8_0_sh_mask.h`; this chunk alone does not reveal which register fields consume each enum.
- Address-level behavior requires `gfx_8_0_d.h` and the relevant C consumers. This chunk contains encodings and selector values, not MMIO offset definitions or access sequencing.


### chunk_42e36e8cec15_0002 lines 4751-6858

# Chunk Research: chunk_42e36e8cec15_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_enum.h`
Line range: 4751-6858

## Scope

This chunk is the closing slice of the generated GFX 8.0 enum header. It begins inside the already-open `TCC_PERF_SEL` enum with `TCC_PERF_SEL_CLIENT121_REQ` through `TCC_PERF_SEL_CLIENT127_REQ`, closes that enum at line 4758, then defines the remainder of the header's hardware enum API through the closing `#endif /* GFX_8_0_ENUM_H */` at line 6858.

The range is declaration-only C content. It contains no functions, structs, executable statements, or runtime initialization. It defines 106 complete `typedef enum` blocks in this chunk, one visible macro (`GSTHREADID_SIZE`), and about 1,892 enum constants in the requested line range. These constants encode GFX8 hardware field values for texture/cache performance counters, vertex/geometry/tessellation setup, draw dispatch metadata, surface layout and formats, debug block addressing, generic perfmon modes, cache/memory policy fields, and memory power controls.

## APIs And Data Defined

- Continuation of `TCC_PERF_SEL` tail: lines 4751-4758 finish the client-request selector range through client 127. The enum declaration itself starts before this chunk.
- Texture/cache performance selection enums:
  - `TCA_PERF_SEL` maps TCA/TCC crossbar events such as forced holes, TCC requests, double arbitration, and crossbar stalls.
  - `TA_TC_ADDR_MODES`, `TA_PERFCOUNT_SEL`, `TD_PERFCOUNT_SEL`, and `TCP_PERFCOUNT_SELECT` expose texture address/data/TCP performance counter selector values for FIFO busy cycles, image/buffer/flat wavefronts, coalescing, format-specific traffic, TCC request classes, ATC/GATCL1 events, stalls, latency, XNACK, and clock-gating state.
  - `TCP_CACHE_POLICIES`, `TCP_CACHE_STORE_POLICIES`, `TCP_WATCH_MODES`, `TCP_DSM_DATA_SEL`, and `TCP_DSM_SINGLE_WRITE` provide small field domains for TCP cache behavior, watchpoint mode, DSM output selection, and single-write enable.
- VGT/IA/WD graphics pipeline enums:
  - `VGT_OUT_PRIM_TYPE`, `VGT_DI_PRIM_TYPE`, source/index/major-mode enums, `VGT_EVENT_TYPE`, DMA swap/buffer/index modes, outpath/group conversion/GS/tessellation/stage-enable enums, and read/distribution policy values.
  - `VGT_PERFCOUNT_SELECT`, `IA_PERFCOUNT_SELECT`, and `WD_PERFCOUNT_SELECT` define performance counter event IDs for vertex/geometry/tessellation flow, PA/SPI handoff, cache hits, busy/stall/starvation events, DMA latency bins, and WD draw/tessellation events.
  - `WD_IA_DRAW_TYPE` and `WD_IA_DRAW_SOURCE` classify draw metadata source/type values.
- Surface, tiling, and addressing enums:
  - `SurfaceEndian`, `ArrayMode`, `PipeTiling`, `BankTiling`, `GroupInterleave`, `RowTiling`, `BankSwapBytes`, `SampleSplitBytes`, `NumPipes`, `PipeInterleaveSize`, `BankInterleaveSize`, `NumShaderEngines`, `ShaderEngineTileSize`, `NumGPUs`, `MultiGPUTileSize`, `RowSize`, and `NumLowerPipes`.
  - Later address-library style enums include `TileType`, `NonDispTilingOrder`, `MicroTileMode`, `TileSplit`, `SampleSplit`, `PipeConfig`, `NumBanks`, `BankWidth`, `BankHeight`, `BankWidthHeight`, and `MacroTileAspect`.
- Debug block ID enums:
  - `DebugBlockId` is a GFX8 debug-client block map with dense IDs for DBG, VMC, memory controllers, video blocks, CB/DB/TCC/TCP/TA/TD groups, CP/CPC/CPG/CPF, RLC, GRBM, display-related clients, and reserved slots.
  - `DebugBlockId_OLD` exposes a legacy block-ID map.
  - `DebugBlockId_BY2`, `DebugBlockId_BY4`, `DebugBlockId_BY8`, and `DebugBlockId_BY16` provide downsampled/coarser debug block maps.
- Format and render-state enums:
  - `ColorTransform`, `CompareRef`, `ReadSize`, `DepthFormat`, `ZFormat`, `StencilFormat`, `CmaskMode`, `QuadExportFormat`, `QuadExportFormatOld`, `ColorFormat`, `SurfaceFormat`, `BUF_DATA_FORMAT`, `IMG_DATA_FORMAT`, `BUF_NUM_FORMAT`, and `IMG_NUM_FORMAT`.
  - These include color/depth/stencil surface formats, buffer/image data formats, block compression formats, FMASK formats, SRGB/numeric interpretation, CMASK clear/alpha states, export packing modes, and depth/stencil compare references.
- Memory and performance-control enums:
  - `GATCL1RequestType`, `TCC_CACHE_POLICIES`, `MTYPE`, `PERFMON_COUNTER_MODE`, `PERFMON_SPM_MODE`, `SurfaceTiling`, `SurfaceArray`, `ColorArray`, `DepthArray`, `ENUM_NUM_SIMD_PER_CU`, `MEM_PWR_FORCE_CTRL`, `MEM_PWR_FORCE_CTRL2`, `MEM_PWR_DIS_CTRL`, `MEM_PWR_SEL_CTRL`, and `MEM_PWR_SEL_CTRL2`.
  - `MTYPE` is directly useful for memory-type fields such as non-coherent, coherent, uncached, and related GFX8 memory policy encodings. `PERFMON_*` values are generic selector modes for counters and streaming performance monitor output.
- `#define GSTHREADID_SIZE 0x2` appears at line 5686 between WD/IA draw source and `SurfaceEndian`.

## Control Flow

This chunk has no local control flow. Its effect is indirect: consumers include the header, select one of these enum constants, shift it into a register bitfield using matching `*_SHIFT`/`*_MASK` definitions, and then write the composed value into GPU-visible state.

The direct in-tree include users visible from this repository are:

- `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_vi.c`, which includes `gca/gfx_8_0_enum.h` with `gca/gfx_8_0_sh_mask.h` and uses `MTYPE_UC`/`MTYPE_NC` to choose default and alternate aperture memory types before shifting them into `SH_MEM_CONFIG`.
- `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_vi.c`, which includes the same enum and mask headers and uses `MTYPE_UC` and queue memory-type values while composing MQD/HQD control words.

The typical consuming flow is:

1. VI/GFX8 code includes this generated enum header and a matching register mask/shift header.
2. Driver logic chooses an enum value based on API state, queue type, cache policy, format, tiling mode, perf counter target, or debug block.
3. The enum numeric value is shifted into a hardware register field or written as a selector to a performance/debug register.
4. Hardware interprets the value according to the GFX8 register contract.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants become compile-time hardware ABI data. They influence GPU state only when used by other code to program registers or memory descriptors.
- Visible state domains represented here include texture-address/data/cache performance counters, TCP cache policies/watch modes, VGT primitive assembly and shader-stage routing, IA/WD draw setup, surface tiling metadata, image/buffer/color/depth/stencil formats, debug block selection, GATCL1 request type, TCC cache policy, memory type, perfmon counter mode, streaming perfmon mode, and memory power control state.
- Because this is C, enum tags, typedef names, and enumerator identifiers are global to translation units that include the header. The values are not namespaced beyond their textual prefixes.
- Many enums are intended to match fixed register field widths. For example several small domains are 1-4 bit encodings, while large perf counter/debug selector enums extend across many hexadecimal values.

## Dependencies

- The include guard and license/header opening are outside this range; the closing guard is inside this range at line 6858.
- The matching field definitions live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_sh_mask.h`; this chunk defines values, while that header defines where those values are placed in registers.
- Direct VI KFD consumers include `kfd_device_queue_manager_vi.c` and `kfd_mqd_manager_vi.c`. They combine these enum values with queue, aperture, and MQD state.
- Related generated enum headers such as `gmc_8_1_enum.h`, `soc21_enum.h`, `soc24_enum.h`, and `navi10_enum.h` define similarly named or identical enum domains for other ASIC generations. They are comparison points, not substitutes for the GFX8 values in this file.
- Correct behavior also depends on GFX8 register offset headers and MMIO/MQD write paths outside this chunk. This header provides symbolic field values, not register addresses or write helpers.

## Risks And Invariants

- Numeric values are hardware ABI. Changing a constant can compile cleanly while programming the wrong selector, surface format, cache policy, debug block, or memory type.
- The requested range begins mid-enum. Any chunk-local parser that expects every visible enumerator to be inside a visible `typedef enum` opener must special-case the `TCC_PERF_SEL` continuation at lines 4751-4758.
- The requested range ends with the file's closing include guard. There is no later chunk to repair syntax after line 6858; this final chunk must preserve the closing `#endif`.
- These enum names are broad and generated. Including multiple ASIC enum headers in the same C translation unit can create typedef/enumerator name collisions for generic names such as `SurfaceFormat`, `MTYPE`, `PERFMON_COUNTER_MODE`, `DebugBlockId`, or `ARRAY_*`.
- Reserved values are intentional placeholders. Removing or renumbering `RESERVED_*` entries would shift later values and break hardware field compatibility.
- Duplicate semantic concepts across old/new maps are intentional, especially `DebugBlockId` versus `DebugBlockId_OLD` and the `BY2/BY4/BY8/BY16` variants. They should not be deduplicated as normal software cleanup.
- Format enums with similar names are not interchangeable. `ColorFormat`, `SurfaceFormat`, `BUF_DATA_FORMAT`, and `IMG_DATA_FORMAT` have overlapping values but different hardware field contracts and valid ranges.
- `MTYPE_NC_NV`, `MTYPE_NC`, `MTYPE_CC`, and `MTYPE_UC` are small numeric encodings used in memory-policy fields. A wrong value can affect coherency, cacheability, or user queue behavior.
- Performance counter selector enums contain hardware-event IDs, not software counters. They should remain aligned with ASIC documentation and matching perfmon register programming.

## Unresolved Cross-Chunk References

- The declaration start and earlier values of `TCC_PERF_SEL` are in the previous chunk. This chunk only sees client request IDs 121-127 and the closing brace.
- The file's include guard opening, license, and all earlier GFX8 enum domains are outside this chunk.
- Actual register fields that consume these values are in matching `gfx_8_0_sh_mask.h` and register offset headers, not in this chunk.
- Runtime users beyond the direct VI KFD include sites may receive these constants through generated register programming tables or architecture-specific code paths outside this requested range.
- The generator or ASIC register database that produced the enum order, reserved slots, and old/new debug block maps is not visible here, so the authoritative reason for gaps and aliases remains external.

