# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_54738f8b368b_0001: lines 1-2418
- chunk_2c89902d0790_0002: lines 2419-4817
- chunk_f3d19500cd16_0003: lines 4818-7183
- chunk_430c2a4d27a8_0004: lines 7184-9641
- chunk_ff165443d5b2_0005: lines 9642-12165
- chunk_b144216174c9_0006: lines 12166-14711
- chunk_7f3c0d0154b4_0007: lines 14712-17184
- chunk_1b590a14e6b7_0008: lines 17185-19730
- chunk_6bde979d9b3d_0009: lines 19731-22335
- chunk_3438d55d33fa_0010: lines 22336-24780
- chunk_cd17cd7fb881_0011: lines 24781-27135
- chunk_d354d2ea00d6_0012: lines 27136-29732
- chunk_1c0bfb174b2d_0013: lines 29733-30033

## Synthesized Findings

### chunk_54738f8b368b_0001 lines 1-2418

# Chunk Research: chunk_54738f8b368b_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`
Line range: 1-2418

## Scope

This chunk is the first 2,418 lines of the AMD GC 9.0 shader/register field mask header. It is a generated-style C preprocessor interface, not executable driver logic. The file starts with the AMD/MIT license block, opens `_gc_9_0_SH_MASK_HEADER`, and then exposes register bitfield constants as `#define` macros.

Within this range there are 2,173 `#define` entries. Almost all follow the naming convention:

`<REGISTER>__<FIELD>__SHIFT`

`<REGISTER>__<FIELD>_MASK`

The chunk covers the start of the file through the beginning of `SQC_DSM_CNTLB`. It does not include the closing include guard and stops in the middle of that register's field list. The next source lines continue with additional `SQC_DSM_CNTLB` masks and then `SQC_DSM_CNTL2`.

## API Surface

The exported API is a collection of preprocessor macros used by AMDGPU, KFD, powerplay, and related GC 9.0 code to compose, mask, and decode memory-mapped register values.

Major visible groups:

- Header identity at lines 1-22: copyright/license and include guard `_gc_9_0_SH_MASK_HEADER`.
- GCEA error-detection counters at lines 24-80: `GCEA_EDC_CNT` and `GCEA_EDC_CNT2` define two-bit SEC/DED/SED counter fields for DRAM, GMI, page, tag, command, data, and MAM memories.
- `gc_cppdec2` at lines 81-120: CP front-end/back-end EDC count registers such as `CPF_EDC_TAG_CNT`, `CPF_EDC_ROQ_CNT`, `CPG_EDC_TAG_CNT`, `CPG_EDC_DMA_CNT`, `CPC_EDC_SCRATCH_CNT`, `CPC_EDC_UCODE_CNT`, and DC EDC count registers.
- `gc_grbmdec` at lines 124-570: GRBM control, status, soft reset, clock gating, trap, error, interrupt, virtualization, scratch, RSMU, and UTCL2 invalidation field definitions.
- `gc_cpdec` at lines 575-1363: command processor status, busy/stall state, MEC/ME controls, read/write pointer helpers, ROQ/STQ/MEQ/CEQ thresholds and availability, interrupt debug state, and instruction pointer/header dump fields.
- `gc_padec` at lines 1364-2060: graphics front-end and primitive assembly fields for VGT, IA, WD, PA_CL, PA_SC, binner event/performance counters, FIFO sizing, UTCL1 controls/status, shader array configuration, DMA controls, tile steering, and DSM controls.
- `gc_sqdec` at lines 2061-2418: shader queue and scalar instruction/cache fields including `SQ_CONFIG`, `SQC_CONFIG`, `LDS_CONFIG`, wave priority, register credits, FIFO sizing, DSM control, runtime config, shader memory bases/config, shader rate config, interrupt controls, SQ UTCL1 controls/status, trap memory addresses, and the start of SQC DSM registers.

Representative high-density registers in this chunk:

- `CP_CPF_BUSY_STAT`: 62 macros.
- `PA_SC_ENHANCE`: 60 macros.
- `CP_STALLED_STAT2`: 58 macros.
- `CP_CPC_BUSY_STAT`: 56 macros.
- `GRBM_STATUS2`: 50 macros.
- `GRBM_STATUS`: 48 macros.
- `SQ_CONFIG`: 40 macros.
- `SQ_UTCL1_CNTL1`: 34 macros.

This header does not define register addresses. It must be paired with `gc_9_0_offset.h` for `mm*` register offsets and base indices, and often with generated defaults or driver-specific register access helpers.

## Control Flow

There is no C control flow in this chunk: no functions, loops, branches, inline helpers, structs, enums, or variable definitions.

The effective compile-time flow is:

1. A driver source includes this header, usually with GC 9.0 offset/default headers.
2. C preprocessor macro substitution exposes constants for a specific register field's shift and mask.
3. Driver code reads or writes a 32-bit register using an `mm*` address from a companion offset header.
4. The field value is extracted with `value & FIELD_MASK`, shifted by `FIELD__SHIFT`, or inserted by shifting a value and masking it.

Runtime behavior depends on the call sites, not on this file. For example, status polling code can test `GRBM_STATUS__GUI_ACTIVE_MASK`, `GRBM_STATUS2__RLC_BUSY_MASK`, `CP_BUSY_STAT__*`, or `SQ_UTCL1_STATUS__FAULT_DETECTED_MASK`, while initialization code can compose control values for `GRBM_SOFT_RESET`, `CP_ME_CNTL`, `PA_UTCL1_CNTL1`, or `SQ_CONFIG`.

## State

The state represented here is hardware register layout state for GC 9.0, not software-owned mutable state.

Important categories of encoded state:

- Error count state: GCEA, CPF, CPG, CPC, and DC EDC counters distinguish SEC, DED, SED, ROQ, scratch, ucode, tag, command, data, page, and GMI/MAM memory error classes.
- Global graphics state: GRBM status and status-per-SE registers encode command FIFO availability, request pending flags, GUI activity, CP/CPF/CPC/CPG busy bits, RLC/TC/TCC/UTCL2/EA/RMI activity, primitive pipe activity, and GUI cleanliness.
- Reset and clock state: GRBM soft reset, CGTT clock control, GFX clock enable, wait-idle, DSM bypass, power request/response, and RSMU configuration fields.
- Command processor state: CPC/CPF/CP status, busy and stalled-stat registers expose ME/MEC/PFP/CE pipeline activity, ring and indirect-buffer queue state, command queues, ROQ/STQ/MEQ occupancy and thresholds, preemption, halt, and debug/header/instruction-pointer observations.
- Geometry/front-end state: VGT, IA, WD, PA_CL, and PA_SC fields describe FIFO depths, DMA primitive control, cache invalidation, primitive/shader array config, buffer resources, binning event counters, sideband delay, tile steering, and rasterizer/front-end status.
- Address translation/cache state: WD/IA/PA/SQ UTCL1 controls and statuses expose invalidate VMID/all-VMID toggles, retry/fault/PRT detection, FIFO/cache sizing reduction, response/fault behavior, line valid, force miss/snoop/in-order behavior, and page prefetch/fragmentation settings.
- Shader/SQ state: `SQ_CONFIG`, `SQC_CONFIG`, `LDS_CONFIG`, `SQ_REG_CREDITS`, `SQ_FIFO_SIZES`, shader memory bases/config, shader rate config, interrupt mask/message control, TBA/TMA trap-memory address fields, and DSM error-injection/single-write controls.

Many fields are one-bit flags, while others are packed multi-bit fields. The mask constants are authoritative for width; the shift constants are authoritative for positioning. The `L` suffix on masks makes many constants typed as long integer literals in C expressions.

## Dependencies

Direct dependencies are implicit rather than expressed with `#include` directives in this chunk.

Known local users of this header include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v9_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v9.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_arcturus.c`
- `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v9.c`
- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h`

Companion generated headers are required for complete register access:

- `gc_9_0_offset.h` supplies `mm*` register offsets and base indices for the same register names.
- `gc_9_0_default.h` supplies default reset/init values for some registers.
- Other ASIC-generation mask headers such as `gc_9_1_sh_mask.h`, `gc_10_1_0_sh_mask.h`, and older `gca/gfx_*_sh_mask.h` provide similar names with generation-specific field placement. Call sites must include the correct ASIC header.

The runtime dependencies are AMD GPU hardware blocks: GRBM, CP/CPC/CPF/CPG/MEC/PFP/CE, VGT, IA, WD, PA_CL/PA_SC, SQ/SQC/LDS, UTCL1/UTCL2, EA/RMI/TC/TCC, RLC, and RSMU.

## Risks

- Hardware contract risk: changing any mask or shift changes how the driver interprets or programs GC 9.0 registers. A one-bit error can cause incorrect reset, idle detection, queue management, VM invalidation, error handling, or shader configuration.
- Cross-generation risk: many macro names also exist in GC 9.1, GC 10.x, and GFX 6/7/8 headers with similar but not always identical bit placement. Reusing a mask from the wrong generation is unsafe.
- Address/mask pairing risk: this file only defines bit fields. Correct use also requires the matching `mm*` register offset from `gc_9_0_offset.h`. Pairing a GC 9.0 mask with a different offset header can silently target the wrong field.
- Multi-bit field risk: fields such as FIFO depths, thresholds, VMID selectors, retry timers, shader rate, resource sizes, and queue availability require shifting and masking. Treating them as boolean flags loses information or writes invalid values.
- Status polling risk: busy/stall/status bits are often used in wait loops. Incorrect interpretation can cause premature completion, hangs, or false timeout reporting.
- Reset/clock risk: `GRBM_SOFT_RESET`, clock-gating, power-control, and DSM bypass fields can affect broad hardware blocks. Accidental writes can disrupt command processing or graphics operation.
- VM/UTCL1 risk: invalidate, fault, retry, force-miss, force-snoop, and page-fragment fields participate in GPUVM behavior. Incorrect programming can create stale translations or fault-handling regressions.
- Generated-file risk: manual edits may be overwritten by register-header regeneration and can diverge from AMD register specifications.
- Chunk-boundary risk: line 2418 ends inside `SQC_DSM_CNTLB`; this chunk alone does not show the complete field set for that register.

## Unresolved Cross-Chunk References

- `SQC_DSM_CNTLB` starts at line 2408 and continues past this chunk. Lines after 2418 include the remaining `SQC_DSM_CNTLB` shift/mask definitions for data hit/miss/dirty/bank fields and then `SQC_DSM_CNTL2`.
- The include guard opened at line 21 is not closed in this range. Later chunks are needed to see the rest of the header and the final `#endif`.
- The chunk begins at the file start, so there is no prior chunk dependency for earlier definitions.
- Complete SQ/SQC DSM error-injection analysis needs the next chunk because `SQC_DSM_CNTL`, `SQC_DSM_CNTLA`, and the partial `SQC_DSM_CNTLB` here are followed by related `SQC_DSM_CNTL2` controls.
- Full GC 9.0 register research also needs companion chunks for later address blocks and companion files such as `gc_9_0_offset.h` and `gc_9_0_default.h`; this chunk alone gives field layout, not register addresses or defaults.


### chunk_2c89902d0790_0002 lines 2419-4817

# Chunk Research: chunk_2c89902d0790_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`
Line range: 2419-4817

## Scope

This chunk is a middle slice of the generated AMD GC 9.0 shader/register field mask header. It exports C preprocessor constants for register bit positions and masks. The range starts inside the `SQC_DSM_CNTLB` field list and ends inside the `GDS_EDC_OA_DED` field list.

The content is data-only. It defines 2,181 `#define` macros in this range: 1,086 `__SHIFT` macros and 1,095 `_MASK` macros. There are no functions, structs, enums, inline helpers, conditionals, loops, or executable C statements.

## APIs And Data Defined

The exported API is the set of macro names of the form `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Consumers use these macros with register read/write helpers or field packing helpers to construct and decode 32-bit MMIO register values for GC 9 ASICs.

Visible register families include:

- `SQC_DSM_CNTLB`, `SQC_DSM_CNTL2`, `SQC_DSM_CNTL2A`, and `SQC_DSM_CNTL2B`: scalar query/cache DSM error injection, single-write enable, injection delay, and instruction/data FIFO/RAM target fields.
- `SQC_EDC_FUE_CNTL`, `SQC_EDC_CNT2`, and `SQC_EDC_CNT3`: SQC fatal uncorrectable error flags/enables and SEC/DED/SED counters for instruction/data bank A/B structures and UTCL1/FIFO paths.
- `SQ_REG_TIMESTAMP`, `SQ_CMD_TIMESTAMP`, `SQ_IND_INDEX`, `SQ_IND_DATA`, `SQ_CMD`, `SQ_TIME_HI`, and `SQ_TIME_LO`: shader queue timestamp, command, indirect index/data, and timer fields. `SQ_IND_INDEX` is a direct wave/register addressing interface with `WAVE_ID`, `SIMD_ID`, `INDEX`, `THREAD_ID`, `FORCE_READ`, `AUTO_INCR`, and `PEND` bits.
- `SQ_DS_*`, `SQ_EXP_*`, `SQ_FLAT_*`, `SQ_GLBL_*`, `SQ_INST`, `SQ_MIMG_*`, `SQ_MTBUF_*`, `SQ_MUBUF_*`, `SQ_SCRATCH_*`, `SQ_SMEM_*`, `SQ_SOP*`, `SQ_VINTRP`, `SQ_VOP*`, `SQ_VOP_DPP`, and `SQ_VOP_SDWA*`: decoded shader instruction word fields for DS, export, flat/global memory, image/buffer, scalar, vector, DPP, and SDWA instruction formats.
- `SQ_LB_*`: SQ load-balancer counter control, data, selector, and per-CU counter fields.
- `SQ_EDC_*` and `SQ_EDC_FUE_CNTL`: shader core EDC SEC/DED counters, error info, block FUE flags, and FUE interrupt enables.
- `SQ_THREAD_TRACE_WORD_*`: packed thread-trace decode words for common/event/inst/issue/misc/perf/reg/timestamp/wave records, including continuation words for PC, userdata, perf, and timestamp data.
- `SQ_BUF_RSRC_WORD*`, `SQ_IMG_RSRC_WORD*`, `SQ_IMG_SAMP_WORD*`, `SQ_FLAT_SCRATCH_WORD*`, and `SQ_M0_GPR_IDX_WORD`: buffer/image/sampler resource descriptor fields, flat scratch base/size fields, and M0 GPR index fields.
- `SQC_ICACHE_UTCL1_CNTL*`, `SQC_DCACHE_UTCL1_CNTL*`, and `SQC_*_UTCL1_STATUS`: SQC instruction/data UTCL1 cache behavior, address-clamp mode, invalidation behavior, ATC/L1 policy fields, and status bits.
- `gc_shsdec` address block: `SX_DEBUG_BUSY*`, `SX_DEBUG_1`, `SPI_PS_MAX_WAVE_ID`, `SPI_START_PHASE`, `SPI_GFX_CNTL`, `SPI_DEBUG_READ`, `SPI_DSM_CNTL*`, `SPI_EDC_CNT`, `SPI_DEBUG_BUSY`, `SPI_CONFIG_PS_CU_EN`, wavefront lifetime control/limits/status, SPI load-balancer/debug data, static CU masks, GDS credits, SX export/scoreboard buffer sizes, CSQ wave active counts, trap-screen base/mask/GPR registers, and BCI/SPIS debug reads.
- `gc_tpdec` address block: `TD_CNTL`, `TD_STATUS`, `TD_DSM_CNTL*`, `TD_SCRATCH`, `TA_CNTL`, `TA_CNTL_AUX`, `TA_STATUS`, and `TA_SCRATCH` fields for texture data/address control, status, error injection, determinism disables, anisotropy behavior, and busy/FIFO status.
- `gc_gdsdec` address block: `GDS_CONFIG`, `GDS_CNTL_STATUS`, `GDS_ENHANCE2`, `GDS_PROTECTION_FAULT`, `GDS_VM_PROTECTION_FAULT`, `GDS_EDC_CNT`, `GDS_EDC_GRBM_CNT`, and the beginning of `GDS_EDC_OA_DED`.

## Control Flow

There is no runtime control flow in this chunk. The only order is textual: generated register comment, followed by one or more `__SHIFT` macros, followed by corresponding `_MASK` macros for that register.

The indirect consuming flow is:

1. A GC 9 driver source includes `gc_9_0_offset.h`, `gc_9_0_sh_mask.h`, and sometimes `gc_9_0_default.h`.
2. Driver code selects a register offset from the offset header.
3. It builds or decodes a 32-bit value using these shift/mask macros, usually through `REG_SET_FIELD`, `REG_GET_FIELD`, explicit shift/or expressions, or direct mask tests.
4. The value is written to or read from GC hardware through MMIO helpers such as `RREG32`, `WREG32`, `SOC15_REG_OFFSET`, or KFD/amdgpu register access wrappers.

Concrete control-flow use visible for this chunk is wave-register inspection in `amdgpu/gfx_v9_0.c`, where `SQ_IND_INDEX__WAVE_ID__SHIFT`, `SQ_IND_INDEX__SIMD_ID__SHIFT`, `SQ_IND_INDEX__INDEX__SHIFT`, `SQ_IND_INDEX__THREAD_ID__SHIFT`, `SQ_IND_INDEX__FORCE_READ_MASK`, and `SQ_IND_INDEX__AUTO_INCR_MASK` are combined before reading `SQ_IND_DATA`.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. It creates compile-time constants only.

State affected by consumers includes:

- SQC and SQ error-injection and EDC/FUE accounting state through DSM and EDC fields.
- Shader wave/register debug state through `SQ_IND_INDEX`, `SQ_IND_DATA`, `SQ_CMD`, and timestamp/timer registers.
- Instruction decode and trace interpretation state in tooling or debug paths through `SQ_*` instruction-format and `SQ_THREAD_TRACE_WORD_*` field layouts.
- Resource descriptor interpretation for buffer, image, sampler, and flat scratch descriptors.
- UTCL1 cache/TLB configuration and status interpretation for SQC instruction and data paths.
- SPI/SX shader-processor state, including debug-busy status, wave lifetime tracking, CU enable/static masks, GDS credits, export/scoreboard sizing, CSQ active wave counts, and trap-screen address/mask limits.
- Texture pipe state for TD/TA control, error injection, determinism controls, and busy/FIFO status.
- GDS status, protection fault reporting, VM protection fault reporting, EDC counters, and the beginning of ordered-append DED reporting.

Because masks encode hardware-visible bit ownership, a wrong macro can preserve, clear, or set the wrong hardware field even when the C expression compiles cleanly.

## Dependencies

- Matching register offsets are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_offset.h`.
- Matching reset/default values are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_default.h`.
- Direct include users of `gc_9_0_sh_mask.h` visible in this tree include:
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_0.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v9.c`
  - `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v9.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_0.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v9_0.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_arcturus.c`
  - `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h`
- Several macro names in this chunk also exist in later GC generations, so cross-generation files such as `gfx_v10_0.c`, `gfx_v11_0.c`, and `gfx_v12_*.c` use analogous `SQ_IND_INDEX` fields from their own generation headers. That pattern confirms the intended usage but is not a GC9 dependency.

## Risks And Invariants

- The file is generated hardware contract data. Manual edits to numeric shifts or masks can introduce silent MMIO misprogramming with no compiler warning.
- Shift and mask pairs must stay consistent. The line range has an uneven count because it starts and ends inside register definitions; this is a chunk-boundary artifact, not necessarily a source-file error.
- Repeated indexed families must keep exact numbering and width conventions, such as `SQ_DS_0/1`, `SQ_EXP_0/1`, `SQ_MIMG_0/1`, `SQ_BUF_RSRC_WORD0-3`, `SQ_IMG_RSRC_WORD0-7`, `SQ_IMG_SAMP_WORD0-3`, `SPI_WF_LIFETIME_LIMIT_0-9`, `SPI_WF_LIFETIME_STATUS_0-20`, and `SPI_CSQ_WF_ACTIVE_COUNT_0-7`.
- Several logical views share the same underlying register offsets in the offset header, especially `SQ_THREAD_TRACE_WORD_*` entries. Consumers must pick the field layout matching the trace record type, not just the numeric address.
- Many masks occupy high bits (`0x80000000L`, `0xFFFF0000L`, `0xFFFFFFFFL`) or reserved/unused fields. Treating those as signed integers or clearing reserved bits without following hardware docs can change behavior.
- Debug, DSM, and EDC fields are operationally sensitive. Accidentally enabling error injection, changing injection delay, or altering FUE interrupt enables can create hard-to-diagnose GPU faults.
- Protection fault macros split cause bits from encoded IDs and addresses. Misinterpreting `SH_ID`, `CU_ID`, `SIMD_ID`, `WAVE_ID`, `VMID`, or `ADDRESS` fields can make diagnostics point at the wrong unit or VM.
- This header has no include-time assertions that masks are non-overlapping or match shifts. Validation depends on generator correctness and cross-checking against offset/default headers or ASIC documentation.

## Unresolved Cross-Chunk References

- The `SQC_DSM_CNTLB` register begins before line 2419. This chunk sees only its later shift fields and masks; earlier fields are in the previous chunk.
- `SQC_DSM_CNTLA` is immediately before this range and is structurally parallel to `SQC_DSM_CNTLB`; full SQC DSM interpretation requires the previous chunk.
- The `GDS_EDC_OA_DED` register continues after line 4817. This chunk includes its shifts and early masks, while the remaining masks and following `GDS_DSM_CNTL` fields are in the next chunk.
- Address-level interpretation requires `gc_9_0_offset.h`; this chunk names fields but not the MMIO addresses or base indices.
- Reset-value interpretation requires `gc_9_0_default.h`; this chunk says where bits live but not which values hardware starts with.
- The generator source or ASIC register database is not present in this chunk, so the authoritative meaning of reserved fields, unused masks, and hardware errata-sensitive fields remains external.


### chunk_f3d19500cd16_0003 lines 4818-7183

# Chunk Research: chunk_f3d19500cd16_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`
Line range: 4818-7183

## Scope

This chunk is a generated AMD GPU GC 9.0 register shift/mask header slice. It contains 2,187 `#define` constants and 171 `//` grouping comments. There are no functions, structs, executable statements, include directives, or local preprocessor conditionals in this range.

The chunk starts inside `GDS_EDC_OA_DED`: the first field shift, `GDS_EDC_OA_DED__ME0_GFXHP3D_PIX_DED__SHIFT`, is on line 4817 in the previous chunk, while this chunk begins at the second shift field. The chunk ends inside `VM_CONTEXT4_CNTL` after `PDE0_PROTECTION_FAULT_ENABLE_INTERRUPT__SHIFT`; the remaining shifts and all masks for that register continue after line 7183.

Visible address blocks are `gc_rbdec`, `gc_rmi_rmidec`, `gc_utcl2_atcl2dec`, `gc_utcl2_vml2pfdec`, and `gc_utcl2_vml2vcdec`. The pre-`gc_rbdec` lines complete GDS error/reporting and DSM controls from the prior address-block context.

## APIs And Data Contract

The exported API is a large set of C preprocessor constants for bitfield packing and extraction:

- `REGISTER__FIELD__SHIFT` gives the bit offset of `FIELD`.
- `REGISTER__FIELD_MASK` gives the already-positioned mask of `FIELD`.

Consumers are expected to combine these names through AMD register helper macros that token-paste register and field names, such as `REG_SET_FIELD`, `REG_GET_FIELD`, `REG_SET`, `REG_GET`, `SOC15_REG_FIELD_SHIFT`, or related generated-register helpers elsewhere in the driver. This chunk defines only field layout; paired address headers or register-index definitions provide the actual MMIO/indirect register addresses.

Representative fields include `DB_DEBUG__DEBUG_DEPTH_COMPRESS_DISABLE_MASK`, `GB_ADDR_CONFIG__NUM_PIPES_MASK`, `CB_HW_CONTROL__CM_CACHE_EVICT_POINT_MASK`, `RMI_GENERAL_STATUS__GENERAL_RMI_ERRORS_COMBINED_MASK`, `ATC_L2_CNTL__CACHE_INVALIDATE_MODE_MASK`, `VM_L2_PROTECTION_FAULT_STATUS__VMID_MASK`, and `VM_CONTEXT0_CNTL__ENABLE_CONTEXT_MASK`.

## Register Families Covered

The opening GDS portion covers on-chip global data share diagnostics and error injection:

- `GDS_EDC_OA_DED`, `GDS_EDC_OA_PHY_CNT`, and `GDS_EDC_OA_PIPE_CNT` expose SEC/DED counters or flags for ME, pipe, command RAM, data RAM, and pipe memory paths.
- `GDS_DSM_CNTL` and `GDS_DSM_CNTL2` expose DSM/irritator selection, single-write enables, error-injection enables, delay selection, and injection delay.
- `GDS_WD_GDS_CSB` exposes a watchdog counter field.

The `gc_rbdec` block is the largest visible block and covers depth buffer, render backend, graphics backend addressing, tile modes, color buffer hardware control, and render-backend redundancy:

- `DB_DEBUG`, `DB_DEBUG2`, `DB_DEBUG3`, and `DB_DEBUG4` define debug and disable knobs for depth/stencil compression, HiZ/HiS, fast Z/stencil paths, viewport optimization, cache behavior, quad/coherency behavior, clock/power debug paths, metadata handling, and surface synchronization.
- `DB_CREDIT_LIMIT`, `DB_WATERMARKS`, `DB_SUBTILE_CONTROL`, `DB_FREE_CACHELINES`, `DB_FIFO_DEPTH*`, `DB_MEM_ARB_WATERMARKS`, `DB_RMI_CACHE_POLICY`, and `DB_DFSM_*` define credits, watermarks, FIFO/cache depths, cache policy, watchdog, tiles/primitives in flight, and DFSM flush controls.
- `CC_RB_REDUNDANCY`, `CC_RB_BACKEND_DISABLE`, `GC_USER_RB_REDUNDANCY`, and `GC_USER_RB_BACKEND_DISABLE` define render-backend disable and redundancy fields.
- `GB_ADDR_CONFIG` and `GB_ADDR_CONFIG_READ` describe graphics-backend memory address decomposition fields such as pipe, bank, shader engine, RB, and tile dimensions.
- `GB_TILE_MODE0` through `GB_TILE_MODE31` and `GB_MACROTILE_MODE0` through `GB_MACROTILE_MODE15` define repeated tile/macro-tile mode field layouts.
- `CB_HW_CONTROL*`, `CB_HW_MEM_ARBITER_RD`, `CB_HW_MEM_ARBITER_WR`, and `CB_DCC_CONFIG` define color buffer cache eviction, blending/resolve optimization disables, arbitration weights, FIFO depths, DCC cache tags, and overwrite-combiner controls.

The `gc_rmi_rmidec` block covers RMI control, status, crossbar, UTCL1, scoreboard, clock, XNACK, and spare fields:

- `RMI_GENERAL_CNTL*` define burst, VMID bypass, XBAR mux, RB harvest, loopback, policy override, and error-mask fields.
- `RMI_GENERAL_STATUS` and `RMI_SUBBLOCK_STATUS*` expose combined error, busy, FIFO usage, underflow/overflow, and in-flight counters.
- `RMI_XBAR_CONFIG`, `RMI_XBAR_ARBITER_CONFIG`, and `RMI_XBAR_ARBITER_CONFIG_1` define mux overrides, arbiter modes, stall timers, round-robin weights, and RB read/write arbitration.
- `RMI_DEMUX_CNTL`, `RMI_UTCL1_CNTL1`, `RMI_UTCL1_CNTL2`, `RMI_UTC_UNIT_CONFIG`, `RMI_TCIW_FORMATTER*`, and `RMI_SCOREBOARD_*` define demux arbitration, UTCL1 queue/request behavior, TCIW formatting, scoreboard flush/invalidations, and VMID invalidation status.
- `RMI_UTC_XNACK_N_MISC_CNTL`, `RMI_UTCL1_STATUS`, `RMI_XNACK_DEBUG`, `RMI_CLOCK_CNTRL`, and `RMI_SPARE*` cover retry/XNACK, fault/retry/PRT detection, dynamic clock masks, and spare/debug bits.

The `gc_utcl2_atcl2dec` block covers ATC L2 translation-cache behavior:

- `ATC_L2_CNTL*` fields define translation read/write request counts, invalidate modes, default-page behavior, bank selection, cache update modes, VMID modes, wildcard references, ATS request credit, and invalidation delay.
- `ATC_L2_CACHE_DATA*` describe cache-entry valid bits, cached attributes, virtual page address high/low parts, and physical page address.
- `ATC_L2_STATUS*`, `ATC_L2_MISC_CG`, `ATC_L2_MEM_POWER_LS`, and `ATC_L2_CGTT_CLK_CTRL` expose busy/parity status, clock gating, memory light-sleep timing, and clock-control override fields.

The `gc_utcl2_vml2pfdec` block covers VM L2 cache, invalidation, protection faults, dummy-page faults, parity, ECC, and identity aperture fields:

- `VM_L2_CNTL*` fields define L2 cache enablement, fragment processing, endian swap modes, PDE/PTE cache behavior, split modes, queue sizing, identity access, invalidate modes, bank selection, cache update modes, force-miss toggles, partition counts, and MM active transaction limits.
- `VM_L2_STATUS`, `VM_DUMMY_PAGE_FAULT_*`, and `VM_L2_PROTECTION_FAULT_*` expose busy flags, page-fault controls, captured logical/physical fault addresses, fault status metadata, retry/no-retry fault interrupt controls, crash controls, and default physical page addresses.
- `VM_L2_CONTEXT1_IDENTITY_APERTURE_*` and `VM_L2_CONTEXT_IDENTITY_PHYSICAL_OFFSET_*` define logical page range and physical offset halves for identity mapping.
- `VM_L2_MM_GROUP_RT_CLASSES`, `VM_L2_BANK_SELECT_RESERVED_CID*`, `VM_L2_CACHE_PARITY_CNTL`, `VM_L2_*ECC_*`, and `VM_L2_CGTT_CLK_CTRL` define MM real-time class bits, reserved client-id bank selection, parity enable/force fields, ECC indices/counts, and clock-control fields.

The `gc_utcl2_vml2vcdec` block begins context-control metadata for `VM_CONTEXT0_CNTL` through the start of `VM_CONTEXT4_CNTL`. Contexts 0-3 are complete in this chunk; context 4 is partial. Each complete context-control group has the same layout: context enable, page table depth/block size, retry behavior, and per-fault interrupt/default controls for range, dummy page, PDE0, valid, read, write, and execute protection faults.

## Control Flow

There is no local control flow. Runtime behavior appears when other driver code includes this header and uses these constants to construct register read, write, or read-modify-write operations.

The typical external flow is:

1. Driver code selects a GC 9.0 hardware register address from a paired address header.
2. A register helper expands a register/field token into the `__SHIFT` and `_MASK` constants from this file.
3. The helper inserts or extracts a value using the mask and shift.
4. Hardware observes the resulting register write or returns status/counter bits on read.

Sequencing rules for cache invalidation, fault clearing, power/clock gating, parity/ECC injection, render-backend disable, tile-mode programming, or VM context enablement are not encoded here. Those rules must come from consumer code and hardware documentation.

## State And Semantics

This chunk describes hardware register state rather than software-owned state. Each macro maps a named register field to bit positions in a 32-bit register value, generally using `0x...L` masks.

Semantically important field classes visible in this chunk include:

- Debug and disable flags, especially in `DB_DEBUG*`, `CB_HW_CONTROL*`, and `VM_L2_CNTL*`, where setting a bit may bypass optimizations, force misses, change cache behavior, or disable synchronization paths.
- Counter and status fields, such as GDS EDC counters, RMI FIFO usage/busy/error fields, VM L2 ECC counters, and protection-fault status metadata.
- Address decomposition and tiling fields, including `GB_ADDR_CONFIG*`, `GB_TILE_MODE*`, and `GB_MACROTILE_MODE*`, which affect memory layout interpretation.
- Fault-control fields, including VM context per-fault interrupt/default bits and VM L2 protection-fault clear, retry, crash, default-address, and captured-address fields.
- Clock/power/light-sleep fields in ATC L2, VM L2, and RMI clock control.
- Spare/reserved fields that may be intended for bring-up, debug, or generated compatibility but are not self-describing.

The mask/shift pairs are a strict contract. For example, a multi-bit field such as `VM_L2_PROTECTION_FAULT_STATUS__CID_MASK` must be paired with its matching shift, and callers must avoid supplying values wider than the mask permits unless helper macros deliberately truncate.

## Dependencies

This chunk depends on the rest of `gc_9_0_sh_mask.h` for the file-level include guard, earlier and later register groups, and complete macro families that cross chunk boundaries. It also depends on generated GC 9.0 register address headers for the matching register offsets or indices; this file does not define `mm*`, `ix*`, or base-address constants.

Likely consumers are AMDGPU GC/GFX, VM, GDS, RMI, DB, CB, and register access code using generated ASIC register names. The naming convention matches AMD GPU helpers that assemble identifiers in the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` forms, so textual consistency is as important as numeric correctness.

The visible fields also depend on hardware semantics not present in the header: whether a field is read-only, write-only, write-one-to-clear, sticky, self-clearing, protected by reset sequencing, or safe to modify while the block is active cannot be determined from this chunk alone.

## Risks And Edge Cases

- The range starts after the first `GDS_EDC_OA_DED` shift field, so a chunk-local reader sees an incomplete register group unless the previous chunk is consulted.
- The range ends before `VM_CONTEXT4_CNTL` is complete, so context 4 appears to have only early shift definitions here. Its remaining shifts and all masks are in the next chunk.
- Generated bitfield headers are brittle under manual edits. A typo in a name breaks token-pasting helper expansion; a typo in a mask or shift can silently corrupt adjacent hardware fields.
- Some field names include `MASK` as part of the hardware field name, producing macros such as `RMI_GENERAL_CNTL__SKID_FIFO_0_OVERFLOW_ERROR_MASK_MASK`. Consumers must distinguish the generated field name from the final `_MASK` suffix.
- Several controls can disable caches, synchronization, fast paths, compression, parity checks, or backend units. Incorrect writes may cause severe performance loss, rendering errors, fault storms, hangs, or recovery paths.
- Fault-clear and fault-enable fields in `VM_L2_PROTECTION_FAULT_CNTL` and `VM_CONTEXT*_CNTL` likely require careful ordering with status reads and address capture. This header does not encode ordering.
- Full-width masks such as `0xFFFFFFFFL` for address halves or client-id masks require callers to manage 64-bit address composition externally.
- Repeated register families, especially `GB_TILE_MODE0-31`, `GB_MACROTILE_MODE0-15`, and `VM_CONTEXT0-4`, are easy to update inconsistently if generated output is hand-modified.
- Reserved/spare fields are visible and writable by name, but their safe values are not documented here.

## Unresolved Cross-Chunk References

- Previous chunk: `GDS_EDC_OA_DED__ME0_GFXHP3D_PIX_DED__SHIFT` and the `GDS_EDC_OA_DED` group start are immediately before line 4818.
- Previous chunk or earlier file context: the active address block for the opening GDS definitions is not introduced inside this line range.
- Next chunk: `VM_CONTEXT4_CNTL` continues after line 7183 with the remaining protection-fault shift fields and the corresponding masks.
- Next chunk likely continues the `VM_CONTEXT*_CNTL` repeated family for later VM contexts, so the full context-control coverage cannot be inferred from this chunk alone.
- Paired address/register-index definitions are outside this chunk, so the physical register locations for all fields remain unresolved here.
- Runtime consumers and programming sequences for DB/CB/RB, RMI, ATC L2, VM L2, and VM context controls are outside this chunk; this report can identify field metadata but cannot prove safe ordering or side effects.


### chunk_430c2a4d27a8_0004 lines 7184-9641

# Chunk Research: chunk_430c2a4d27a8_0004

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`
Line range: 7184-9641

## Scope

This chunk is a generated-style register field header segment for AMD GC 9.0 shader/memory/cache hardware. It contains preprocessor macros only: 2,137 `#define` entries, split between 1,066 `__SHIFT` macros and 1,073 `_MASK` macros. There are no C functions, structs, enums, runtime variables, or executable statements in this range.

The visible line range starts in the middle of the `VM_CONTEXT4_CNTL` register field list and ends in the middle of the `SPI_SHADER_PGM_RSRC2_VS` field list.

## APIs And Data Surface

The public API of this chunk is macro names consumed by AMDGPU register programming code. The naming convention is consistent:

- `<REGISTER>__<FIELD>__SHIFT` gives the least-significant bit position for a field.
- `<REGISTER>__<FIELD>_MASK` gives the bit mask for the same field.

Major macro groups visible in this chunk:

- `VM_CONTEXT4_CNTL` tail and complete `VM_CONTEXT5_CNTL` through `VM_CONTEXT15_CNTL` definitions. These expose per-VMID context enable, page table depth/block size, retry behavior, and protection-fault interrupt/default controls for range, dummy page, PDE0, valid, read, write, and execute faults.
- `VM_CONTEXTS_DISABLE`, with one disable bit per context 0-15.
- `VM_INVALIDATE_ENG0_*` through `VM_INVALIDATE_ENG17_*` groups, covering invalidate semaphores, requests, acknowledgements, and address range low/high registers. Request fields cover per-VMID invalidation, flush type, L2 PTE/PDE invalidation, L1 PTE invalidation, and protection fault status address clearing.
- `VM_CONTEXT0_*` through `VM_CONTEXT15_*` page table base/start/end address macros. Base address low/high fields are full 32-bit page-directory-entry halves; start/end fields expose low 32 logical page bits plus 4 high bits.
- `gc_utcl2_vmsharedpfdec` and `gc_utcl2_vmsharedvcdec` address blocks for MC VM apertures, MMIO/TOM/FB/AGP ranges, system aperture defaults, steering, reset request, HBM ranges, APT control, and MX L1 TLB control.
- `gc_tcdec` texture/cache block macros for TCP invalidation/status/control, channel steering, address config, credit/hash/EDC counters, TC L1/L2 load/store/atomic policy tables, TCI/TCC/TCA status/control/EDC/DSM/error-injection controls, and burst configuration.
- `gc_shdec` shader block macros for PS and VS program resource registers, shader program base registers, PS user data registers 0-31, late allocation, and the visible prefix of `SPI_SHADER_PGM_RSRC2_VS`.

## Control Flow

There is no runtime control flow. Inclusion of this header contributes constants to compilation units. Downstream control flow appears when driver code builds register values by shifting field values by `__SHIFT`, masking with `_MASK`, reading status bits, or polling acknowledgement/status fields such as `VM_INVALIDATE_ENGx_ACK`, `TCP_STATUS`, `TCI_STATUS`, and `TCC_WBINVL2`.

The logical programming sequences implied by the fields are:

- VM context setup: write `VM_CONTEXTx_CNTL`, page table base/start/end registers, and optionally `VM_CONTEXTS_DISABLE`.
- VM/TLB invalidate sequence: acquire/use `VM_INVALIDATE_ENGx_SEM`, write `VM_INVALIDATE_ENGx_REQ`, optionally bound invalidation with `VM_INVALIDATE_ENGx_ADDR_RANGE_*`, then poll `VM_INVALIDATE_ENGx_ACK`.
- Cache/TCP/TCC/TCA management: write invalidate/control registers, read busy/done/status/EDC counters, and configure cache policies or diagnostic/error-injection controls.
- Shader stage setup: write PS/VS program base and resource registers, then write PS user data payload registers.

## State

This chunk defines hardware register state bit layouts, not software state. The state represented includes:

- Per-VM context enablement, page table shape, fault retry policy, and fault response policy.
- VM invalidation engine semaphore, request, acknowledgement, and address-range state for engines 0-17.
- Per-context page table base/start/end address state for contexts 0-15.
- Memory controller and VM aperture state for MMIO, DRAM, framebuffer, AGP, HBM, system aperture, APT, and L1 TLB controls.
- Texture/cache state such as TCP busy flags, channel steering, cache hash/address config, credit limits, L1/L2 cache policies, volatile settings, TCC/TCA controls, EDC counters, and diagnostic/error-injection knobs.
- Shader PS/VS program resource state, program memory base fields, late allocation limit, and 32 PS user data registers.

All values are compile-time integer constants, mostly 32-bit masks with `L` suffixes. No storage is allocated by this chunk.

## Dependencies

This header segment depends on the C preprocessor and on consumers knowing the corresponding register addresses from sibling generated headers, typically `gc_9_0_sh.h` or related AMDGPU ASIC register address headers. The macros in this chunk only describe bit fields; they do not identify MMIO addresses by themselves.

Downstream users likely depend on common AMDGPU register helpers/macros to compose fields, such as shift/mask helper idioms and read/write register wrappers. Those helpers are outside this chunk.

The address block comments (`gc_utcl2_vmsharedpfdec`, `gc_utcl2_vmsharedvcdec`, `gc_tcdec`, `gc_shdec`) imply dependency on the larger generated register database layout. The comments are not consumed by C, but they group the API surface for readers and code generators.

## Risks

- The chunk boundaries split complete register definitions. `VM_CONTEXT4_CNTL` is missing its leading field shifts in this chunk, and `SPI_SHADER_PGM_RSRC2_VS` is missing trailing masks after `SO_EN_MASK`. Any per-chunk analysis or code generation must merge adjacent chunks before treating these registers as complete.
- Many register families are mechanically repeated across contexts or engines. A single typo in a generated mask/shift would be hard to catch visually because neighboring definitions are nearly identical.
- Several fields are control or diagnostic/error-injection fields (`*_ENABLE_ERROR_INJECT`, `*_IRRITATOR_*`, reset, invalidate, disable, protection fault controls). Incorrect use can affect cache coherency, VM fault behavior, or hardware diagnostic paths.
- Masks with high bits set, such as `0x80000000L`, rely on consumer code using unsigned-safe operations where needed. Signed `long` width and sign behavior can be a portability concern outside the kernel's expected build targets.
- The chunk has no semantic validation tying masks to shifts. Consumers must ensure field values are width-limited before shifting or composing register writes.

## Unresolved Cross-Chunk References

- Lines before 7184 contain the beginning of `VM_CONTEXT4_CNTL`, including its register comment and earlier `__SHIFT` fields (`ENABLE_CONTEXT`, `PAGE_TABLE_DEPTH`, and others). This chunk only sees the tail of that register.
- Lines after 9641 contain the rest of `SPI_SHADER_PGM_RSRC2_VS`, likely additional masks corresponding to visible shifts such as `EXCP_EN`, `PC_BASE_EN`, `DISPATCH_DRAW_EN`, `SKIP_USGPR0`, and `USER_SGPR_MSB`.
- Earlier/later chunks in the same file likely define related address macros and additional shader stages, VM context registers, and cache blocks needed to produce a complete per-file register map.
- Sibling register address headers are required to map these field masks to actual register offsets; this chunk alone cannot identify MMIO addresses.


### chunk_ff165443d5b2_0005 lines 9642-12165

# Chunk Research: chunk_ff165443d5b2_0005

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`
Line range: 9642-12165

## Scope

This chunk is a generated AMD GC 9.0 ASIC register field mask header segment. It contains C preprocessor constants only: no functions, structs, executable statements, or runtime branches. The visible API is a large set of `#define` symbols naming bit shifts and bit masks for shader-program registers, compute dispatch/program registers, and command-processor registers.

The line range begins in the middle of the `SPI_SHADER_PGM_RSRC2_VS` register definition, with only its trailing mask macros visible. It then covers complete or mostly complete shader user-data/resource blocks for VS/GS/ES/HS/LS/common shader state, compute setup and program-resource state, the `gc_cppdec` command-processor address block, and the beginning of the `gc_cppdec2` command-processor scheduler/doorbell block. The range ends in the middle of `CP_SD_CNTL`: only shifts through `WD_EN` are inside this chunk; later shifts and all masks are outside the requested range.

Within these 2,524 lines, there are 2,139 `#define` macros: 1,070 `__SHIFT` macros and 1,069 `_MASK` macros. The one-shift excess is caused by the partial `CP_SD_CNTL` block at the end.

## APIs And Register Families

The exported API is the macro namespace consumed by AMDGPU GC register programming code. Each field normally appears as:

- `<REGISTER>__<FIELD>__SHIFT` for the least-significant bit position.
- `<REGISTER>__<FIELD>_MASK` for the field bit mask.

Major visible families:

- Shader-stage user data and program resources. The chunk includes `SPI_SHADER_USER_DATA_VS_0..31`, `SPI_SHADER_USER_DATA_ES_0..31`, `SPI_SHADER_USER_DATA_LS_0..31`, and `SPI_SHADER_USER_DATA_COMMON_0..31`, each exposing a full 32-bit `DATA` field. It also includes program address/resource macros for GS/ES/HS/LS, such as `SPI_SHADER_PGM_LO_*`, `SPI_SHADER_PGM_HI_*`, `SPI_SHADER_PGM_RSRC1_GS`, `SPI_SHADER_PGM_RSRC2_GS`, `SPI_SHADER_PGM_RSRC2_GS_VS`, `SPI_SHADER_PGM_RSRC3_GS`, `SPI_SHADER_PGM_RSRC1_HS`, `SPI_SHADER_PGM_RSRC2_HS`, and `SPI_SHADER_PGM_RSRC3_HS`.
- Shader resource-control fields. These encode VGPR/SGPR counts, priority, float mode, privilege/debug/IEEE modes, CU grouping, trap/exception enables, scratch enable, user SGPR counts, LDS size, VGPR component count fields, late allocation, CU enable masks, wave limits, SIMD disable masks, and low-lock thresholds.
- Compute dispatch registers. `COMPUTE_DISPATCH_INITIATOR` defines dispatch launch/control bits such as shader enable, partial thread-group enable, ordered append controls, thread-dimension use, order mode, L1 invalidation bits, restore, and a reserved bit. Dimension/start/restart registers (`COMPUTE_DIM_*`, `COMPUTE_START_*`, `COMPUTE_RESTART_*`) expose full-width coordinate fields.
- Compute program and execution resources. `COMPUTE_PGM_LO/HI`, dispatch packet and scratch base address registers, `COMPUTE_PGM_RSRC1`, `COMPUTE_PGM_RSRC2`, `COMPUTE_RESOURCE_LIMITS`, `COMPUTE_STATIC_THREAD_MGMT_SE0..3`, `COMPUTE_TMPRING_SIZE`, `COMPUTE_MISC_RESERVED`, `COMPUTE_RELAUNCH`, wave restore address registers, `COMPUTE_USER_DATA_0..15`, and `COMPUTE_NOWHERE` define fields for program location, scratch/user SGPR behavior, TGID/TID fields, LDS sizing, VMID, wave/thread-group limits, CU masks, temporary ring sizing, relaunch payload/type bits, and user data.
- `gc_cppdec` command-processor definitions. This address block starts at line 10460 and includes debug/DFY controls and data registers, EOP queue timing, CPC MGCG sync timing, CPC interrupt metadata, virtualization status, GFX error reporting, UTCL1 controls/errors/status, AQL/SMM status, ring-buffer bases/control/pointers, write-pointer polling addresses, interrupt enable/status masks for main CP rings and ME1/ME2 pipes, priority counters, fatal/error controls, VMID/preempt controls, context controls, instruction-cache base/op controls, memory sleep/power controls, ECC first-occurrence fields, and EDC configuration.
- Ring and doorbell state. The CP ring families include `CP_RB0_*`, generic `CP_RB_*`, `CP_RB1_*`, `CP_RB2_*`, `CP_RB_DOORBELL_CONTROL`, doorbell range registers, active/status bits, VMID mappings, write/read pointers, and scheduler-specific `CP_RB_DOORBELL_CONTROL_SCH_0..7` in `gc_cppdec2`.
- Interrupt-control/status repetitions. `CP_INT_CNTL`, `CP_INT_STATUS`, `CP_INT_CNTL_RING0..2`, `CP_INT_STATUS_RING0..2`, `CP_ME1_PIPE0..3_INT_CNTL/STATUS`, `CP_ME2_PIPE0..3_INT_CNTL/STATUS`, `CPC_INT_CNTL`, `CPC_INT_STATUS`, `CP_ME1_INT_STAT_DEBUG`, `CP_ME2_INT_STAT_DEBUG`, `CP_MEC1_F32_INT_DIS`, and `CP_MEC2_F32_INT_DIS` expose largely repeated bit layouts for ECC, GPF, WRM timeout, privilege, opcode, timestamp, reserved-bit, generic interrupt, queue, dequeue, SUA violation, and EDC events.
- `gc_cppdec2` scheduler/MQD/status definitions. This block starts at line 12030 and includes scheduler doorbell controls for eight queues, doorbell-clear fields, GFX MQD control/base address fields, ring-buffer status, CPG/CPC/CPF UTCL1 status fields, and the partial `CP_SD_CNTL` enable-field block.

## Control Flow

There is no runtime control flow. The file's effective flow is declarative:

1. Comment lines name a register or address block.
2. One or more `__SHIFT` macros define bit positions for that register's fields.
3. Matching `_MASK` macros usually define the corresponding bit ranges.
4. Repeated hardware instances are represented by repeated macro families, not by generated loops in this file.

The ordering is semantically useful for humans and generator validation: shader-stage definitions precede compute definitions; compute definitions precede `gc_cppdec`; `gc_cppdec2` follows after the CP VMID status block. Consumers do not execute this order, but duplicate macro names or missing companion masks/shifts would affect preprocessing globally.

## State

This header does not own mutable runtime state. It contributes compile-time symbolic state to every translation unit that includes it.

Important encoded state includes:

- Bit layout of shader resource registers, including counts and enables for SGPR/VGPR allocation, LDS size, scratch, trap, exception, CU and SIMD selection, and shader-stage-specific component counts.
- Full-width user-data fields for graphics shader stages and compute dispatch.
- Compute execution geometry and scheduling state: dispatch dimensions, starts, restarts, thread counts, resource limits, static CU masks per shader engine, temporary ring sizes, dispatch IDs, thread-group IDs, relaunch payloads, and wave restore addresses.
- Command-processor ring state: RB bases, buffer sizes, read/write pointers, poll addresses, active flags, VMID mappings, priorities, doorbell offsets/ranges/hit bits, and MQD base/control fields.
- Fault, error, and interrupt state layouts: GFX error source bits, UTCL1 fault/retry/PRT fields, ECC first-occurrence metadata, fatal-error controls, interrupt enables/statuses across CP/CPC/ME/MEC instances, and F32 interrupt disable masks.
- Power and clock gating controls for CP engines and memory sleep controls.

Because these symbols are global preprocessor names, any wrong field width, shift, or mask silently changes how all users pack, clear, or test the affected hardware register field.

## Dependencies

This chunk depends on surrounding generated-header context:

- The include guard, file-generation metadata, earlier GC register families, and the start of `SPI_SHADER_PGM_RSRC2_VS` are outside this chunk.
- The numeric register offsets are not defined here; companion offset headers such as `gc_9_0_offset.h` or related generated headers are needed to locate the registers in MMIO/index space.
- Consumers need AMDGPU register access helpers and hardware register base logic to combine offsets with these masks/shifts.
- Hardware semantics, reset values, access permissions, write-one-to-clear behavior, privilege requirements, and side effects are not encoded in this mask header.
- The repeated CP interrupt/ring families depend on external code knowing which ME, pipe, ring, queue, scheduler, or VMID instance is being programmed.

## Risks And Edge Cases

- The chunk starts at line 9642 with trailing `SPI_SHADER_PGM_RSRC2_VS` masks but not the corresponding register comment, early shifts, or early masks. A per-file merge must connect this tail to the previous chunk.
- The chunk ends at line 12165 inside `CP_SD_CNTL`. The remaining `CP_SD_CNTL` shifts and all masks are in the following chunk, so standalone consumers of this report should treat that register as incomplete here.
- Field widths vary heavily even where names repeat. For example, program high-address fields often expose only low 8 or 16 bits, while low-address and user-data fields are commonly full-width. Manual assumptions that all `*_HI` or `DATA` fields share a width are unsafe.
- Similar interrupt layouts are repeated across `CP_INT_*`, ring-specific `CP_INT_*_RING*`, pipe-specific `CP_ME*_PIPE*_INT_*`, and CPC-specific registers, but the field names are not perfectly identical. `GCNTX_BUSY` appears in `CP_INT_STATUS_RING0`, while nearby families use `CNTX_BUSY`; this may be intentional generated naming and should not be normalized by hand.
- Some visible comments name registers with no fields in this range, such as `GC_PRIV_MODE` and `CP_CPF_DEBUG`. These may be intentionally empty/reserved in the generated database or may have definitions in other chunks.
- Several fields are named `RESERVED`, `RESERVED1`, `RESERVED2`, etc. The masks make those bits addressable, but driver code should avoid relying on reserved behavior unless another hardware document or existing driver path requires it.
- Doorbell, VMID, preempt, interrupt, UTCL1, ECC, and fatal-error fields can affect scheduling, fault handling, or GPU recovery. Incorrect masks here would be high-impact because they can route, suppress, or misinterpret hardware events.

## Unresolved Cross-Chunk References

- Previous chunk: the beginning of `SPI_SHADER_PGM_RSRC2_VS`, including its comment and shift definitions, plus any address-block context immediately before line 9642.
- Previous chunks: include guard, generated-file provenance, earlier shader/graphics register families, and any macros that pair conceptually with this chunk's shader-stage definitions.
- Next chunk: the remainder of `CP_SD_CNTL`, including enable bits after `WD_EN` and the masks for the fields that begin here.
- Other generated headers: register offsets, base indices, and possibly enum/value definitions needed to use these field masks safely.
- Driver call sites: actual AMDGPU code that writes these registers and applies these masks is outside this chunk; this report cannot determine which fields are active on each GC 9.0 ASIC variant.


### chunk_b144216174c9_0006 lines 12166-14711

# Chunk Research: chunk_b144216174c9_0006

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`  
Line range: 12166-14711

## Scope

This chunk is a generated AMD GC 9.0 register field mask header segment. It exposes preprocessor constants for register bit positions and bit masks across command processor control, shader processor input/debug, compute queue/HQD state, DIDT/CAC/EDC power controls, TCP watch/cache controls, GDS resource/context-switch controls, RAS signatures, and the beginning of gfx DB/PA/CB render-state fields.

The slice starts in the middle of `CP_SD_CNTL` and ends in the middle of `CB_SHADER_MASK`, so both boundary registers are incomplete in this chunk.

## APIs And Entry Points

- The public API is a set of C preprocessor macros named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- These macros are consumed by AMDGPU driver code that builds, extracts, or tests MMIO register values, typically alongside register address macros from sibling generated headers.
- There are no functions, types, inline helpers, storage definitions, or runtime entry points in this range.
- Address-block markers visible in comments partition the macro namespace:
  - `gc_spipdec`: `SPI_*` arbitration, compute/debug, trap, queue reset, CU reservation, context-save, and export arbiter fields.
  - `gc_cpphqddec`: `CP_HQD_*`, `CP_HPD_*`, and `CP_MQD_*` queue descriptor, doorbell, pointer, EOP, AQL, and error fields.
  - `gc_didtdec`: `DIDT_IND_INDEX` and `DIDT_IND_DATA`.
  - `gc_gccacdec`: `GC_CAC_*`, `GC_DIDT_*`, `GC_EDC_*`, and `SE_CAC_*` power/current/throttling and indirect access fields.
  - `gc_tcpdec`: `TCP_WATCH*`, `TCP_GATCL1_*`, `TCP_UTCL1_*`, and `TCP_PERFCOUNTER_*` fields.
  - `gc_gdspdec`: `GDS_*` VMID, GWS, OA, reset, enhancement, and context-switch counter/status fields.
  - `gc_rasdec`: `RAS_*_SIGNATURE*`, signature control, and signature mask fields.
  - `gc_gfxdec0`: `DB_*`, `PA_SC_*`, `PA_SU_*`, and partial `CB_*` render-state fields.

## Control Flow

- No executable control flow exists; the file is declarative preprocessor data.
- The only ordering behavior is source inclusion order. Later macros may depend on earlier names only by naming convention, not by C expression references.
- Consumers generally follow this pattern outside the chunk: compose field values by shifting to `__SHIFT` and masking with `_MASK`, or decode register values by masking and shifting back.
- The source order mirrors hardware register blocks and register order. Repeated register families are laid out contiguously, for example `SPI_RESOURCE_RESERVE_CU_0` through `_15`, `GDS_VMID0_BASE/SIZE` through `GDS_VMID15_BASE/SIZE`, and `GDS_PS0_CTXSW_CNT0` through `GDS_PS7_CTXSW_CNT3`.

## State And Data

- All state represented here is hardware register state, not software-owned memory.
- Command processor fields at the top of the range include reset gating and queue selection:
  - Partial `CP_SD_CNTL` fields for enabling IA, PA, RMI, EA and masks for CPF/CPG/CPC/RLC/SPI/WD/IA/PA/RMI/EA.
  - `CP_SOFT_RESET_CNTL` fields for compute-only, graphics-only, HQD, interrupt, and doorbell resets.
  - `CP_CPC_GFX_CNTL` fields for queue, pipe, ME selection, and validity.
- SPI state includes pipe arbitration, shader debug enables, compute pipe percentages, wave trap/stall controls, queue reset, CU resource reservation masks, wavefront context-save status/control, and export arbiter weights.
- HQD/MQD state models compute queue metadata and live queue operation: active/VMID/persistent state, priorities, queue quantum, PQ base/read/write pointers, doorbell control, PQ/IB/IQ/EOP controls, dequeue/offload/semaphore/message registers, AQL control, context-save address/size/offsets, GDS resource state, and detailed HQD error flags.
- DIDT/CAC/EDC state covers indirect index/data windows, CAC measurement windows and aggregation, clock-gating delays/overrides, DIDT enable/reset/power/weights, EDC enable/stall/throttle/overflow/rolling-delta, and droop controls.
- TCP state includes four watchpoint address/control triples, GATCL1 cache invalidate/force/reduction controls, UTCL1 GPUVM response/invalidation/status controls, and performance-counter filter fields.
- GDS state allocates VMID-specific base/size, GWS size/base, OA offset/size, bulk GWS reset bits for resources 0-63, targeted resource reset, OA reset masks by ME/pipe, enhancement controls, CGPG restore targeting, and read/write context-switch status/counters for CS, GFX, VS, PS0-PS7, and GS.
- RAS fields expose signature enable/mask and per-block signature registers for SX, DB, PA, VGT, SQ, SC, IA, SPI, TA, TD, CB, and BCI.
- GFX render-state fields cover DB render control/count/depth/override/HTILE/depth-size/clear/base/info controls, scissor and clip rectangle coordinates, edge rules, hardware screen offset, target color mask, and the first two `CB_SHADER_MASK` output shifts.

## Dependencies

- Depends on the C preprocessor and inclusion from AMDGPU driver C/C++ compilation units.
- Depends on sibling GC 9.0 generated headers for register addresses, offsets, enum values, and possibly default values; this file supplies only bit positions and masks.
- Depends on AMD GC 9.0 hardware register definitions. The semantics of fields such as `FORCE_MISS`, `PRESERVE_COMPRESSION`, `DIDT_CTRL_EN`, `GWS_RESOURCE_RESET`, or `DOORBELL_EN` are hardware-defined and not explained by this header.
- Macro names are globally visible after include; there is no namespace isolation beyond the generated register-name prefixes.

## Risks And Edge Cases

- This file is generated-style hardware ABI data. Manual edits risk divergence from the authoritative register database and can silently misprogram hardware.
- Boundary incompleteness matters: `CP_SD_CNTL` lacks its first six shift definitions in this chunk, and `CB_SHADER_MASK` lacks most output shifts and all masks here.
- Bit masks use `L`-suffixed integer literals, including high-bit values such as `0x80000000L` and full-width masks such as `0xFFFFFFFFL`. On unusual C ABIs where `long` width or signedness assumptions differ, consumers must handle promotion carefully.
- Many fields are marked `UNUSED`, `RSV`, or `RSVR`; consumers should preserve reserved bits unless the hardware programming guide says otherwise.
- Several fields are write-sensitive control bits or reset/invalidate triggers, including soft reset, queue reset, GWS/OA reset, UTCL1 invalidation, and cache force-miss controls. Incorrect use can hang queues, lose context, or perturb memory/cache behavior.
- Some related register families encode split addresses using low/high registers and alignment shifts, for example MQD, PQ report/poll, EOP, context-save, DB Z/stencil, HTILE, TA BC, and coherent destination base fields. Callers must combine these with the corresponding register address macros and alignment requirements outside this chunk.
- Repeated indexed families can invite off-by-one mistakes: compute shader pipes `CS0`-`CS7`, CU reservation registers `0`-`15`, VMIDs `0`-`15`, GWS resources `0`-`63`, and PS context-switch banks `0`-`7`.

## Unresolved Cross-Chunk References

- Lines before 12166 contain the start of `CP_SD_CNTL`, including the `CPF_EN`, `CPG_EN`, `CPC_EN`, `RLC_EN`, `SPI_EN`, and `WD_EN` shift macros.
- Lines after 14711 continue `CB_SHADER_MASK` with remaining output enable shifts and masks, followed by later `gc_gfxdec0` register fields.
- Register address definitions, enum values, packet programming logic, and users of these masks live outside this chunk, likely in adjacent generated `gc_9_0_*` headers and AMDGPU GC/KFD driver source files.
- Hardware sequencing constraints for reset, queue/HQD programming, GDS allocation, DIDT/CAC/EDC throttling, RAS signature capture, and DB/PA/CB render-state writes are not encoded here and must be resolved from driver code or AMD register documentation.


### chunk_7f3c0d0154b4_0007 lines 14712-17184

# Chunk Research: chunk_7f3c0d0154b4_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`
Line range: 14712-17184

## Scope

This chunk is a middle slice of the generated AMD GC 9.0 shader/register bitfield mask header. It contains C preprocessor constants only: no functions, structs, enums, executable statements, or include-guard boundaries are visible in this range.

The range defines 2,159 `#define` entries. The API convention is the standard AMD register-field format: `REGISTER__FIELD__SHIFT` gives the low bit position for a field, and `REGISTER__FIELD_MASK` gives the packed mask. Consumers combine these macros with matching register address macros from `gc_9_0_offset.h` and field helper macros such as `REG_SET_FIELD` and `REG_GET_FIELD`.

## APIs And Data Defined

The chunk exports compile-time bitfield metadata for graphics context and shader pipeline registers:

- Color output masks: the slice starts inside `CB_SHADER_MASK`, providing output 2-7 shift values and output 0-7 masks. The register heading and output 0-1 shift entries are just before this chunk.
- Scissor, viewport, and depth range registers: generic scissor top-left/bottom-right fields, coherent destination base registers, `PA_SC_VPORT_SCISSOR_0_TL/BR` through `PA_SC_VPORT_SCISSOR_15_TL/BR`, and `PA_SC_VPORT_ZMIN_0/ZMAX_0` through `PA_SC_VPORT_ZMIN_15/ZMAX_15`.
- Raster and screen distribution registers: `PA_SC_RASTER_CONFIG`, `PA_SC_RASTER_CONFIG_1`, `PA_SC_SCREEN_EXTENT_CONTROL`, `PA_SC_TILE_STEERING_OVERRIDE`, vertical and horizontal grid registers, and command/context identity registers `CP_PERFMON_CNTX_CNTL`, `CP_PIPEID`, `CP_RINGID`, and `CP_VMID`.
- Color, blend, depth, and stencil state: blend constants `CB_BLEND_RED/GREEN/BLUE/ALPHA`, `CB_DCC_CONTROL`, `DB_STENCIL_CONTROL`, front/back stencil ref/mask registers, `SX_PS_DOWNCONVERT`, `SX_BLEND_OPT_EPSILON`, `SX_BLEND_OPT_CONTROL`, `SX_MRT0_BLEND_OPT` through `SX_MRT7_BLEND_OPT`, `CB_BLEND0_CONTROL` through `CB_BLEND7_CONTROL`, MRT epitch registers, `DB_DEPTH_CONTROL`, `DB_EQAA`, `CB_COLOR_CONTROL`, and `DB_SHADER_CONTROL`.
- Viewport transform and clip plane state: 16 full sets of `PA_CL_VPORT_XSCALE/XOFFSET/YSCALE/YOFFSET/ZSCALE/ZOFFSET` macros, plus user clip-plane coefficient registers `PA_CL_UCP_0_X/Y/Z/W` through `PA_CL_UCP_5_X/Y/Z/W`.
- Shader input, interpolation, and export state: `SPI_PS_INPUT_CNTL_0` through `SPI_PS_INPUT_CNTL_31`, `SPI_VS_OUT_CONFIG`, `SPI_PS_INPUT_ENA`, `SPI_PS_INPUT_ADDR`, `SPI_INTERP_CONTROL_0`, `SPI_PS_IN_CONTROL`, `SPI_BARYC_CNTL`, `SPI_TMPRING_SIZE`, `SPI_SHADER_POS_FORMAT`, `SPI_SHADER_Z_FORMAT`, and `SPI_SHADER_COL_FORMAT`.
- Draw, DMA, and primitive assembly state: `VGT_MULTI_PRIM_IB_RESET_INDX`, `VGT_DMA_BASE_HI`, `VGT_DMA_BASE`, `VGT_DRAW_INITIATOR`, `VGT_IMMED_DATA`, `VGT_EVENT_ADDRESS_REG`, `VGT_OUTPUT_PATH_CNTL`, `VGT_HOS_CNTL`, tessellation min/max/reuse-depth registers, and the first entries of `VGT_GROUP_PRIM_TYPE`.
- Rasterization, clipping, point/line, and NGG-facing controls: `PA_CL_POINT_*`, `PA_CL_CLIP_CNTL`, `PA_SU_SC_MODE_CNTL`, `PA_CL_VTE_CNTL`, `PA_CL_VS_OUT_CNTL`, `PA_CL_NANINF_CNTL`, line stipple registers, primitive filter controls, `PA_CL_OBJPRIM_ID_CNTL`, `PA_CL_NGG_CNTL`, `PA_SU_OVER_RASTERIZATION_CNTL`, `PA_SU_POINT_SIZE`, `PA_SU_POINT_MINMAX`, and `PA_SU_LINE_CNTL`.

Several register families are intentionally repeated by hardware instance number. The repeated layouts are part of the exported macro API: 16 viewport scissors, 16 viewport Z ranges, 16 viewport transform sets, 32 pixel shader input controls, 8 MRT blend optimization registers, 8 color blend control registers, and 8 MRT epitch registers.

## Control Flow

There is no runtime control flow in this chunk. The macros affect control flow only indirectly when included C code assembles or decodes hardware register values.

Typical consuming flow:

1. A GC 9.0 implementation file includes `gc_9_0_offset.h` for `mm...` register addresses and `gc_9_0_sh_mask.h` for field masks and shifts.
2. Driver code uses token-pasting helpers such as `REG_SET_FIELD(value, REGISTER, FIELD, field_value)` or manual mask/shift expressions.
3. The resulting 32-bit value is written to GPU MMIO/context registers or decoded from hardware state.

Within this range, the described hardware programming paths cover graphics state setup rather than software scheduling logic: viewport/scissor setup, raster backend mapping, shader input interpolation, blend/depth/stencil state, clip and vertex transform behavior, primitive filtering, draw initiation, and tessellation/primitive grouping control.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe mutable GPU hardware state:

- `PA_SC`, `PA_SU`, and `PA_CL` fields control rasterization, viewport/scissor transforms, clipping, culling, point/line behavior, screen/grid distribution, and primitive filtering.
- `SPI` fields control pixel shader input routing, interpolation mode selection, barycentric inputs, vertex shader export count, temporary ring sizing, and shader export formats.
- `CB`, `SX`, and `DB` fields control color export masks, DCC behavior, blend constants, MRT blend rules, color control, depth/stencil tests, EQAA, and shader depth/export behavior.
- `VGT` fields control draw initiation, DMA base/index payloads, event addresses, tessellation controls, output paths, and primitive grouping.
- `CP_*` fields expose context identifiers and performance-monitor enable state.

Because all data is compile-time macro data, local memory corruption is not a failure mode. The primary failure mode is silent hardware misprogramming in consumers if a mask, shift, or macro name is wrong.

## Dependencies

- Direct include users visible in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v9_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v9.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_arcturus.c`, `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v9.c`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h`.
- The matching address header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_offset.h`. It supplies register offsets and base-index macros; this chunk supplies only field layouts.
- The constants depend on common AMDGPU field helper macros that expect exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` names.
- The data is ASIC-generation-specific. Similar field names appear in older GCA/GFX 8 headers and newer GC headers, but GC 9.0 values must be treated as their own hardware contract.

## Risks And Invariants

- Numeric fidelity is the central invariant. A one-bit error in a shift or mask can make a driver set, clear, or preserve the wrong hardware field while still compiling cleanly.
- Macro spelling is API surface. Token-pasting consumers and generated register tables can break if any `REGISTER__FIELD` spelling changes.
- Repeated instance families must stay aligned. Copy/paste drift across `SPI_PS_INPUT_CNTL_0..31`, `PA_SC_VPORT_SCISSOR_0..15`, viewport transform registers, `SX_MRT0..7`, `CB_BLEND0..7`, or `CB_MRT0..7` would be difficult to catch at compile time and could affect only one render target, input, or viewport.
- Some fields are full-width payloads rather than narrow flags, for example blend constants, viewport Z min/max, clip-plane coefficients, DMA immediate data, event address payloads, and tessellation min/max values.
- Several dense state registers mix independent feature bits and multi-bit enumerations, including `DB_DEPTH_CONTROL`, `DB_SHADER_CONTROL`, `PA_CL_CLIP_CNTL`, `PA_SU_SC_MODE_CNTL`, `PA_CL_VS_OUT_CNTL`, `CB_BLEND*_CONTROL`, `SX_BLEND_OPT_CONTROL`, and `SPI_PS_INPUT_CNTL_*`. Consumers must preserve reserved bits and unrelated fields when updating one field.
- The slice starts and ends in the middle of register definitions, so chunk-local validation must account for missing fields just outside the requested line range.
- This header has generated-register-data characteristics. Manual edits risk diverging from AMD's authoritative register database and from the matching offset header.

## Unresolved Cross-Chunk References

- Lines before this chunk contain the `CB_SHADER_MASK` heading and `OUTPUT0_ENABLE`/`OUTPUT1_ENABLE` shift definitions. This chunk starts at `CB_SHADER_MASK__OUTPUT2_ENABLE__SHIFT` on line 14712.
- Lines after this chunk complete `VGT_GROUP_PRIM_TYPE` by adding `RETAIN_ORDER`, `RETAIN_QUADS`, and `PRIM_ORDER` masks, then continue into `VGT_GROUP_FIRST_DECR` and later primitive grouping vector controls.
- The full file include guard, copyright header, earlier GC 9.0 register-field groups, later register-field groups, and closing `#endif` are outside this chunk.
- Absolute MMIO addresses and base-index metadata are outside this file in `gc_9_0_offset.h`; this chunk alone cannot identify the address of any register.
- Actual programming paths for viewport state, blend/depth/stencil state, SPI input setup, draw initiation, clipping, and primitive/tessellation control are in GC 9.0 driver source files and generated state tables outside this chunk.


### chunk_1b590a14e6b7_0008 lines 17185-19730

# Chunk Research: chunk_1b590a14e6b7_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`  
Line range: 17185-19730

## Scope and Role

This chunk is a generated-style register bitfield mask header segment for AMD GC 9.0 graphics hardware. It contains only C preprocessor `#define` constants: each register field is represented by a `__SHIFT` constant and a matching `_MASK` constant. There are no functions, types, variables, includes, or executable statements in this range.

The chunk defines 2,139 macros across graphics front-end, primitive assembly, scan converter, depth/color buffer, and command processor register families. These macros are consumed by driver code that composes, extracts, or validates MMIO/packet register values, usually together with register offset headers and helper macros elsewhere in the AMDGPU driver.

## API Surface

The exported API in this chunk is the macro namespace itself. Each macro follows the pattern:

- `<REGISTER>__<FIELD>__SHIFT` for the low bit position of a field.
- `<REGISTER>__<FIELD>_MASK` for the field mask in the 32-bit register value.

Major register groups visible in this chunk:

- `VGT_*` vertex grouper/tessellation/geometry/streamout controls: `VGT_GROUP_*`, `VGT_GS_MODE`, `VGT_GS_ONCHIP_CNTL`, DMA draw setup, primitive ID controls, GS ring item sizes, tessellation distribution, shader stage enablement, LS/HS configuration, transform feedback parameters, streamout configuration, and vertex reuse/deallocation controls.
- `PA_*` primitive assembly and scan converter controls: `PA_SC_MODE_CNTL_0`, `PA_SC_MODE_CNTL_1`, centroid priorities, line control, anti-aliasing configuration, polygon offset, viewport clip/discard adjustments, MSAA sample locations and masks, shader control, binning controls, conservative rasterization control, and NGG mode control.
- `DB_*` depth buffer/stencil/result controls: `DB_HTILE_SURFACE`, stencil compare state registers, preload control, and alpha-to-mask state.
- `CB_COLOR0_*` through `CB_COLOR7_*` color buffer target state: base addresses, base extensions, view ranges, format/info fields, attribution fields, DCC controls, CMASK/FMASK/DCC bases, and clear words. The eight color target groups are structurally repeated with only the color slot number changing.
- `CP_*` command processor and `SCRATCH_*` state after the `gc_gfxudec` address block marker at line 19079: EOP addresses/data/fences, streamout/stat counter addresses, shader invocation counters, scratch registers, append/atomic/preop addresses, semaphore/wait addresses, DMA controls, coherency controls, indirect buffer offsets and bases, completion status, metadata bases, and indirect draw/dispatch addresses.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is the declarative ordering of register blocks:

1. The chunk starts in the middle of `VGT_GROUP_PRIM_TYPE`, then defines VGT grouping, GS mode, PA scan converter mode, VGT DMA/draw/streamout/tessellation/shader-stage, DB, and PA rasterization state.
2. It then defines repeated `CB_COLORn_*` target state for color targets 0 through 7.
3. At line 19079, the comment `addressBlock: gc_gfxudec` marks a transition into command processor register state.
4. The remainder defines CP event, counter, scratch, append, atomic, semaphore, DMA, coherency, indirect buffer, completion, metadata, and indirect draw/dispatch address field macros.

Driver control flow using these macros is outside this chunk. Typical usage will be in register programming paths that shift values by `__SHIFT`, mask values with `_MASK`, and combine fields into packet or MMIO writes.

## State Model

This range models packed 32-bit hardware register state. Important state families include:

- VGT front-end state for primitive grouping, GS mode, on-chip GS sizing, draw payloads, primitive ID reset/enablement, streamout, tessellation distribution, shader stage enablement, and TF parameters.
- PA scan conversion state for MSAA enablement, scissor behavior, tile/binning walk controls, centroid priority ordering, line control, AA sample positions, AA masks, conservative rasterization, and NGG mode.
- DB state for HTILE layout, stencil result compare state, preload behavior, and alpha-to-mask behavior.
- CB render target state for eight color attachments, including base addresses, format/number type, compression and fast-clear metadata, DCC, CMASK, FMASK, and tiling/layout attributes.
- CP state for GPU-written counters/fences, pipe statistics, scratch registers, append/atomic data, semaphore waits/signals, CP DMA source/destination/command fields, coherency flush/invalidate controls, indirect buffer/ring buffer offsets and base addresses, completion status, metadata base addresses, and indirect draw/dispatch addresses.

Many fields encode addresses split into low and high registers. Low address fields frequently occupy the full 32-bit low word or are alignment-shifted, while high address fields are commonly 16-bit masks. Several buffer base low fields encode alignment by shifting from bit 2 or bit 5 and masking off low alignment bits.

## Dependencies and Integration Points

This header chunk depends on the surrounding generated ASIC register header set for actual register offsets and packet/register write helpers. The `_sh_mask.h` file provides only field positions and masks; code that writes hardware generally also needs the corresponding register address constants from sibling GC 9.0 register headers.

Expected consumers include AMDGPU graphics initialization, command submission, ring setup, draw/dispatch packet construction, render backend programming, shader stage setup, streamout setup, MSAA/rasterizer setup, and CP DMA/coherency paths. The macro names are hardware ABI identifiers, so their exact spelling and values are part of the internal driver contract.

The repeated `CB_COLOR0_*` through `CB_COLOR7_*` layouts imply array-style programming in consumers: code can select target-specific register offsets while using the same field layout semantics. The chunk itself does not provide such an abstraction.

## Risks and Edge Cases

- Bitfield mistakes are high impact: an incorrect mask or shift can silently program the wrong GPU field, affecting rendering correctness, synchronization, memory addresses, or cache/coherency behavior.
- Address fields are especially sensitive. Several low address registers mask alignment bits, and high address registers often expose only 16 bits. Consumers must preserve the expected alignment and split address values consistently with these masks.
- Repeated color target definitions create copy/paste risk. The `CB_COLORn_*` groups should remain structurally identical unless the hardware spec intentionally differs per target.
- Some macros expose reserved fields, for example in `VGT_GS_MODE`. Consumers should avoid using reserved bits unless required by hardware programming sequences documented elsewhere.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` rely on callers treating these constants as 32-bit register masks. Type promotion or signedness assumptions in consumer code can matter if values are not cast or combined carefully.
- CP coherency, semaphore, DMA, and EOP fields are synchronization-sensitive. Misuse in consumers may cause stale memory visibility, waits that never complete, or incorrect fence/counter writes.

## Unresolved Cross-Chunk References

- The first visible lines are the tail of `VGT_GROUP_PRIM_TYPE`; its comment header and earlier fields are outside this chunk.
- The source range starts after earlier GC 9.0 mask definitions and likely relies on file-level guards, generated header metadata, and earlier register groups outside this chunk.
- Actual register offsets for these masks are not in this chunk; they must be resolved from sibling register offset headers or earlier/later parts of this generated include set.
- The chunk ends at `CP_DISPATCH_INDR_ADDR_HI__ADDR_HI_MASK`. No later context is visible here, so additional CP fields may continue in a following chunk.


### chunk_6bde979d9b3d_0009 lines 19731-22335

# Chunk Research: chunk_6bde979d9b3d_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`
Line range: 19731-22335

## Scope

This chunk is a generated AMD GC 9.0 register field header segment. It exports C preprocessor macros of the form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`; it defines no functions, types, storage, or executable control flow. Consumers combine these symbols with register access helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32_SOC15`, `RREG32_SOC15`, and direct bit operations to compose or decode 32-bit MMIO register values.

The visible register groups cover command processor draw/index and coherency fields, graphics frontend/scanner/shader tracing controls, GDS data and atomic access windows, performance counter data registers, performance counter selector registers, and the beginning of RLC streaming perfmon configuration.

## APIs And Exports

The public API in this chunk is entirely macro-based:

- Command processor and draw state: `CP_INDEX_BASE_ADDR`, `CP_INDEX_BASE_ADDR_HI`, `CP_INDEX_TYPE`, `CP_GDS_BKUP_ADDR`, `CP_GDS_BKUP_ADDR_HI`, `CP_SAMPLE_STATUS`, `CP_ME_COHER_CNTL`, `CP_ME_COHER_SIZE`, `CP_ME_COHER_SIZE_HI`, `CP_ME_COHER_BASE`, `CP_ME_COHER_BASE_HI`, and `CP_ME_COHER_STATUS`.
- Graphics selection and primitive/index state: `GRBM_GFX_INDEX`, `VGT_GSVS_RING_SIZE`, `VGT_PRIMITIVE_TYPE`, `VGT_INDEX_TYPE`, streamout filled-size registers, vertex index bounds, primitive restart, instance count, tessellation factor ring/memory fields, `VGT_HS_OFFCHIP_PARAM`, and `IA_MULTI_VGT_PARAM`.
- Geometry/draw buffer bases: `WD_POS_BUF_BASE(_HI)`, `WD_CNTL_SB_BUF_BASE(_HI)`, `WD_INDEX_BUF_BASE(_HI)`, and `VGT_INSTANCE_BASE_ID`.
- Screen/trap/stipple state: `PA_SU_LINE_STIPPLE_VALUE`, `PA_SC_LINE_STIPPLE_STATE`, `PA_SC_SCREEN_EXTENT_MIN/MAX_0/1`, and P3D/HP3D/general trap-screen enable, position, occurrence, and count fields.
- Shader thread tracing and cache control: `SQ_THREAD_TRACE_BASE`, `SQ_THREAD_TRACE_SIZE`, `SQ_THREAD_TRACE_MASK`, `SQ_THREAD_TRACE_TOKEN_MASK`, `SQ_THREAD_TRACE_PERF_MASK`, `SQ_THREAD_TRACE_CTRL`, `SQ_THREAD_TRACE_MODE`, `SQ_THREAD_TRACE_BASE2`, `SQ_THREAD_TRACE_TOKEN_MASK2`, `SQ_THREAD_TRACE_WPTR`, `SQ_THREAD_TRACE_STATUS`, `SQ_THREAD_TRACE_HIWATER`, `SQ_THREAD_TRACE_CNTR`, `SQ_THREAD_TRACE_USERDATA_0..3`, `SQC_CACHES`, and `SQC_WRITEBACK`.
- Texture/address and DB query counters: `TA_CS_BC_BASE_ADDR(_HI)`, `DB_OCCLUSION_COUNT0..3_LOW/HI`, and `DB_ZPASS_COUNT_LOW/HI`.
- GDS access and synchronization: `GDS_RD_*`, `GDS_WR_*`, `GDS_WRITE_COMPLETE`, `GDS_ATOM_*`, `GDS_GWS_RESOURCE_CNTL`, `GDS_GWS_RESOURCE`, `GDS_GWS_RESOURCE_CNT`, `GDS_OA_CNTL`, `GDS_OA_COUNTER`, `GDS_OA_ADDRESS`, `GDS_OA_INCDEC`, and `GDS_OA_RING_SIZE`.
- SPI configuration: `SPI_CONFIG_CNTL`, `SPI_CONFIG_CNTL_1`, and `SPI_CONFIG_CNTL_2`.
- Performance counter data outputs under `gc_perfddec`: `*_PERFCOUNTER*_LO/HI` for CPG, CPC, CPF, GRBM, GRBM SE0-SE3, WD, IA, VGT, PA_SU, PA_SC, SPI, SQ, SX, GDS, TA, TD, TCP, TCC, TCA, CB, DB, RLC, and RMI. These are mostly full-width low/high counter fields.
- UTC/VM L2 perf outputs: `ATC_L2_PERFCOUNTER_LO/HI` and `MC_VM_L2_PERFCOUNTER_LO/HI`; the high halves also expose `COMPARE_VALUE`.
- Performance selector/control registers under `gc_perfsdec`: CPG/CPC/CPF selector fields, `CP_PERFMON_CNTL`, TC counter window selectors, latency selector fields, draw-object tracking fields, GRBM global and per-SE selector masks, and selector fields for WD, IA, VGT, PA_SU, PA_SC, SPI, SQ, SX, GDS, TA, TD, TCP, TCC, TCA, CB, and DB counters.
- RLC streaming perf monitor setup: `RLC_SPM_PERFMON_CNTL`, `RLC_SPM_PERFMON_RING_BASE_LO/HI`, `RLC_SPM_PERFMON_RING_SIZE`, and `RLC_SPM_PERFMON_SEGMENT_SIZE`.

## Control Flow

There is no runtime control flow in this chunk. The effective control flow is imposed by consumers:

- `REG_SET_FIELD(value, REG, FIELD, new_value)` clears `REG__FIELD_MASK` from `value`, shifts `new_value` left by `REG__FIELD__SHIFT`, masks it, and returns the combined register word.
- `REG_GET_FIELD(value, REG, FIELD)` masks and right-shifts a field from a sampled register word.
- Direct users may OR masks such as `GRBM_GFX_INDEX__SE_BROADCAST_WRITES_MASK` or shift values by `GRBM_GFX_INDEX__SE_INDEX__SHIFT`.

Because the register and field names are token-pasted by these helpers, every exported macro pair in this chunk is part of a compile-time ABI for AMDGPU, AMDKFD, and power-management code.

## State Modeled

The macros describe hardware state, not software-owned state:

- Address/state registers split 64-bit or larger concepts across low/high MMIO words. Several high address fields are intentionally narrower than 32 bits, commonly `0x000000FF`, `0x0000000F`, or `0x0000FFFF`.
- `GRBM_GFX_INDEX` selects or broadcasts writes across shader engines, shader arrays, and instances. This is stateful in hardware because later indexed register writes depend on the selected target.
- CP coherency fields model destination base enables and CP coherence base/size/status. Wrong field composition can affect cache flush/invalidate targeting.
- VGT/WD/IA/PA_SC fields model draw setup, primitive indexing, tessellation/offchip buffers, screen extents, trap screens, and line stipple state.
- `SQ_THREAD_TRACE_*` fields model trace buffer base, size, masks, mode, write pointer, status, and user data. These fields interact with profiling/debug flows and can gate interrupt generation or wrap behavior.
- `SQC_CACHES` and `SQC_WRITEBACK` expose shader-cache invalidate/writeback controls and completion/dirty status.
- GDS fields model manual read/write windows, burst transfers, atomic operands/results, global-wave-sync resource queues, ordered-append counters, and OA ring sizing.
- Performance counter data registers are readback state; selector/control registers determine what hardware events are counted, how counters are paired or multiplexed, which SIMD/SQC/client masks apply, and how SPM sampling is configured.
- `RLC_SPM_PERFMON_*` fields model the SPM ring base, size, segment layout, ring mode, and sample interval.

## Dependencies

This chunk depends on the surrounding generated register map set:

- Offset/default headers provide register addresses and default values; this header provides only field positions and masks.
- Consumers include this header through GC 9.0 paths in AMDGPU, AMDKFD, GMC/GFXHUB, SOC15 setup, virtualization, and Vega10 power-management code.
- The macro naming convention must match `REG_FIELD_SHIFT(reg, field)` and `REG_FIELD_MASK(reg, field)` helpers in AMDGPU headers, plus similar `CGS_REG_*` helpers.
- Event-selector values, enum meanings, and register address meanings are not defined here. For example, selector fields such as `PERF_SEL`, `CNTR_SEL*`, `PERF_MODE`, `CNTR_MODE`, and `SPM_MODE` require external register specifications or enum headers to interpret the numeric values.

## Risks

- Generated typo compatibility matters. Field names such as `CP_SAMPLE_STATUS__Z_PASS_ACITVE` appear misspelled but are exported tokens; correcting spelling without coordinated consumer changes would break builds.
- Mask/shift mismatches would silently program the wrong hardware bits through `REG_SET_FIELD` and `REG_GET_FIELD`. This is high-risk for broadcast selectors, cache/coherency controls, thread trace modes, GDS atomics, and perf-counter setup.
- Many fields are named `UNUSED` or `RESERVED` but still have masks. Consumers should avoid writing nonzero values unless the ASIC spec requires preservation, because reserved bits can change behavior across steppings.
- Several high address fields expose only partial address width. Consumers must split and mask GPU addresses according to the register definition rather than assuming a full 32-bit high word.
- Counter selector families are repetitive but not identical: some counters expose paired selector fields and modes, while later counters expose only `PERF_SEL`/`PERF_MODE` or only `PERF_SEL`. Bulk code that assumes uniform layouts can corrupt adjacent fields.
- `GRBM_GFX_INDEX` broadcast and index fields affect later register writes beyond the immediate write. Incorrect selection can target the wrong SE/SH/instance or accidentally broadcast.
- RLC SPM ring fields require coherent buffer allocation and correct sizing outside this header; this chunk only supplies bit packing, not lifetime or synchronization rules.

## Unresolved Cross-Chunk References

- The chunk starts at `CP_INDEX_BASE_ADDR`; immediately preceding CP EOP/completion/indirect-address macros are outside this chunk and are needed for a complete CP draw/indirect command register story.
- Register address macros such as `reg*`/`mm*` names live in companion offset headers and are not visible here.
- Default reset values live in companion default headers and are not visible here.
- Numeric meanings for performance events, thread-trace modes, primitive/index types, GDS atom op values, and CP coherency modes are not defined in this chunk.
- Line 22335 contains only the next block marker, `RLC_SPM_SE_MUXSEL_ADDR`; its actual field macros start after this chunk and must be researched in the following chunk.


### chunk_3438d55d33fa_0010 lines 22336-24780

# Chunk Research: chunk_3438d55d33fa_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`
Line range: 22336-24780

## Scope

This chunk is a middle slice of the generated AMD GC 9.0 shader/register mask header. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, executable statements, include directives, or include-guard boundaries are visible in this range.

The range defines 2,161 `#define` entries for register field low-bit positions and masks. The macro convention is the generated AMD register-header API: `REGISTER__FIELD__SHIFT` gives a field's shift, and `REGISTER__FIELD_MASK` gives the packed mask. These constants are intended to be paired with matching register address macros from `gc_9_0_offset.h` and consumed by AMDGPU register helpers such as field setters/getters and MMIO write paths.

## APIs And Data Defined

This chunk exports compile-time bitfield metadata for several GC 9.0 register blocks:

- RLC SPM/performance monitor fields: the slice starts inside `RLC_SPM_SE_MUXSEL_ADDR`, then covers `RLC_SPM_SE_MUXSEL_DATA`, many per-block `RLC_SPM_*_PERFMON_SAMPLE_DELAY` registers, global mux select address/data, ring read pointer, segment threshold, RLC perfmon clock/control/select registers, GPU IOV perf counter control/read/write address/data fields, and RMI perf counter select/control fields.
- UTCL2 performance counter fields: `addressBlock: gc_utcl2_atcl2pfcntldec` defines `ATC_L2_PERFCOUNTER0_CFG`, `ATC_L2_PERFCOUNTER1_CFG`, and `ATC_L2_PERFCOUNTER_RSLT_CNTL`; `addressBlock: gc_utcl2_vml2pldec` defines `MC_VM_L2_PERFCOUNTER0_CFG` through `MC_VM_L2_PERFCOUNTER7_CFG` and `MC_VM_L2_PERFCOUNTER_RSLT_CNTL`.
- RLC control and status fields under `addressBlock: gc_rlcpdec`: `RLC_CNTL`, `RLC_STAT`, safe-mode and SMU/RLCV command/response registers, timestamp and GPM timer registers, interrupt/status fields, load-balance controls, clock-gating controls, power-gating controls, serdes master masks/busy/status/data fields, GPM scratch/general/log fields, SRM command/status/index/data fields, CSIB address/length fields, UTCL1/prewalker/R2I/UTCL2 controls and error/status fields, and RLC spare interrupt fields.
- Power/gating fields under `addressBlock: gc_pwrdec`: `CGTS_SM_CTRL_REG`, readback controls, TCC disable masks, and repeated compute-unit power-gating control blocks from `CGTS_CU0_*` through the beginning of `CGTS_CU8_TA_SQC_CTRL_REG`.

The CGTS CU definitions are highly regular. For each complete CU instance in this chunk, the header describes SP0, LDS/SQ, TA/SQC, SP1, and TD/TCPF control registers. Most paired-unit registers use the same field pattern: a 7-bit unit value, an override bit, a two-bit busy override, LS override, and SIMD-busy override for a low unit at bits 0-11 and a second unit at bits 16-27. Some `TA_SQC` entries are single-sided in this range, notably several CU instances where only `TA` fields are present.

## Control Flow

There is no runtime control flow in this chunk. All visible content is declarative macro data evaluated by the C preprocessor.

Typical consuming flow outside this file is:

1. GC 9.0 implementation code includes `gc/gc_9_0_offset.h` for register addresses and `gc/gc_9_0_sh_mask.h` for field shifts/masks.
2. Driver code composes or decodes register values with AMDGPU helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, or direct mask/shift expressions.
3. The resulting values are written to or read from hardware registers through SOC15/MMIO register access helpers.

Within this range, the constants mostly support RLC performance monitoring, RLC safe-mode and microcontroller control, UTCL2 performance counters, RLC load balancing and power management, and CGTS compute-unit clock/power gating configuration. Any sequencing requirements are imposed by the hardware programming paths outside this header.

## State And Data Effects

This chunk has no mutable local state and performs no reads or writes. Its constants describe mutable hardware state in GC 9.0 devices:

- RLC SPM and RMI perf counter registers select events, modes, sample delays, counter windows, ring pointers, and result controls.
- GPU IOV perf counter fields select VF IDs and counter IDs for virtualized performance counter access.
- RLC control/status and safe-mode fields enable or step the RLC, report busy state, coordinate safe-mode handshakes with SMU/RLCV, expose timer/interrupt state, and gate RLC/GPM/SRM activity.
- Load-balance and power-gating fields describe CU masks, always-active CU masks, max power-gated CU values, dynamic/static power-gating status, and auto power-gating behavior.
- Serdes and SRM fields describe indirect register access, master mask/busy bits, command/status handshakes, and indexed control data.
- CGTS fields describe clock-gating, light-sleep/deep-sleep, readback selection, TCC disable masks, and per-CU unit override/busy controls.

Because this is preprocessor metadata, incorrect values would not corrupt C memory directly. The practical failure mode is silent hardware misprogramming: a consumer can set, preserve, clear, or poll the wrong bit when a mask, shift, or macro name is wrong.

## Dependencies

- The matching address header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_offset.h`. This chunk only defines field shifts and masks, not MMIO register addresses.
- Local GC 9.0 consumers include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_0.c`, `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v9.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_arcturus.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v9.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v9_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h`.
- Register access depends on common AMDGPU/SOC15 helper macros that token-paste field names or combine `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` constants.
- The definitions are ASIC contract data. Similar names exist across other GC generations and MMHUB headers, but GC 9.0 consumers must use the GC 9.0-specific offsets and masks together.

## Risks And Invariants

- Numeric fidelity is the central invariant. A one-bit shift or mask error can redirect a register operation to a reserved bit or unrelated hardware field while still compiling cleanly.
- Macro spelling is API surface. Generated and hand-written consumers can rely on exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` names, including repeated instance suffixes such as `CGTS_CU7_TD_TCP_CTRL_REG`.
- Reserved masks are explicit and should not be treated as writable feature fields. Many registers define broad `RESERVED` masks, and consumers need read-modify-write behavior that preserves reserved state where required by hardware documentation.
- Repeated register families must stay aligned by instance. The `MC_VM_L2_PERFCOUNTER0_CFG` through `7` group and the `CGTS_CU0_*` through `CGTS_CU8_*` groups are vulnerable to copy/paste or generation drift that would compile but affect the wrong counter or compute-unit block.
- Several fields are full 32-bit payloads, such as mux select data, ring pointers, timestamps, timers, scratch/general data, and SRM/index data. Consumers cannot assume every macro describes a narrow field.
- This slice starts and ends at register-boundary-adjacent partial data, so chunk-local completeness checks must account for definitions immediately outside the requested range.
- The file is generated-style hardware data. Manual edits risk divergence from the authoritative register database and from the matching offset header.

## Unresolved Cross-Chunk References

- The comment heading for `RLC_SPM_SE_MUXSEL_ADDR` is immediately before this chunk at line 22335. Lines 22336-22337 in this chunk contain only that register's `PERFMON_SEL_ADDR` shift and mask.
- Lines before this chunk contain the preceding `RLC_SPM_PERFMON_SEGMENT_SIZE` register, including its mask definitions at lines 22328-22334. Any merged report should avoid treating line 22336 as the start of the whole SPM perfmon group.
- The chunk ends inside `CGTS_CU8_TA_SQC_CTRL_REG`. Lines 24781-24785 after this range provide the corresponding `TA_*_MASK` definitions, and line 24786 begins `CGTS_CU8_SP1_CTRL_REG`.
- The full header's include guard, earlier GC register field groups, later CGTS CU8/CU9+ groups, remaining power-register fields, and closing `#endif` are outside this chunk.
- Absolute register addresses, register instance indexing, and base-index information are outside this mask header and must be resolved through `gc_9_0_offset.h` and SOC15 access metadata.
- Runtime programming order for RLC, SPM, SRM, UTCL2 perf counters, and CGTS power-gating controls is not visible here; it is defined by consumers in the AMDGPU, AMDKFD, PowerPlay, and related GC 9.0 implementation files.


### chunk_cd17cd7fb881_0011 lines 24781-27135

# Chunk Research: chunk_cd17cd7fb881_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`
Line range: 24781-27135

## Scope

This chunk is a generated-style slice of the GC 9.0 shader/register mask header. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, conditionals, include directives, or include-guard boundaries are visible in this range.

The range defines 2,183 `#define` entries across 166 visible comment/register headings. The macro API follows the AMD register-header convention: `REGISTER__FIELD__SHIFT` gives the field's low bit position, and `REGISTER__FIELD_MASK` gives the already-shifted bit mask. Consumers combine these with the matching register address macros, normally from `gc_9_0_offset.h`, and with AMDGPU register field helpers such as `REG_SET_FIELD` or direct mask/shift expressions.

## APIs And Data Defined

The chunk starts in the middle of `CGTS_CU8_TA_SQC_CTRL_REG`, with only the `TA_*_MASK` entries visible for that register. It then defines clock-gating/test-signal field metadata for compute units:

- `CGTS_CU8_SP1_CTRL_REG` and `CGTS_CU8_TD_TCP_CTRL_REG`.
- Full repeated blocks for `CGTS_CU9_*` through `CGTS_CU15_*`: `SP0_CTRL_REG`, `LDS_SQ_CTRL_REG`, `TA_SQC_CTRL_REG`, `SP1_CTRL_REG`, and `TD_TCP_CTRL_REG`.
- `CGTS_CU0_TCPI_CTRL_REG` through `CGTS_CU15_TCPI_CTRL_REG`.

The `CGTS_CU*_SP0/SP1/LDS_SQ/TA_SQC/TD_TCP` families use a repeated two-field 32-bit layout. The first sub-block occupies bits 0-11 and the second sub-block occupies bits 16-27. Each sub-block has a 7-bit state/value field plus override, busy override, light-sleep override, and SIMD-busy override masks. The `TCPI` family has a single low-bit TCPI field with override and busy-override masks.

The middle of the chunk defines many graphics-core clock-control registers:

- Front-end and shader/pipeline clock controls: `CGTT_SPI_CLK_CTRL`, `CGTT_PC_CLK_CTRL`, `CGTT_BCI_CLK_CTRL`, `CGTT_VGT_CLK_CTRL`, `CGTT_IA_CLK_CTRL`, `CGTT_WD_CLK_CTRL`, `CGTT_PA_CLK_CTRL`, `CGTT_SC_CLK_CTRL0`, `CGTT_SC_CLK_CTRL1`, `CGTT_SQ_CLK_CTRL`, `CGTT_SQG_CLK_CTRL`, `CGTT_SX_CLK_CTRL0` through `CGTT_SX_CLK_CTRL4`, `TD_CGTT_CTRL`, `TA_CGTT_CTRL`, `CGTT_TCPI_CLK_CTRL`, `CGTT_TCI_CLK_CTRL`, `CGTT_GDS_CLK_CTRL`, `DB_CGTT_CLK_CTRL_0`, `CB_CGTT_SCLK_CTRL`, `TCC_CGTT_SCLK_CTRL`, and `TCA_CGTT_SCLK_CTRL`.
- Command processor and runlist/control clock controls: `CGTT_CP_CLK_CTRL`, `CGTT_CPF_CLK_CTRL`, `CGTT_CPC_CLK_CTRL`, `CGTT_RLC_CLK_CTRL`, `RLC_GFX_RM_CNTL`, `RMI_CGTT_SCLK_CTRL`, and `CGTT_TCPF_CLK_CTRL`.
- A separate `gc_ea_pwrdec` address block containing `GCEA_CGTT_CLK_CTRL`.

These `CGTT`/`CGTS` definitions mostly expose `ON_DELAY`, `OFF_HYSTERESIS`, `SOFT_STALL_OVERRIDE*`, `SOFT_OVERRIDE*`, `CORE*_OVERRIDE`, `REG_OVERRIDE`, `MGLS_OVERRIDE`, and block-specific debug/performance override fields. Several registers also include reserved or spare masks that preserve bits with no chunk-local semantic description.

The chunk then enters the `gc_utcl2_vmsharedhvdec` block and defines virtual-memory and IOMMU-related fields:

- `MC_VM_FB_SIZE_OFFSET_VF0` through `MC_VM_FB_SIZE_OFFSET_VF15`, each with `VF_FB_SIZE` in bits 0-15 and `VF_FB_OFFSET` in bits 16-31.
- `VM_IOMMU_MMIO_CNTRL_1` with `MARC_EN`.
- Four MARC aperture descriptor sets: `MC_VM_MARC_BASE_LO/HI_0` through `_3`, `MC_VM_MARC_RELOC_LO/HI_0` through `_3`, and `MC_VM_MARC_LEN_LO/HI_0` through `_3`.
- `VM_IOMMU_CONTROL_REGISTER`, `VM_IOMMU_PERFORMANCE_OPTIMIZATION_CONTROL_REGISTER`, `VM_PCIE_ATS_CNTL`, and `VM_PCIE_ATS_CNTL_VF_0` through `_15`.
- `UTCL2_CGTT_CLK_CTRL`, a UTCL2 clock-control register with delay, hysteresis, extra soft override, MGLS override, soft-stall override, and soft override fields.

At the end, the chunk starts the `gc_hypdec` address block and exposes command-processor microcode address/data field masks:

- PFP microcode address/data: `CP_HYP_PFP_UCODE_ADDR`, `CP_PFP_UCODE_ADDR`, `CP_HYP_PFP_UCODE_DATA`, and `CP_PFP_UCODE_DATA`.
- ME microcode/RAM address/data: `CP_HYP_ME_UCODE_ADDR`, `CP_ME_RAM_RADDR`, `CP_ME_RAM_WADDR`, `CP_HYP_ME_UCODE_DATA`, and `CP_ME_RAM_DATA`.
- CE microcode address start: `CP_CE_UCODE_ADDR` and `CP_HYP_CE_UCODE_ADDR`.

## Control Flow

There is no runtime control flow in this chunk. The constants participate in control flow only through external driver code that includes this header and uses the macros while constructing or decoding MMIO register values.

Typical consuming flow is:

1. A GC 9.0 source file includes `gc_9_0_offset.h` for register addresses and `gc_9_0_sh_mask.h` for field masks and shifts.
2. Driver code assembles a register value by combining selected fields, usually through token-pasting helpers or direct mask/shift operations.
3. The value is written to or read from GC, VM shared hypervisor, UTCL2, or command-processor MMIO registers.

The visible control surface is mostly power/clock management and hardware configuration rather than algorithmic logic. Clock-gating fields control whether clocks can gate, stall, or be overridden for graphics pipeline sub-blocks. VM/IOMMU fields describe virtual-function framebuffer windowing, MARC aperture translation, PCIe ATS enablement, and IOMMU/performance toggles. The `gc_hypdec` tail supports command-processor microcode/RAM upload paths by defining address and data payload widths.

## State And Data Effects

The header chunk has no mutable state and performs no reads or writes. It defines compile-time constants for mutable hardware state:

- `CGTS_CU*` fields describe per-compute-unit test/status or clock-gating override state for shader processors, LDS/SQ, TA/SQC, TD/TCPF, and TCPI blocks.
- `CGTT_*`, `*_CGTT_*`, and `*_CGTT_SCLK_CTRL` fields describe clock-gating delay, hysteresis, soft-stall, soft-override, debug, performance, MGLS, and register override controls for graphics frontend, shader, cache, color/depth, command processor, RLC, RMI, UTCL2, and graphics EA blocks.
- `RLC_GFX_RM_CNTL` exposes the `RLC_GFX_RM_VALID` bit and a large reserved mask covering bits 1-31.
- `MC_VM_FB_SIZE_OFFSET_VF*` fields describe per-virtual-function framebuffer sizing and offset packing.
- `MC_VM_MARC_*` fields describe MARC base, relocation, enable, readonly, and length fields split across low and high registers.
- `VM_IOMMU_*` fields expose IOMMU enablement, MARC enablement, and performance optimization enablement.
- `VM_PCIE_ATS_CNTL*` fields expose ATS controls: physical-function `STU` plus `ATC_ENABLE`, and virtual-function `ATC_ENABLE`.
- `CP_*_UCODE_*` and `CP_ME_RAM_*` fields expose address/data payload widths for command-processor microcode and ME RAM access.

Because the file is pure macro data, failure modes come from consumers misprogramming hardware. A wrong bit number, mask, or macro name can compile cleanly but enable the wrong override, leave clock gating disabled, corrupt VM aperture programming, or write microcode data through an unexpected address/data width.

## Dependencies

Direct GC 9.0 include users visible in this tree include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v9_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v9.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_arcturus.c`
- `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v9.c`
- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h`

The primary local dependency is the matching offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_offset.h`, which supplies `mm...` register addresses and base-index metadata. This chunk alone cannot identify absolute MMIO addresses.

The macros also depend on the AMDGPU register-helper naming contract. Token-pasting helpers expect exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` spellings, so both numeric values and macro names are part of the API.

## Risks And Invariants

- Numeric fidelity is the main invariant. These are hardware contract constants, and a one-bit error can silently affect unrelated register fields.
- Macro spelling is ABI-like for in-tree driver code because helper macros derive names from register and field tokens.
- Repeated instance families must stay aligned: `CGTS_CU*` blocks, `MC_VM_FB_SIZE_OFFSET_VF0` through `_VF15`, MARC descriptor indexes 0-3, and ATS virtual-function indexes 0-15 must preserve matching layouts across instances.
- The line range starts and ends mid-context. The first visible lines are only the tail masks for `CGTS_CU8_TA_SQC_CTRL_REG`, and the last visible lines stop after `CP_HYP_CE_UCODE_ADDR`; local completeness checks must account for adjacent chunks.
- Reserved and spare masks are still significant. Consumer code may preserve or explicitly program them according to hardware guidance outside this chunk.
- Some fields are full-width payloads, such as `CP_*_UCODE_DATA` and `CP_ME_RAM_DATA` with `0xFFFFFFFFL`; consumers must not treat every macro in this range as a narrow bit flag.
- Clock-gating override fields are high-risk for power and stability. Accidentally setting `REG_OVERRIDE`, `SOFT_OVERRIDE*`, or `SOFT_STALL_OVERRIDE*` fields can defeat hardware-managed gating or force clocks/stalls unexpectedly.
- VM, MARC, IOMMU, and ATS fields are high-risk for address translation. Incorrect masks can create wrong virtual-function framebuffer windows, wrong MARC ranges, or incorrect address-translation-cache enablement.

## Unresolved Cross-Chunk References

- Lines before 24781 contain the heading and shift definitions for `CGTS_CU8_TA_SQC_CTRL_REG`, including the `SQC` half of that two-field register. This chunk starts only at the remaining `TA` mask definitions.
- Lines after 27135 continue the `gc_hypdec` command-processor microcode/register block. The mask/data definitions for subsequent CE, MEC, and other CP microcode registers are outside this chunk.
- The full header's include guard, earlier address blocks, later address blocks, and closing `#endif` are outside the requested range.
- Register address definitions and base-index metadata are outside this file in `gc_9_0_offset.h`; this chunk only provides field layout.
- The authoritative generation source for these hardware constants is not visible here. Manual validation against ASIC register databases or sibling generated headers would be a cross-chunk or external task.
- Runtime programming sequences for clock gating, VM/IOMMU setup, ATS configuration, and command-processor microcode upload are outside this chunk in GC/GMC/GFXHUB/AMDKFD/PowerPlay source files.


### chunk_d354d2ea00d6_0012 lines 27136-29732

# Chunk Research: chunk_d354d2ea00d6_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`  
Line range: 27136-29732

## Scope

This chunk is a generated AMD GC 9.0 register shift/mask header slice. It contains C preprocessor constants only: `*_SHIFT` bit positions and `*_MASK` values for hardware register fields. There are no C functions, structs, enums, local variables, branches, loops, or executable statements in this range.

The slice starts at `CP_CE_UCODE_DATA` and covers command-processor/RLC microcode and virtualization fields, GC and SE CAC indirect power-accounting fields, SQ wave/debug fields, and DIDT/EDC throttling fields for SQ, DB, TD, and TCP. It ends at `DIDT_TCP_EDC_ROLLING_POWER_DELTA`.

## APIs And Exports

The exported API is macro-only. Each register field is represented with the generated forms:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

This chunk defines 2,146 `#define` lines under 438 register/comment anchors. The macros provide bit-layout data for AMDGPU and power-management code that combines them with companion `mm...`, `ix...`, or `reg...` address macros and register access helpers such as `REG_SET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_DIDT`, and indirect GC CAC/DIDT accessors.

## Register Groups

The opening CP/RLC/GRBM group exposes microcode, broadcast, indexing, and virtualization fields:

- `CP_CE_UCODE_DATA`, `CP_HYP_CE_UCODE_DATA`, `CP_HYP_MEC*_UCODE_*`, and `CP_MEC_ME*_UCODE_*` define full-width firmware data payload fields and 17-bit microcode address fields for CE and MEC engines.
- `RLC_GPM_UCODE_ADDR` and `RLC_GPM_UCODE_DATA` define RLC GPM microcode address/data fields, with reserved high address bits.
- `GRBM_GFX_INDEX_SR_SELECT`, `GRBM_GFX_INDEX_SR_DATA`, `GRBM_GFX_CNTL_SR_SELECT`, and `GRBM_GFX_CNTL_SR_DATA` expose per-instance/shader-array/shader-engine indexing and pipe/ME/VMID/queue selectors.
- `GRBM_CAM_INDEX`, `GRBM_HYP_CAM_INDEX`, `GRBM_CAM_DATA`, and `GRBM_HYP_CAM_DATA` expose CAM index and remap-address fields.
- `RLC_GPU_IOV_*` defines SR-IOV/virtualization control and status fields: VF enable/count, context size/location/offset, VM busy masks, VF/PF doorbell status/set/clear, VF masks, scheduler block metadata, command type/execute/status, active function ID, scheduler quanta/defaults, IOV ucode and scratch address/data, F32 enable/reset, SDMA preempt/save/restore status, SMU/RLC responses, virtual reset requests, interrupt disable/force, and SDMA VM-busy status.
- `RLC_RLCV_TIMER_*`, `RLC_HYP_SEMAPHORE_*`, and `RLC_CLK_CNTL` define timer, hypervisor semaphore client, and RLC clock-control bits.

The `gccacind` address block defines graphics-core CAC fields:

- `GC_CAC_CNTL`, `GC_CAC_OVR_SEL`, and `GC_CAC_OVR_VAL` configure CAC enable, threshold, block ID, signal ID, and full-width override select/value payloads.
- `GC_CAC_WEIGHT_*` registers assign 16-bit signal weights for BCI, CB, CBR, CP, DB, DBR, GDS, IA, LDS, PA, PC, SC, SPI, SQ, SX, SXRB, TA, TCC, TCP, TD, VGT, WD, CU, EA, RMI, UTCL2/ATCL2, UTCL2 router, UTCL2 VML2, and UTCL2 walker blocks. Many registers pack two 16-bit weights; unused upper halfwords are explicitly masked where fewer signals exist.
- `GC_CAC_ACC_*` registers expose full-width accumulator fields for the same major blocks, including lower/upper SQ accumulator pairs and repeated CU, EA, UTCL2 router/VML2/walker accumulators.
- `GC_CAC_OVRD_*` registers expose per-block override select/value bitfields with widths varying by block fanout.

The `secacind` block mirrors a small shader-engine CAC interface with `SE_CAC_CNTL`, `SE_CAC_OVR_SEL`, and `SE_CAC_OVR_VAL`.

The `sqind` block exposes shader queue wave and interrupt debug fields:

- `SQ_DEBUG_STS_GLOBAL*` and `SQ_DEBUG_STS_LOCAL` expose busy bits and FIFO/wave-level readbacks.
- `SQ_WAVE_MODE`, `SQ_WAVE_STATUS`, `SQ_WAVE_TRAPSTS`, `SQ_WAVE_HW_ID`, `SQ_WAVE_GPR_ALLOC`, `SQ_WAVE_LDS_ALLOC`, `SQ_WAVE_IB_STS`, `SQ_WAVE_PC_LO/HI`, `SQ_WAVE_INST_DW0/DW1`, `SQ_WAVE_IB_DBG0/DBG1`, `SQ_WAVE_FLUSH_IB`, `SQ_WAVE_TTMP0` through `SQ_WAVE_TTMP15`, `SQ_WAVE_M0`, and `SQ_WAVE_EXEC_LO/HI` define wavefront debug, execution, trap, allocation, instruction-buffer, PC, temporary, and EXEC-mask readback fields.
- `SQ_INTERRUPT_WORD_*` registers define packed context ID, VMID, privilege, trap, status, wave ID, SIMD ID, SE/SH/CU addressing, message type, client ID, encoding, and payload fields used to build or decode SQ interrupt words.

The `didtind` block defines dynamic inductive-droop throttling and EDC fields for four units:

- `DIDT_SQ_*`, `DIDT_DB_*`, `DIDT_TD_*`, and `DIDT_TCP_*` repeat the same broad control model for shader queues, depth block, texture data, and texture cache pipe.
- `CTRL0`, `CTRL1`, `CTRL2`, `STALL_CTRL`, `TUNING_CTRL`, `STALL_AUTO_RELEASE_CTRL`, and `CTRL3` expose DIDT enable/reset/clock override, phase offset, high-power threshold, min/max power, max delta, interval sizing, stall delays, max stalls allowed, throttle policy, trigger/power low bits, stall-pattern width, level combining, stall qualification, force-stall, and stall-delay-enable fields.
- `STALL_PATTERN_1_2`, `3_4`, `5_6`, and `7` pack 15-bit stall patterns, with unused high bits.
- `WEIGHT0_3`, `WEIGHT4_7`, and `WEIGHT8_11` pack four 8-bit weights per register.
- `EDC_CTRL`, `EDC_THRESHOLD`, `EDC_STALL_PATTERN_*`, `EDC_STATUS`, `EDC_STALL_DELAY_*`, `EDC_OVERFLOW`, and `EDC_ROLLING_POWER_DELTA` expose EDC enable/reset/clock override, force-stall, throttle trigger, stall-pattern width, write-power-delta permission, GC/SE EDC enable and policy, status, per-subunit stall delays, overflow counters, and full-width rolling power delta fields.

## Control Flow

There is no local executable control flow. Runtime behavior is created by code outside this header:

1. A caller includes the matching GC 9.0 address and shift/mask headers.
2. The caller selects a register address macro and one or more field macros.
3. Helper macros shift values by `__SHIFT`, apply `_MASK`, and issue MMIO or indirect register reads/writes.
4. Firmware-loading, virtualization, wave-debug, power-tuning, or interrupt code then branches on the extracted register values.

The hardware flows implied by this chunk include CP/MEC/RLC firmware upload, GRBM instance selection, SR-IOV scheduling and reset handling, GC CAC/SE CAC power accounting, SQ wave state capture, SQ interrupt-word decoding, and DIDT/EDC power-throttle programming.

## State

This file stores no software state. It describes the packing of hardware-backed register state.

State represented by these fields includes:

- Firmware and microcode state: CE/MEC/RLC ucode address/data windows and RLC IOV ucode/scratch data.
- Virtualization state: active VF/PF identity, VF enable masks, doorbell status, scheduler metadata, command execution/status, context save location, busy VM masks, reset requests, SDMA save/restore state, and interrupt force/disable masks.
- Indexing and broadcast state: GRBM shader-engine/shader-array/instance selectors, broadcast-write enables, queue/VMID/pipe/ME selectors, and CAM remapping fields.
- Power-accounting state: CAC thresholds, block/signal selectors, per-block weights, accumulators, and override select/value fields across GC, SE, UTCL2, EA, RMI, and CU-related blocks.
- Wave debug state: SQ mode/status/trap flags, hardware IDs, GPR/LDS allocation, IB status/debug data, PC/instruction data, TTMP registers, M0, EXEC masks, and interrupt-word payload fields.
- DIDT/EDC state: enable/reset bits, power thresholds, interval controls, stall policies, stall patterns, per-unit weights, EDC thresholds/status, stall delays, overflow counters, and rolling power deltas.

The macro names imply some access direction, for example `*_STATUS`, `*_BUSY_STATUS`, `*_RESPONSE`, `*_OVERFLOW`, `*_RESET`, `*_SET`, `*_CLR`, and `*_FORCE`, but the header does not encode read-only, write-only, write-one-to-clear, sticky, self-clearing, reset-value, or valid-enumeration semantics.

## Dependencies

Direct dependencies are the C preprocessor and matching generated GC 9.0 register address headers. These masks are not useful on their own; consumers need the corresponding register offsets and AMDGPU register helpers.

Observed include users of `gc_9_0_sh_mask.h` in this repository include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v9_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v9.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_arcturus.c`
- `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v9.c`
- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h`

Representative downstream patterns visible in the tree:

- `gfx_v9_0.c` writes CP and MEC ucode address/data registers during firmware loading and reads SQ wave registers for wave-state dumps.
- `soc15.c` provides GC CAC indirect read/write helpers via `mmGC_CAC_IND_INDEX` and `mmGC_CAC_IND_DATA`.
- Power-management code such as `smu7_powertune.c` uses CAC and DIDT register fields to construct power-tuning tables.
- Similar field names exist in other GC-generation headers, so consumers must include the ASIC-specific header that matches the selected register address file and hardware generation.

## Risks And Invariants

- **Generated-interface fragility:** A wrong shift or mask silently targets the wrong hardware bits. Sensitive areas here include firmware upload windows, RLC IOV scheduling/reset fields, GRBM broadcast fields, SQ wave debug fields, and DIDT/EDC throttle controls.
- **Access semantics are absent:** The macros do not prevent writes to status-only fields or reads from write-only command/clear fields. Correct handling must come from the hardware contract and consumer code.
- **Reserved and unused bits:** Many registers explicitly define `RESERVED` or `UNUSED_0` masks. Read-modify-write consumers should preserve reserved bits unless the hardware documentation says otherwise.
- **Repeated-family drift:** CAC weights/accumulators/overrides and DIDT/EDC fields repeat across many blocks. A generator or merge error can affect one block while neighboring blocks still look correct.
- **Cross-generation hazards:** Some names recur in GC 9.4.x, GC 10.x, GC 11.x, and GC 12.x headers with different field sets or semantics. Reusing GC 9.0 masks with another address map would be unsafe.
- **Full-width masks and high bits:** Many payloads are `0xFFFFFFFFL`, and several control/status bits use bit 31. Consumers should keep operations in 32-bit unsigned register space and avoid signed-long assumptions.
- **Power and virtualization side effects:** DIDT/EDC and SR-IOV fields can affect GPU throttling, scheduling, reset, and interrupt behavior. Incorrect programming can produce hangs, missed interrupts, failed VF/PF transitions, or unstable power behavior.

## Unresolved Cross-Chunk References

- The previous chunk contains the CP/RLC/GRBM register fields immediately before `CP_CE_UCODE_DATA`, including related CP ucode address registers not visible in this slice.
- The next chunk continues after `DIDT_TCP_EDC_ROLLING_POWER_DELTA` and is needed for later DIDT blocks and the rest of the file tail.
- Companion GC 9.0 address headers are required to map these shift/mask macros to MMIO or indirect register offsets.
- Runtime firmware-loading, wave-debug, SR-IOV, CAC, and DIDT/EDC programming sequences are outside this generated header.
- Hardware documentation is required for access permissions, reset values, legal field values, side effects, and sequencing constraints; this chunk only exposes bit layout.


### chunk_1c0bfb174b2d_0013 lines 29733-30033

# Chunk Research: chunk_1c0bfb174b2d_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`  
Line range: 29733-30033

## Scope

This chunk is the final slice of the generated AMD GC 9.0 register shift/mask header. It exports C preprocessor constants only: `__SHIFT` bit offsets and `_MASK` bit masks for Graphics Core MMIO register fields. There are no functions, structs, calls, branches, loops, locks, allocations, or direct register reads/writes in this line range.

The range covers the DBR portion of DIDT control and EDC registers, global DIDT stall event counters for several graphics blocks, EDC counter registers for TA/TCI/TCP/TD, and the file-closing `#endif`.

## Exported APIs and Macro Families

- `DIDT_DBR_CTRL0` through `DIDT_DBR_CTRL3` define Dynamic Inductive Droop Tuning controls for the DBR block. Visible fields include DIDT enable/reset, clock override, stall/tuning/auto-release enables, high-power threshold, auto MPD enable, stall event enable and counter clear, min/max power, max power delta, interval sizing/ratio, throttle policy, trigger throttle low bit, power-level low bit, stall pattern width, level-combine enables, stall qualification, stall selection, forced stall, and stall delay enable.
- `DIDT_DBR_STALL_CTRL`, `DIDT_DBR_TUNING_CTRL`, and `DIDT_DBR_STALL_AUTO_RELEASE_CTRL` expose stall delay limits, maximum allowed stalls, high/low max-power-delta tuning fields, and a 24-bit stall auto-release time field.
- `DIDT_DBR_STALL_PATTERN_1_2`, `_3_4`, `_5_6`, and `_7` define seven DIDT stall pattern fields. Paired registers pack two 15-bit patterns into one 32-bit word with high-bit unused fields; pattern 7 occupies the low 15 bits of its own register.
- `DIDT_DBR_WEIGHT0_3`, `DIDT_DBR_WEIGHT4_7`, and `DIDT_DBR_WEIGHT8_11` define twelve 8-bit weight fields, packed four per register.
- `DIDT_DBR_EDC_CTRL`, `DIDT_DBR_EDC_THRESHOLD`, `DIDT_DBR_EDC_STATUS`, `DIDT_DBR_EDC_STALL_DELAY_1`, `DIDT_DBR_EDC_OVERFLOW`, and `DIDT_DBR_EDC_ROLLING_POWER_DELTA` describe EDC enable/reset/clock/force-stall controls, throttle and stall-pattern selectors, write permission for power delta, GC/SE level-combine controls, a full-width EDC threshold, FSM/throttle status, DBR0/DBR1 EDC stall delays, overflow flags/counters, and full-width rolling power delta state.
- `DIDT_DBR_EDC_STALL_PATTERN_1_2`, `_3_4`, `_5_6`, and `_7` mirror the DIDT stall-pattern packing for EDC-specific stall patterns.
- `DIDT_SQ_STALL_EVENT_COUNTER`, `DIDT_DB_STALL_EVENT_COUNTER`, `DIDT_TD_STALL_EVENT_COUNTER`, `DIDT_TCP_STALL_EVENT_COUNTER`, and `DIDT_DBR_STALL_EVENT_COUNTER` define full-width stall event counter fields for SQ, DB, TD, TCP, and DBR.
- `TA_EDC_CNT`, `TCI_EDC_CNT`, `TCP_EDC_CNT_NEW`, and `TD_EDC_CNT` define small packed EDC error counters for texture/address, texture cache interface, TCP cache/LFIFO/VM/UTCL1/DB RAM paths, and texture data FIFO paths. Field names distinguish SEC, DED, and SED count types where exposed.

## Control Flow and Programming Model

This chunk has no executable control flow. The programming model is implied by the register field names:

- Driver code elsewhere combines these masks and shifts with companion register addresses to compose MMIO writes and extract MMIO read fields.
- DIDT DBR setup likely follows a configure-then-enable pattern: program power thresholds, interval sizes, stall delays, stall patterns, and weights; enable tuning, stall control, auto-release, and event counting; then assert `DIDT_CTRL_EN` or `GC_DIDT_ENABLE`.
- Reset and clear fields such as `DIDT_CTRL_RST`, `EDC_SW_RST`, and `DIDT_STALL_EVENT_COUNTER_CLEAR` imply side-effect writes. The header exposes bit placement only, not pulse width, ordering, readback, or write-one-to-clear semantics.
- Stall-event and EDC count registers imply monitoring paths: software can read full-width or packed counters, observe overflow/status fields, and clear or reset counters through control bits defined in this or nearby chunks.
- The repeated stall-pattern and weight registers imply table-like programming of throttle/stall behavior. The chunk exposes packing widths and positions but not the interpretation of pattern bits, weight scaling, power units, timing units, or legal policy values.

## State Represented

The macros describe hardware bit layout, not software-owned state. Visible hardware state categories include:

- DBR DIDT enablement, reset state, clock override state, stall control, tuning, auto-release, high-power threshold, auto MPD, and stall-event counter control.
- DBR power and interval parameters: min/max power, max power delta, short-term interval size, long-term interval ratio, and high/low tuning deltas.
- DBR stall behavior: delay values, maximum allowed stalls, auto-release time, selected throttle and power-level bit positions, stall pattern bit count, stall selector, forced stall, and stall delay enable.
- Seven DIDT stall patterns and seven EDC stall patterns, each represented as 15-bit pattern fields with explicit unused regions.
- Twelve DBR weighting fields, each 8 bits wide.
- EDC state for enable/reset/clock override, forced stall, throttle trigger, stall-pattern width, power-delta write allowance, GC/SE EDC enables or level combines, threshold, FSM state, throttle level, DBR0/DBR1 stall delay, overflow, and rolling power delta.
- Full-width DIDT stall event counters for SQ, DB, TD, TCP, and DBR.
- Packed EDC error counts for TA, TCI, TCP, and TD memories/FIFOs, including single-error-corrected, double-error-detected, and single-error-detected categories as named by the generated fields.

## Dependencies and Consumers

This header slice depends only on C preprocessor inclusion and AMD's generated ASIC register-header naming convention. It must be paired with companion GC 9.0 register address/base-index headers that define the actual MMIO offsets for the `DIDT_DBR_*`, `DIDT_*_STALL_EVENT_COUNTER`, and `*_EDC_CNT*` registers.

Expected consumers are AMDGPU GC power-management, reliability, and low-level register-access code that use register offset, mask, and shift triples to read-modify-write hardware registers. This chunk does not define enum values, reset defaults, valid ranges, units, signedness, latch timing, counter saturation behavior, interrupt behavior, or clock/power prerequisites.

## Risks

- These constants directly define MMIO bit placement. Any incorrect shift or mask can corrupt adjacent control, threshold, status, or counter fields in the same register.
- Several registers mix control bits, side-effect bits, and reserved or unused high bits. Callers must preserve unrelated fields and use hardware-specific reset/clear semantics that are not documented in this generated header.
- Full-width masks use `0xFFFFFFFFL`, and high-bit masks use `L`-suffixed constants such as `0xFFFF0000L` and `0xFF800000L`. Consumers should treat these as unsigned 32-bit MMIO fields rather than relying on signed long behavior across platforms.
- The packed EDC counters are mostly 2-bit fields. Software that aggregates counts must account for narrow field width, possible saturation or wrap behavior, and any external clear/reset mechanism not visible here.
- The field names expose SEC/DED/SED categories but not how the hardware increments, clears, or reports them. Misinterpreting these fields could produce incorrect reliability telemetry.
- Repeated DIDT and EDC stall-pattern layouts invite copy/paste or table-index mistakes, especially because paired pattern registers place the first pattern in bits 0-14 and the second in bits 16-30, leaving bit 15 and bit 31 unused.

## Unresolved Cross-Chunk References

- Earlier chunks are required to understand the preceding DIDT register families and whether DBR mirrors SQ, DB, TD, TCP, or other block-specific DIDT layouts.
- Companion GC 9.0 address/base-index headers are required to bind these masks and shifts to actual MMIO register addresses.
- Driver source outside this header is required to resolve legal values, units, sequencing, reset/clear side effects, counter lifetime, overflow handling, and power/clock gating requirements.
- The chunk ends at the file-closing `#endif`, so there are no later lines in this source file for continuation. Any remaining context must come from adjacent generated headers or consuming AMDGPU driver code.

