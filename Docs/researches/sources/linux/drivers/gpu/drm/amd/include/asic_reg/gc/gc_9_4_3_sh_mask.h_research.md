# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_c94013e3cc03_0001: lines 1-2411
- chunk_1c5d7b7c777a_0002: lines 2412-4808
- chunk_74ef5e14a05b_0003: lines 4809-7183
- chunk_505555aa98fe_0004: lines 7184-9544
- chunk_a6c42b0a2aa9_0005: lines 9545-11977
- chunk_3d5e606052d8_0006: lines 11978-14509
- chunk_7b4728f0fdc5_0007: lines 14510-16935
- chunk_b912ff47b97f_0008: lines 16936-19513
- chunk_6c4883bea9c0_0009: lines 19514-21923
- chunk_82e9100bc62b_0010: lines 21924-24645
- chunk_639f6ca783e3_0011: lines 24646-27099
- chunk_5d07c7f321ba_0012: lines 27100-29470
- chunk_a23939ec4c63_0013: lines 29471-31649

## Synthesized Findings

### chunk_c94013e3cc03_0001 lines 1-2411

# Chunk Research: chunk_c94013e3cc03_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`
Line range: 1-2411

## Scope

This chunk is the opening slice of the generated AMD GC 9.4.3 register shift/mask header. It contains the license comment, include guard start, address-block comments, and preprocessor constants only. There are no C functions, structs, enums, storage definitions, inline helpers, branches, loops, or executable statements in this range.

The visible API surface is 2,173 `#define` entries. The naming convention is the generated AMD register-header contract: `REGISTER__FIELD__SHIFT` gives the low bit position of a field, and `REGISTER__FIELD_MASK` gives the packed mask for that field. Consumers combine these field constants with matching register address macros from `gc_9_4_3_offset.h`.

## APIs And Data Defined

The chunk defines field metadata across four GC address blocks:

- `xcd0_gc_grbmdec`: graphics register bus manager fields for global status, per-shader-engine status, soft reset, read/write/IOV/RSMU error capture, trap registers, graphics queue selection, RSMU/IH credit configuration, UTCL2 invalidation ranges, scratch registers, fence ranges, power-control request halt bits, and async VF violation data.
- `xcd0_gc_cpdec`: command processor fields for CPC/CPF debug selectors, CPC/CPF/CP busy and stalled status, GRBM free-count readbacks, MEC control and instruction/header dumps, scratch-index/data access, halt hysteresis, CE/DE comparison counters, ring and queue read/write pointer state, ROQ/STQ/MEQ/CEQ thresholds and availability, command-index/data access, interrupt/debug control, and privileged-violation address capture.
- `xcd0_gc_padec`: primitive assembler, scan converter, vertex grouper/tessellator, input assembler, and work distributor fields. Visible groups include VGT DMA/FIFO/cache/reset/debug controls, IA/VGT/WD busy status, primitive and shader-array configuration, WD/IA UTCL1 controls and status, VGT system/wave limits, DMA primitive/control fields, WD buffer resources, PA clip/setup/scan-converter status and enhancement registers, binner event/performance controls, PA UTCL1 controls, and tile-steering override fields.
- `xcd0_gc_sqdec`: shader queue fields starting at `SQ_CONFIG` and ending mid-register in `SQ_UTCL1_CNTL2`. Visible groups cover SQ/SQC/LDS configuration, random wave priority, register credits, FIFO sizes, DSM/error-injection controls, runtime config, global debug status, shader memory bases/config, timeout config/status, MFMA port-D read config, shader clock/cache gating, shader-rate config, interrupt auto-mask/message control, debug perfcount trap, and SQ UTCL1 controls.

The first lines also define the include guard `_gc_9_4_3_SH_MASK_HEADER`, making this chunk responsible for the header's one-time inclusion boundary. The closing `#endif` is outside the requested range.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time flow is the include guard opened at lines 23-24.

Runtime control flow is indirect and lives in consumers:

1. GC 9.4.3 driver code includes `gc_9_4_3_offset.h` for register addresses and this header for bit fields.
2. Register helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, `SOC15_REG_OFFSET`, `RREG32`, and `WREG32` use the generated names to construct or decode 32-bit MMIO values.
3. The resulting values are written to or read from hardware registers to poll idle state, halt engines, program debug/status controls, manage VM invalidation controls, or inspect error/status fields.

The field constants in this chunk therefore participate in hardware programming sequences, but the chunk itself does not sequence any operations, enforce delays, take locks, poll status, or handle errors.

## State And Data Effects

This header slice has no local mutable state and performs no reads or writes. Its constants describe mutable GPU hardware state:

- GRBM fields expose global and per-SE busy/clean status, CP/RLC/GFX/CPC/CPF/CPG reset bits, read/write/IOV violation latches, trap matching data, scratch registers, queue selection fields, and power/UTCL2 controls.
- CP fields describe command submission and queue machinery state: MEC/CPC/CPF/CP busy/stall bits, ring/ROQ/STQ/MEQ/CEQ pointer and capacity counters, command-indexed debug access, parser halt/step/reset bits, and privileged violation reporting.
- PA/VGT/IA/WD fields describe frontend graphics state: primitive setup, DMA control, input-assembler and work-distributor busy state, UTCL1 fault/retry/PRT status, binner event encoding, scan-converter optimization controls, and tile steering.
- SQ fields describe shader-core configuration and diagnostics: SQC cache sizing/behavior, LDS reporting/clock gating, SQ register credits/FIFO sizing, DSM injection controls, timeout status, shader memory addressing, shader rate controls, interrupt masking, and SQ UTCL1 invalidation/cache behavior.

Incorrect constants do not corrupt memory inside this header, but they can cause consumers to set, clear, or test the wrong hardware bits. That can lead to failed idle detection, incorrect reset sequencing, lost error reporting, broken queue debug access, invalid VM/TLB behavior, or misconfigured graphics/shader pipeline controls.

## Dependencies

- The direct matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_offset.h`; it supplies `mm...` address macros for the field names in this file.
- Direct consumers found in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gc_9_4_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_2.c`, and `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_v9.c`.
- Common AMDGPU register helpers and token-pasting field helpers depend on exact macro spellings. The `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` forms are part of the source API, not just comments.
- The numeric values are generated ASIC contract data. Similar macro families exist in other GC-generation headers, but GC 9.4.3 values must stay synchronized with this ASIC's offset header and hardware register database.
- Many fields describe cross-block hardware interactions, such as GRBM status bits reporting CP/CPF/CPC/CPG/PA/SQ activity, PA binner event encodings naming CP/SQ/DB/CB events, and UTCL1/UTCL2 invalidation bits shared with VM/cache programming paths. The sequencing rules for those interactions are outside this macro file.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A single wrong shift or mask can silently target an unrelated register field while still compiling cleanly.
- Macro spelling is an API. Renaming a field or register breaks token-pasting consumers and generated register tables even if the numeric value remains correct.
- The shift/mask pairs must stay consistent: each field's mask must cover the bit range implied by its shift and width. Full-width masks such as `0xFFFFFFFFL` are valid payload fields and should not be narrowed by cleanup.
- The file is generated-style data. Manual edits risk divergence from AMD's register database, the matching offset header, and related GC generation headers.
- Status and reset fields are high risk because consumers use them in idle polling and recovery paths. For example, GRBM busy masks gate reset decisions, and `CP_ME_CNTL` halt/step/reset masks control command-processor engines.
- Repeated or parallel register families must remain aligned. Examples include `GRBM_STATUS_SE0` through `SE3`, scratch registers 0-7, fence ranges 0-1, CP ring pointer families, ROQ/CEQ status families, and many PA/SQ UTCL1 controls.
- Several fields are diagnostic, privileged, or virtualization related, including read/write/IOV error latches, VFID/VMID fields, TMZ/secure-write violation bits, trap registers, privileged violation address, and async VF violation data. Wrong masks can hide or misreport isolation/security faults.
- Some visible field names include reserved, obsolete, spare, chicken-bit, and debug controls. Their names do not imply they are safe to ignore; consumers may depend on exact values for silicon workarounds or debug paths.

## Unresolved Cross-Chunk References

- This range opens the file-level include guard but does not include the closing `#endif`, which appears later in the same header.
- The chunk ends inside `SQ_UTCL1_CNTL2`: shifts and early masks are visible through `SQ_UTCL1_CNTL2__FORCE_SNOOP_MASK` at line 2411, while `FORCE_GPUVM_INV_ACK_MASK`, `RETRY_TIMER_MASK`, `FORCE_FRAG_2M_TO_64K_MASK`, and `PREFETCH_PAGE_MASK` are immediately after this chunk.
- Later SQ registers beginning with `SQ_UTCL1_STATUS` and `SQ_FED_INTERRUPT_STATUS` are outside the range, so the SQ block is incomplete here.
- Absolute MMIO addresses and base-index information are not present in this chunk; they require `gc_9_4_3_offset.h`.
- The actual programming paths for GRBM idle checks, CP halt/reset, queue management, binner events, UTCL1/UTCL2 invalidation, shader configuration, and virtualization/error handling live in consumer C files and hardware documentation, not in this header slice.


### chunk_1c5d7b7c777a_0002 lines 2412-4808

# Chunk Research: chunk_1c5d7b7c777a_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`  
Line range: 2412-4808

## Scope

This chunk covers a middle slice of the generated GC 9.4.3 shader/register mask header. It is a C preprocessor API surface, not executable driver code. The slice contains `#define` constants for bit shifts and masks used to pack, unpack, and test fields in AMD GPU register values.

The range starts inside the `SQ_UTCL1_CNTL2` register block at mask definitions for GPUVM invalidate acknowledgement, retry timer, fragmentation, and prefetch-page fields. It then covers complete `SQ`, `SQC`, `LDS`, `SP0`, `SP1`, `SX`, and `SPI` register-field blocks through the first `SPI_CSQ_WF_ACTIVE_COUNT_6__COUNT__SHIFT` definition. The chunk therefore has partial context at both boundaries.

There are 2,181 macro definitions in this line range: 1,089 `__SHIFT` definitions and 1,092 `_MASK` definitions. By prefix, the slice is dominated by `SQ` shader-queue fields, followed by `SQC` shader-cache fields and `SPI` shader-processor-input fields.

## APIs And Register Surface

The visible API pattern is consistent:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit position for a field.
- `<REGISTER>__<FIELD>_MASK` gives the mask for that field within a 32-bit register value.
- Callers use these macros directly with shifts, bitwise masks, or helper macros such as `REG_SET_FIELD()` and `REG_GET_FIELD()`.

Major register families in this chunk include:

- `SQ_UTCL1_STATUS`, `SQC_ICACHE_UTCL1_*`, and `SQC_DCACHE_UTCL1_*`: status and control fields for shader and shader-cache UTCL1 interactions, including detected faults/retries/PRT events, invalidate controls, request modes, client IDs, ATC behavior, XNACK behavior, queue modes, and probe status.
- `SQ_FED_INTERRUPT_STATUS`, `SQ_HOSTTRAP_STATUS`, `SQ_CMD`, `SQ_IND_INDEX`, and `SQ_IND_DATA`: fields used for shader interrupt status, host trap status, wave/SIMD/thread indirect indexing, and command construction.
- `SQ_CONFIG1`, `SQ_CGTS_CONFIG`, `SQ_DEBUG`, `SQ_DEBUG_FOR_INTERNAL_CTRL`, and `SQ_PERF_SNAPSHOT_CTRL`: configuration, debug, clock/power/perf, and snapshot-control fields. These include many `DISABLE_*` and `ENABLE_*` toggles affecting co-execution, MGCG, XNACK retry checks, VGPR behavior, snapshot traps, and DED halt behavior.
- `SQC_DSM_CNTL*`, `SQC_EDC_*`, `SQ_EDC_*`, `LDS_*_ERR_STATUS_*`, `SP0_*_ERR_STATUS_*`, and `SP1_*_ERR_STATUS_*`: diagnostic/error-injection and EDC reporting masks for instruction/data cache structures, LDS, and shader processors. Fields describe UE/CE/DED/SEC/FUE status, block IDs, syndrome values, memory IDs, bank/group IDs, and error-injection selection.
- `SQ_DS_*`, `SQ_EXP_*`, `SQ_FLAT_*`, `SQ_GLBL_*`, `SQ_INST`, `SQ_MIMG_*`, `SQ_MTBUF_*`, `SQ_MUBUF_*`, `SQ_SCRATCH_*`, `SQ_SMEM_*`, `SQ_SOP*`, `SQ_V*`: instruction-token decode fields for shader instruction categories. Most expose `ENCODING`, source/destination selectors, opcodes, literal constants, addresses, data lanes, or instruction modifiers.
- `SQ_THREAD_TRACE_WORD_*`: token layouts for thread-trace records, including common token fields, events, instruction records, program-counter halves, user-data halves, issue bundles, misc/perf records, register records, timestamp halves, wave records, and wave-start metadata.
- `SQ_BUF_RSRC_WORD*`, `SQ_IMG_RSRC_WORD*`, `SQ_IMG_SAMP_WORD*`, `SQ_FLAT_SCRATCH_WORD*`, and `SQ_M0_GPR_IDX_WORD`: packed resource descriptor and scratch-register fields, including base addresses, stride, format, cache policy, type, swizzle, dimensions, hash fields, LOD/border/filter controls, and resource-level values.
- `SX_DEBUG_BUSY` and `SX_DEBUG_1`: shader export/backend debug fields in the `xcd0_gc_shsdec` address block that begins inside this chunk.
- `SPI_*`: shader processor input fields for PS wave limits, phase, debug reads, DSM/EDC control, UE/CE error statuses, debug busy flags, PS CU enable masks, waveform lifetime counters/status, light-busy counters, CU masks, GDS credits, export/scoreboard buffer sizes, and CSQ active-wave counters.

## Control Flow

There is no executable control flow in this header. The operational flow is indirect and compile-time:

1. A GC 9.4.3 driver source includes `gc_9_4_3_offset.h` for register addresses and this header for bit-field layout.
2. Driver code reads or constructs a 32-bit register value.
3. The code uses these `__SHIFT` and `_MASK` constants, either manually or through `REG_SET_FIELD()`/`REG_GET_FIELD()`, to write or inspect individual fields.
4. The resulting value is passed to the SOC15 register access helpers for the selected GC/XCC instance.

This split matters because the masks in this file are meaningful only when paired with the correct GC 9.4.3 register address macros from the companion offset header. For example, `SQ_IND_INDEX__WAVE_ID__SHIFT` and related fields are used by `gfx_v9_4_3.c` when selecting wave/SIMD/thread state through the SQ indirect index/data registers, while the actual register addresses are supplied separately.

## State And Invariants

- The file encodes hardware register layout state for the GC 9.4.3 ASIC family. These values are effectively a hardware ABI between driver code and GPU registers.
- All visible field masks are 32-bit constants, usually with an `L` suffix. Some masks are narrow 16-bit-style values for trace words or subword status fields, while others span full 32-bit words such as `DATA`, `TIME`, or `ENCODING`.
- For a given field, the mask must correspond to the same bit range as the shift. A mismatch would silently corrupt register programming or status decoding.
- The register comments define logical grouping. The preprocessor itself does not enforce register boundaries, field widths, access permissions, or reset values.
- Repeated numbered families are intentionally separate registers or record words, not duplicates to collapse. Examples include `SPI_WF_LIFETIME_LIMIT_0` through `_9`, `SPI_WF_LIFETIME_STATUS_0` through `_20`, `SPI_CSQ_WF_ACTIVE_COUNT_0` through the partial `_6` block, and the split resource/trace word families.
- Several blocks describe diagnostic, debug, error-injection, or EDC behavior. These macros may be compiled into debug, recovery, perf, KFD, or RAS paths even when not heavily referenced in the immediately adjacent GC 9.4.3 C file.

## Dependencies

- Included by GC 9.4.3-specific driver sources: `amdgpu/gfx_v9_4_3.c`, `amdgpu/gfxhub_v1_2.c`, `amdgpu/amdgpu_amdkfd_gc_9_4_3.c`, and `amdkfd/kfd_device_queue_manager_v9.c`.
- Depends conceptually on `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_offset.h`, which supplies the corresponding `reg*` address and base-index macros.
- Depends on SOC15 register access and bitfield helpers, especially `REG_SET_FIELD()` and `REG_GET_FIELD()`, which expect the `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` naming convention.
- Shares many register-family names with other generated AMD ASIC headers such as GC 9.0, 9.1, 9.4.2, 10.x, 11.x, and 12.x. Similar names do not guarantee identical masks; this GC 9.4.3 slice has ASIC-specific widths in places such as CSQ active-wave counters.
- The chunk relies on generated hardware XML/register specifications outside this repository slice; no source generator or authoritative register spec is visible in these lines.

## Risks

- Manual edits are high risk. A single wrong mask or shift can change hardware programming, status decoding, debug output, wave inspection, or error handling without compiler warnings.
- The line range starts mid-register. The `SQ_UTCL1_CNTL2` shifts and earlier masks are in the previous chunk, so this chunk alone cannot validate that register's full field layout.
- The range ends mid-register at `SPI_CSQ_WF_ACTIVE_COUNT_6__COUNT__SHIFT`; the matching `EVENTS` shift and both masks are outside this chunk. Any per-file summary must merge the next chunk before describing that block as complete.
- Register names are reused across ASIC generations. Copying values from another `*_sh_mask.h` file can be incorrect even when the macro names match.
- Some macros expose controls with strong side effects, including cache/TLB behavior, GPUVM invalidation, EDC disable/injection, trap/debug control, SQ command dispatch, and CU enable masks. Incorrect field use can cause hangs, missed faults, false RAS reports, or incorrect wave-state reads.
- Many fields are only layout declarations, not semantic documentation. Names such as `SPARE`, `UNUSED`, `RESERVED`, `DATA`, `HASH`, or `TYPE` need hardware-spec context before changing driver behavior based on them.
- The chunk includes packed instruction and trace-token decoders. Width changes here can break tooling that interprets shader traces or instruction words, even if ordinary register initialization paths still compile.

## Unresolved Cross-Chunk References

- Lines before 2412 contain the beginning of `SQ_UTCL1_CNTL2`, including the register comment, all shifts, and earlier masks. Full validation of `SQ_UTCL1_CNTL2` requires the previous chunk.
- Lines after 4808 complete `SPI_CSQ_WF_ACTIVE_COUNT_6` and continue with later SPI register families. Full validation of CSQ active-count registers requires the next chunk.
- The companion `gc_9_4_3_offset.h` file is required to map these bit fields to concrete register addresses and address blocks.
- Runtime meaning depends on users in `gfx_v9_4_3.c`, `gfxhub_v1_2.c`, KFD queue-management code, RAS/debug paths, and SOC15 access helpers. This chunk exposes the macros but not the code paths that choose values or perform MMIO.
- Hardware reset values, access permissions, write-one-to-clear semantics, and field enumerations are not present in this chunk and must be resolved from generated defaults, enum headers, register specs, or adjacent driver code.


### chunk_74ef5e14a05b_0003 lines 4809-7183

# Chunk Research: chunk_74ef5e14a05b_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`  
Line range: 4809-7183

## Scope

This chunk is a generated AMDGPU GC 9.4.3 shader-mask/register-field header segment. It contains C preprocessor `#define` macros for register field shifts and bit masks. The range starts in the tail of an SPI block, then covers address blocks `xcd0_gc_tpdec`, `xcd0_gc_gdsdec`, `xcd0_gc_rbdec`, and the beginning of `xcd0_gc_ea_gceadec`.

There are no functions, structs, enums, inline helpers, loops, branches, or runtime statements in this chunk. The exported surface is a dense set of compile-time macros using the pattern `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. In this line range there are 2,188 `#define` entries, mostly paired shift/mask definitions.

## APIs And Exports

- Tail SPI exports at lines 4809-4876 include `SPI_CSQ_WF_ACTIVE_COUNT_6/7`, `SPI_LB_DATA_WAVES`, per-CU wave-use counters for HSGS/VSPS/CS, debug-read data fields, and `SPI_P0/P1_TRAP_SCREEN_*` base/mask/GPR-min fields.
- `xcd0_gc_tpdec` at lines 4877-5143 exports texture data/address control fields:
  - `TD_*` macros for control, status, power control, UE/CE EDC status, DSM controls, and scratch.
  - `TA_*` macros for power control, credit/control settings, auxiliary determinism and swizzle knobs, feature controls, busy/status fields, DSM/error-injection controls, EDC status, and scratch.
- `xcd0_gc_gdsdec` at lines 5144-5435 exports Global Data Share field macros:
  - `GDS_CONFIG`, `GDS_CNTL_STATUS`, `GDS_ENHANCE2`, protection-fault and VM-protection-fault status fields.
  - EDC counters and status fields such as `GDS_EDC_CNT`, `GDS_EDC_GRBM_CNT`, `GDS_EDC_OA_DED`, `GDS_EDC_OA_PHY_CNT`, `GDS_EDC_OA_PIPE_CNT`, `GDS_UE_ERR_STATUS_*`, and `GDS_CE_ERR_STATUS_*`.
  - DSM controls, error-injection controls, and watchdog counter fields.
- `xcd0_gc_rbdec` at lines 5436-6603 exports render-backend, graphics-block, and color/depth buffer masks:
  - `DB_DEBUG` through `DB_DEBUG4` expose many depth/stencil debug, compression, cache, stall, and workaround fields.
  - `DB_CREDIT_LIMIT`, `DB_WATERMARKS`, `DB_SUBTILE_CONTROL`, `DB_FREE_CACHELINES`, FIFO depth registers, exception/ring controls, RMI cache policy, and DFSM controls expose depth-buffer scheduling and buffering fields.
  - `CC_RB_REDUNDANCY`, `CC_RB_BACKEND_DISABLE`, `GC_USER_RB_REDUNDANCY`, and `GC_USER_RB_BACKEND_DISABLE` expose backend-disable and redundancy field layouts.
  - `GB_ADDR_CONFIG`, `GB_ADDR_CONFIG_READ`, `GB_BACKEND_MAP`, `GB_GPU_ID`, and `CC_RB_DAISY_CHAIN` expose graphics-block topology, tiling, backend-map, GPU-id, and daisy-chain fields.
  - `GB_TILE_MODE0` through `GB_TILE_MODE31` and `GB_MACROTILE_MODE0` through `GB_MACROTILE_MODE15` export repeated tile and macrotile field layouts.
  - `CB_HW_CONTROL`, `CB_HW_CONTROL_1`, `CB_HW_CONTROL_2`, `CB_HW_CONTROL_3`, `CB_HW_MEM_ARBITER_RD`, `CB_HW_MEM_ARBITER_WR`, and `CB_DCC_CONFIG` expose color-buffer control, cache/FIFO sizing, arbitration, and DCC configuration fields.
- `xcd0_gc_ea_gceadec` begins at line 6604 and continues through the chunk end. Visible exports cover GCEA DRAM and IO request arbitration:
  - DRAM read/write client-to-group maps for client IDs 0-31.
  - DRAM group-to-VC maps, lazy accumulation delay/threshold/timeout fields, CAM control fields, page-burst limits, priority aging, queuing, fixed priority, urgency, and priority quantum fields.
  - IO read/write client-to-group maps for client IDs 0-31, combine-flush timers/modes, group burst limits, and the start of IO read/write priority-aging definitions. The `GCEA_IO_WR_PRI_AGE` block is cut off by the chunk boundary.

These macros are the public include-time API of the chunk. Consumers include this header and combine these masks with register values, typically through AMDGPU register access helpers or generated register tables elsewhere in the driver.

## Control Flow

This chunk has no executable control flow. Its compile-time structure is:

1. Continue the SPI field definition sequence that began in a prior chunk.
2. Start `// addressBlock: xcd0_gc_tpdec` and emit TD/TA register field layouts.
3. Start `// addressBlock: xcd0_gc_gdsdec` and emit GDS register field layouts.
4. Start `// addressBlock: xcd0_gc_rbdec` and emit DB/GB/CB/RB field layouts, including large repeated tile-mode and macrotile-mode groups.
5. Start `// addressBlock: xcd0_gc_ea_gceadec` and emit GCEA DRAM/IO arbitration field layouts until the line-range boundary.

Ordering still matters for generated-header review and chunk merging. The compiler resolves macros by name, but the address-block comments and register order preserve the hardware-spec grouping and make it possible to compare this file against matching offset/default headers.

## State And Data Model

The represented state is the bit-level layout of GC 9.4.3 hardware registers. Every register field is modeled by a shift value and a mask literal:

- `__SHIFT` macros specify the least-significant bit position for a field.
- `_MASK` macros specify the occupied bits, usually as a 32-bit hexadecimal literal with an `L` suffix.
- Register names group fields by hardware unit, while field names indicate flags, counters, IDs, credits, delays, queueing controls, debug controls, EDC status, or topology parameters.

Important field families visible here:

- SPI counter and trap-screen state: active wave counts/events, local-buffer wave counters, debug-read data, trap-screen memory base low/high fields, and GPR minimums for two SPI pipes or partitions.
- TD/TA pipeline state: texture data/address credits, busy bits, power/clock control bits, determinism-disable flags, gather/swizzle feature toggles, DSM single-write and error-injection controls, EDC address/error/count fields, and scratch fields.
- GDS state: shader-array phase selection, GDS busy/status bits, protection fault identity and address fields, VM protection-fault metadata, EDC counters, OA DED/SEC tracking by ME/pipe/memory type, DSM and injection timing controls, watchdog counter fields, and UE/CE status records.
- RB/DB/CB/GB state: depth/stencil debug and workaround flags, cache/compression control fields, watermarks, FIFO depths, exception/ring controls, RMI cache policy, DFSM in-flight/watchdog/flush controls, backend disable/redundancy state, address and tiling topology, backend map/GPU ID fields, color buffer cache/FIFO sizing, memory arbitration weights, and DCC cache/combiner controls.
- GCEA state: 2-bit client-group mappings for DRAM and IO clients, group-to-virtual-channel routing, read/write lazy coalescing parameters, CAM thresholds, burst limits, priority aging coefficients, queueing/fixed/urgency priority settings, and priority quantum fields.

Several repeated families use exact shift progressions that are easy to validate mechanically: client IDs 0-31 are packed as 2-bit fields across `MAP0` and `MAP1`, group aging fields often use 3-bit slots, and tile/macrotile modes repeat the same field layout across numbered registers.

## Dependencies

This chunk depends on the wider generated header context for:

- The include guard and file-level comments, which are outside this range.
- Earlier and later macro definitions in `gc_9_4_3_sh_mask.h`; this chunk starts after prior SPI definitions and ends before the GCEA IO priority block is complete.
- Matching GC 9.4.3 offset/register-name headers in the same AMDGPU ASIC register tree. This file defines field positions only; it does not define register addresses.
- Downstream AMDGPU code that expects these macro names to match hardware register tables exactly. Typical consumers use masks and shifts to compose or decode MMIO register values.
- The generated naming convention shared by other ASIC versions under `drivers/gpu/drm/amd/include/asic_reg/gc/`.

There are no local `#include` directives or direct C symbol dependencies inside this line range.

## Risks And Fragility

- This file is almost certainly generated from hardware register specifications. Manual edits to one mask or shift can silently corrupt register programming or status decoding without a type-system error.
- Shift/mask pairs must agree. A wrong mask width or shifted position can pass preprocessing but cause field extraction or insertion bugs at runtime.
- Repeated blocks are copy/paste-sensitive. Examples include `GB_TILE_MODE0-31`, `GB_MACROTILE_MODE0-15`, GCEA client maps, DRAM-vs-IO arbitration blocks, and read-vs-write priority blocks.
- Some fields cover high or reserved bits, such as `UNUSED` or `RESERVED` masks. Consumers may rely on these masks for preserving or clearing reserved bits; generator drift could change write safety.
- The chunk contains many debug, workaround, determinism, power, EDC, and error-injection controls. Incorrectly named or shifted fields could affect performance tuning, error reporting, or diagnostics rather than producing immediate compile failures.
- Address-block comments are nonsemantic to the preprocessor but important for maintainability and for aligning with offset/default files. Moving macros across comments can confuse review and generated-diff workflows.
- The line-range boundary cuts through a register family. A merged report must not treat the visible `GCEA_IO_WR_PRI_AGE` definitions as the complete GCEA IO priority section.

## Unresolved Cross-Chunk References

- The beginning of the SPI sequence is in an earlier chunk. This report sees the tail of `SPI_CSQ_WF_ACTIVE_COUNT_6` and the complete `SPI_CSQ_WF_ACTIVE_COUNT_7`, but not the earlier active-count registers.
- The header guard, license/banner, and top-level generation metadata are outside this chunk.
- The `GCEA_IO_WR_PRI_AGE` block continues after line 7183. Later chunks are needed for the remaining masks and any following `GCEA_IO_*` priority/queueing/urgency/quantum fields.
- Matching register address macros and default-value macros are outside this file/range. Full interpretation requires corresponding `gc_9_4_3_offset.h`, other GC 9.4.3 generated headers, and AMDGPU call sites that read or write these fields.
- Whole-file merge should verify that every `__SHIFT` macro visible here has the expected matching `_MASK` macro, especially at the start and end chunk boundaries where register blocks are split.


### chunk_505555aa98fe_0004 lines 7184-9544

# Chunk Research: chunk_505555aa98fe_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`
Line range: 7184-9544

## Overview

This chunk is a generated GC 9.4.3 ASIC register shift/mask header fragment. It contains preprocessor constants only: no functions, structs, enums, includes, or conditional compilation appear in the requested range.

The visible range exports 2,183 register-field macros: 1,090 `__SHIFT` constants and 1,093 `_MASK` constants. The line range begins inside the `GCEA_IO_WR_PRI_AGE` register field list and ends inside `UTCL2_CE_ERR_STATUS_HI`, so both boundaries require adjacent chunks for complete register coverage.

The chunk spans several generated address blocks:

- `xcd0_gc_ea_gceadec2`: GCEA arbitration, queueing, DRAM/IO priority, SDP credit/reserve, misc, latency sampling, perf counter, MAM, DSM, TCC/XBR, probe, error, backdoor credit, and enable fields.
- `xcd0_gc_ea_pwrdec`: GCEA clock-gating control.
- `xcd0_gc_rmi_rmidec`: RMI general control/status, subblock status, XBAR, probe, UTC/XNACK, UTCL1, TCIW formatter, scoreboard, clock, and spare registers.
- `xcd0_gc_utcl2_atcl2dec`: ATC L2 translation/cache control, status, DSM, clock/power, and CE/UE error fields.
- `xcd0_gc_utcl2_vml2pfdec`: VM L2 control/status, dummy/protection-fault handling, context identity aperture, bank selection, cache parity, clock gating, VML2/UTCL2 ECC control/status, and CE/UE error fields.

## APIs

The exported API is the generated macro namespace consumed by AMDGPU/KFD register helpers:

- Each hardware field is encoded as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Values are hexadecimal integer constants; masks use the `L` suffix and are intended for 32-bit MMIO bit extraction/composition.
- Register comments such as `//GCEA_SDP_ARB_DRAM` and address-block comments separate hardware blocks but do not affect preprocessing.

Main macro families visible in this chunk:

- `GCEA_IO_*` covers read/write priority queueing, fixed priority, urgency, per-CID urgency masking, quantized priority, and the tail of write priority aging from the previous chunk.
- `GCEA_SDP_*` covers DRAM/final arbitration weights, DRAM/IO priority classification, command/data credit configuration, tag/VCC/VCD reserve thresholds, request chaining/combining, backdoor credits, and SDP enable.
- `GCEA_MISC`, `GCEA_MISC2`, `GCEA_LATENCY_SAMPLING`, `GCEA_MAM_CTRL*`, and `GCEA_DSM_CNTL*` expose EA/GCEA configuration, latency sampling controls, memory access module controls, and DSM selection/injection controls.
- `GCEA_PERFCOUNTER*` and `GCEA_PERFCOUNTER_RSLT_CNTL` expose counter result and selector fields.
- `GCEA_UE_ERR_STATUS_*`, `GCEA_CE_ERR_STATUS_*`, and `GCEA_ERR_STATUS` expose uncorrectable/correctable error address, memory ID, counters, poison/fed/fue/interrupt, and reserved status fields.
- `RMI_*` covers request-management interface controls, status, XBAR arbitration, UTCL1 behavior, UTC unit/XNACK controls, TCIW formatter, scoreboard controls/status, clocks, debug, and spare fields.
- `ATC_L2_*` covers ATC L2 translation request counts, cache modes, invalidation/status, DSM controls for 4K/32K/2M pages, memory power, clock gating, and CE/UE error capture.
- `VM_L2_*`, `VM_DUMMY_PAGE_FAULT_*`, and `VM_L2_PROTECTION_FAULT_*` cover VM L2 enable/cache/fault controls, fault addresses/status, default fault address, identity aperture/physical offset, bank selection, parity, and clock gating.
- `VML2_*`, `VML2_WALKER_*`, and `UTCL2_*` cover memory ECC index/control/status, EDC mode/configuration, and CE/UE error status for VM L2, walker, and UTCL2 memories.

No callable C API is implemented here. Consumers combine these macros with matching offset symbols from `gc_9_4_3_offset.h` and helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32_SOC15`, and `WREG32_SOC15`.

## Control Flow

There is no runtime control flow in this chunk. Its only behavior is compile-time preprocessor substitution.

The ordering mirrors the generated hardware register map:

1. The range starts with the remaining masks for `GCEA_IO_WR_PRI_AGE`.
2. GCEA priority, arbitration, credit, misc, performance, MAM, DSM, probe, error, SDP, and power-control registers follow.
3. RMI register definitions follow under `xcd0_gc_rmi_rmidec`.
4. ATC L2 register definitions follow under `xcd0_gc_utcl2_atcl2dec`.
5. VM L2 protection-fault and ECC/error definitions follow under `xcd0_gc_utcl2_vml2pfdec`.
6. The range stops before the last two `UTCL2_CE_ERR_STATUS_HI` masks and before the next `xcd0_gc_utcl2_vml2vcdec` address block.

Runtime control is supplied by driver code that includes this header. For example, `gfxhub_v1_2.c`, `gfx_v9_4_3.c`, `amdgpu_amdkfd_gc_9_4_3.c`, and `kfd_device_queue_manager_v9.c` include this generated mask header or its matching offset header and use generic AMDGPU register helpers to read, write, and update fields.

## State

This chunk defines static hardware state layout rather than mutable software state. The constants describe which bits in MMIO registers represent each hardware field.

Important state groups visible in the chunk:

- EA/GCEA scheduling state: group queueing/fixed/urgency coefficients, CID urgency masks, quantized priority thresholds, DRAM/final arbiter weights, priority mappings, and request chain/override controls.
- Credit and reserve state: SDP command/data/misc credits, tag reserve, VCC/VCD reserve, XBR credits, XBR max-burst, and backdoor credit overrides.
- Diagnostics and performance state: GCEA latency sampling, performance counter selector/result/control fields, probe map/control fields, RMI probe control, RMI scoreboard status, and RMI subblock status registers.
- Memory access and DSM state: MAM controls, MAM control extensions, DSM controls for data/memory injection selection and delay counters, ATC L2 DSM index/control fields for multiple page sizes, and ATC/VM L2 cache configuration.
- VM/protection state: VM L2 enable/cache/cache invalidation, dummy page fault control/address, protection fault clearing/default/interrupt behavior, protection fault status/address/default address, identity aperture, physical offset, bank-select reserved CIDs, and VM L2 MM group real-time class fields.
- Error/ECC state: GCEA, ATC L2, VML2, VML2 walker, and UTCL2 CE/UE error address/status/counter fields, memory ECC index/control/status, EDC modes, error injection controls, poison/FED/FUE bits, and valid/address-valid flags.
- Power/clock state: GCEA ICG control, ATC L2 memory power light sleep, ATC/VM L2 clock-gating and busy controls, and RMI clock controls.

The repeated `RD`/`WR`, `GROUP0` through `GROUP3`, `CID0` through `CID31`, and VML2/VML2-walker/UTCL2 variants are part of the hardware ABI. They should be treated as distinct API symbols even when the numeric field layouts are parallel.

## Dependencies

This chunk depends on the rest of `gc_9_4_3_sh_mask.h` for the include guard, earlier register definitions, and later continuation of the final register group. It also depends on `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_offset.h`; masks and shifts are only useful when paired with the generated register offsets for the same ASIC generation.

Visible downstream dependencies include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_2.c`, which includes the GC 9.4.3 offset and mask headers for graphics hub setup.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_3.c`, which includes the same generated headers for GC 9.4.3 graphics block programming.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gc_9_4_3.c`, which includes the generated headers for KFD/AMDGPU GC 9.4.3 integration.
- `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_v9.c`, which includes this mask header for GFX9-era KFD queue/device programming.

Related generated headers for MMHUB/GMC contain similarly named `VM_L2_PROTECTION_FAULT_*` and `ATC_L2_*` fields, but those are separate hardware blocks or ASIC generations. Numeric values should not be inferred across those headers.

## Risks

- The chunk starts at line 7184 in the middle of `GCEA_IO_WR_PRI_AGE`; the `__SHIFT` macros and earlier masks for that register are in the previous chunk. A standalone merge that starts here would expose only a partial register definition.
- The chunk ends at line 9544 in the middle of `UTCL2_CE_ERR_STATUS_HI`; `POISON_MASK` and `RESERVED_MASK` appear after the requested range. The next chunk is required for a complete CE high-status definition and for the following VM context block.
- These constants directly control MMIO bit packing/unpacking. A wrong shift or mask can silently write the wrong hardware field and affect memory protection, fault handling, cache behavior, power gating, performance counters, or error reporting.
- Many fields are protection- or reliability-sensitive: VM L2 fault defaults/interrupts, identity aperture, dummy page fault address, ECC injection/control, EDC bypass/propagation, poison, CE/UE counters, FED/FUE bits, and address-valid flags.
- Large repeated field families create copy/paste and generation risks. Examples include CID urgency masks, VM L2 MM group real-time classes, DSM page-size variants, VML2 versus VML2 walker versus UTCL2 ECC/error families, and read/write priority pairs.
- Some fields use `RESERVED` masks and hardware-specific names. Driver code should not repurpose or rename them casually, because generated macro names may be referenced by mechanical register-field tables.
- The file is generated hardware-description material. Manual edits can desynchronize it from the offset header, register database, or firmware/hardware documentation.

## Unresolved Cross-Chunk References

- Lines before 7184 define the beginning of `GCEA_IO_WR_PRI_AGE`, including its shift constants and earlier masks.
- Lines after 9544 define the remaining `UTCL2_CE_ERR_STATUS_HI` masks and the next `xcd0_gc_utcl2_vml2vcdec` address block beginning with `VM_CONTEXT0_CNTL`.
- Earlier chunks provide the file-level include guard, license, initial address blocks, and prior GC/GCEA register families.
- Later chunks are needed for VM context control, page-table, aperture, invalidate, and additional GC register groups that follow the VML2PF block.
- Runtime meaning depends on the matching `gc_9_4_3_offset.h` offsets and AMDGPU/KFD helper code that combines offsets with these shift/mask constants.


### chunk_a6c42b0a2aa9_0005 lines 9545-11977

# Chunk Research: chunk_a6c42b0a2aa9_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`
Line range: 9545-11977

## Scope And Role

This chunk is a generated AMD GPU register bitfield header segment for GC 9.4.3. It provides C preprocessor constants only: each register field is represented by a `__SHIFT` value and a matching `__MASK` value. There are no functions, structs, storage definitions, or executable control flow in this line range.

The chunk starts with the final masks for `UTCL2_CE_ERR_STATUS_HI` from the preceding section, then defines several address blocks:

- `xcd0_gc_utcl2_vml2vcdec`: VM context control, VM invalidate engine sem/request/ack/address-range registers, and VM context page-table base/start/end address fields.
- `xcd0_gc_utcl2_vmsharedpfdec`: shared PF-side VM memory-controller aperture, DRAM, steering, HBM, XGMI, and clock-gating control fields.
- `xcd0_gc_utcl2_vmsharedvcdec`: VM framebuffer, AGP, system aperture, and L1 TLB control fields.
- `xcd0_gc_utcl2_l2tlbdec`: L2 TLB status and GPUVA/VMID translation-assist request/response fields.
- `xcd0_gc_tcdec`: texture/cache path controls and status registers, channel steering, address hashing, L1/L2 policy registers, EDC error reporting, TCI controls, and the beginning of TCC controls.

## API Surface

The API surface is macro constants consumed by AMDGPU register access code. Callers combine a field value with the `__SHIFT` macro and constrain or extract it with the `__MASK` macro, usually through existing AMD register helper macros elsewhere in the driver.

Major macro families visible here:

- `VM_CONTEXT0_CNTL` through `VM_CONTEXT15_CNTL`: repeated per-VMID context enable, page-table depth/block size, retry behavior, and fault interrupt/default handling for range, dummy page, PDE0, valid, read, write, execute, and secure protection faults.
- `VM_CONTEXTS_DISABLE`: bit-per-context disable controls for VM contexts 0-15.
- `VM_INVALIDATE_ENG0` through `VM_INVALIDATE_ENG17`: per-engine semaphore, invalidate request, invalidate acknowledgment, and low/high address-range fields. Request fields include `PER_VMID_INVALIDATE_REQ`, `FLUSH_TYPE`, invalidation selections for L2 PTEs/PDEs and L1 PTEs, protection-fault status address clearing, and request logging.
- `VM_CONTEXT0_PAGE_TABLE_*` through `VM_CONTEXT15_PAGE_TABLE_*`: low/high halves for page-directory base address and logical page start/end boundaries.
- `MC_VM_*` and `MC_SHARED_*`: memory aperture, framebuffer, AGP, top-of-DRAM, HBM, XGMI local framebuffer, host mapping, cacheable DRAM, and shared virtualization reset fields.
- `UTCL2_CGTT_CLK_CTRL`: clock-gating timing and override masks for UTCL2.
- `L2TLB_TLB0_STATUS` and `UTC_GPUVA_VMID_TRANSLATION_ASSIST_*`: L2 TLB status plus translation-assist request/response address, VMID/VFID, permission, memory-type, ACK/NACK, and metadata fields.
- `TCP_*`, `TC_CFG_*`, `TCI_*`, and `TCC_*`: texture cache invalidation/status/control, channel steering, cache address hash, L1/L2 load/store/atomic policy selection, volatile controls, uncorrectable/correctable EDC reporting, TCI clock/error-injection/status controls, and the start of TCC cache controls.

## Control Flow

There is no runtime control flow in this chunk. The apparent ordering is declarative and mirrors hardware register layout by address block and register name. The repeated register groups encode external hardware workflows that driver code can perform elsewhere:

- VM context setup: program per-context control fields, page-table base, and logical start/end ranges.
- VM invalidation: acquire/use per-engine semaphore, write request bits selecting VMIDs and cache levels to invalidate, then poll/read acknowledgment bits.
- Memory aperture setup: program framebuffer, AGP, system aperture, DRAM/HBM, and XGMI local-framebuffer bounds.
- Translation assist: write/read low/high request and response registers carrying GPU virtual address, VMID/VFID, permissions, and ACK/NACK metadata.
- Texture/cache control: invalidate TCP, observe busy bits, configure steering/hash/policy behavior, and inspect EDC status registers.

These workflows are inferred from field names and register grouping; the actual sequencing is outside this chunk.

## State And Data Model

The only state represented directly is hardware register state addressed by generated macro names. Important state categories include:

- Per-VM context state: enable/disable bits, page-table depth/block size, retry policy, and protection-fault interrupt/default behavior.
- Page-table address state: 64-bit page-directory base split into LO32/HI32 fields and 36-bit logical page start/end ranges split into LO32 plus HI4 fields.
- VM invalidation state: 18 invalidate engines, each with a 1-bit semaphore, 16-bit per-VMID request/ack bitsets, flush type, invalidate level selectors, address range registers, and log/clear controls.
- Memory-controller aperture state: MMIO base/limit, framebuffer offsets, system aperture default physical address, cacheable DRAM windows, local HBM windows, XGMI local framebuffer region/size, and host mapping mode.
- Fault/error state: EDC high/low registers for TCP and TCI include valid flags, address metadata, memory IDs, ECC/parity flags, error info, UE/CE/FED counters, and poison/reserved fields.
- Cache/TLB state: TLB busy/parity bits, TCP busy subunits, TCI busy state, cache policy tables, channel steering nibbles, address-hash selectors, FIFO credits/depths, and clock-gating/repeater control fields.

## Dependencies

This header segment depends on the broader generated AMDGPU register-header convention:

- Matching register offset definitions are expected in related `*_offset.h` or same-family headers; this file only supplies masks and shifts.
- Driver code depends on the exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming scheme for compile-time register programming.
- The `L` suffix on masks makes these C integer constants suitable for existing kernel/AMDGPU macro expressions, but call sites must still use types wide enough for full 32-bit masks such as `0xFFFFFFFFL` and `0xFF000000L`.
- Hardware meaning, legal values, reset defaults, side effects, and ordering requirements are not described here; they are defined by the ASIC register specification and by call-site logic in other chunks/files.

## Risks And Edge Cases

- The chunk is highly repetitive. Manual edits risk copy/paste errors across per-context or per-engine families; generated provenance should be preserved.
- Many registers are split into low/high pieces. Callers must combine shifts/masks with the correct register half, especially page-directory base, logical page ranges, system aperture default physical address, and translation-assist addresses.
- Invalidation registers expose bitsets for VMID selection and multiple cache levels. Incorrect composition can leave stale translations or clear/log fault state unexpectedly.
- Several fields use full-register masks (`0xFFFFFFFFL`) or high-bit masks (`0x80000000L`, `0xFF000000L`). Signedness assumptions in consumers can cause bugs if values are stored in signed or too-small types.
- Reserved fields are exposed in EDC registers. Consumers should avoid writing reserved bits unless the surrounding driver code explicitly preserves or masks them.
- This chunk does not define register offsets or access permissions; using these masks with the wrong address-block offset would compile but program unrelated hardware state.

## Unresolved Cross-Chunk References

- Lines 9545-9546 contain only trailing `UTCL2_CE_ERR_STATUS_HI` masks. The corresponding register comment and earlier fields are in the previous chunk.
- The `xcd0_gc_utcl2_vml2vcdec` block likely began before this chunk with additional UTCL2 or VM registers; only the portion from `VM_CONTEXT0_CNTL` onward is visible here.
- The actual register offsets for all names in this chunk are outside this slice, likely in a companion offset header or earlier/later generated sections.
- The chunk ends at `TCC_CTRL2__TCC_EA0_WRREQ_FGCG_DISABLE_MASK`; remaining `TCC_CTRL2` fields and subsequent TCC register definitions continue in the next chunk.
- Runtime users of these macros are not visible here, so write ordering, polling loops, reset behavior, and legal enumerated field values remain unresolved.


### chunk_3d5e606052d8_0006 lines 11978-14509

# Chunk Research: chunk_3d5e606052d8_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`
Line range: 11978-14509

## Scope

This chunk is a generated AMD GC 9.4.3 register shift/mask header slice. It contains preprocessor constants only; there are no C functions, structs, variables, inline helpers, or executable statements. The API surface is the macro namespace used by AMDGPU register programming code to pack and unpack MMIO register fields.

The range starts in the tail of `TCC_CTRL2`, containing only the last five mask macros for fields whose shifts are above this chunk. It then covers TCC/TCA/TCX cache, DSM, clock-gating, soft-reset, and ECC status fields; transitions into `addressBlock: xcd0_gc_shdec` for graphics shader and compute dispatch registers; then transitions into `addressBlock: xcd0_gc_cppdec` for command processor, ring buffer, interrupt, UTCL1, ECC, power, debug, and queue polling registers. It ends inside `CP_ME1_PIPE1_INT_CNTL`, after the first three mask definitions, with the remaining masks in the following chunk.

## APIs And Data Defined

- Defines 2,138 `#define` macros in this line range: 1,069 `__SHIFT` macros and 1,069 `_MASK` macros across 389 visible register groups. The even count is a range artifact; the leading `TCC_CTRL2` and trailing `CP_ME1_PIPE1_INT_CNTL` register sections are incomplete.
- Continues `TCC_CTRL2` masks for TCC/EA repeater fine-grain clock-gating disable fields, early write return on writeback, and 64K/2M/1G/1T hash enable.
- Defines TCC DSM/error-injection controls: `TCC_DSM_CNTL`, `TCC_DSM_CNTLA`, `TCC_DSM_CNTL2`, `TCC_DSM_CNTL2A`, `TCC_DSM_CNTL2B`, and `TCC_DSM_CNTL3` fields for cache data, dirty banks, tag arrays, in-use tracking, source/atomic/write/return/latency FIFOs, error injection, inject delay, irritator data selection, single-write behavior, early write return, and return-buffer bubble thresholds.
- Defines TCC maintenance controls `TCC_WBINVL2` and `TCC_SOFT_RESET`.
- Defines TCA and TCX control/DSM fields: `TCA_CTRL`, `TCA_BURST_MASK`, `TCA_BURST_CTRL`, `TCA_DSM_CNTL`, `TCA_DSM_CNTL2`, `TCX_CTRL`, `TCX_DSM_CNTL`, and `TCX_DSM_CNTL2`, covering queue thresholds, credit controls, clock-gating disables, burst client enables/disables, SED irritator selection, and SED error injection.
- Defines TCA/TCX/TCC correctable and uncorrectable error status low/high registers. These expose valid flags, address fields, memory IDs, ECC/parity indicators, error-info payloads, UE/CE/FED counters, and poison indicators.
- In `xcd0_gc_shdec`, defines shader program and user-data register fields for PS, VS, GS/ES, HS/LS, and common shader stages. These include program base low/high words, `PGM_RSRC1/2/3/4` resource fields, late allocation, user-data address registers, and 32 user-data payload registers for PS, VS, ES, LS, and common namespaces.
- Defines compute dispatch state: dispatch initiator flags, dimensions, starts, full/partial thread counts, pipeline/perfcount enables, program base, dispatch packet address, scratch base, `COMPUTE_PGM_RSRC1/2/3`, VMID, resource limits, static thread management per SE, temporary ring size, restart coordinates, thread trace enable, dispatch/threadgroup IDs, relaunch payload/state bits, wave restore address, TG chunk size, shader checksum, 16 compute user-data registers, dispatch end, and nowhere sink register.
- In `xcd0_gc_cppdec`, defines CP DFY test/control/status/address/data/cmd fields, EOP queue wait timing, CPC MGCG sync timing, CPC interrupt info/address/PASID, virtual status, and broad `CP_GFX_ERROR` bitfields for EDC, SUA, UTCL1, TC, DMA, fetcher, and CE init errors.
- Defines command processor UTCL1 controls and errors for CPG, CPC, and CPF, including XNACK retry timers, VMID reset/drop/invalidate/fragment limit controls, snoop/permission/MTYPE/no-execute controls, and halt-on-error status.
- Defines CP ring-buffer programming fields for RB0/RB/RB1/RB2 base, control, read-pointer write and address, buffer-size masks, write-pointer polling address, write pointers, active status, VMID assignment, priority counters, per-ring priority, and CP/MEC doorbell ranges/control.
- Defines CP interrupt control and status fields globally and for rings 0-2, plus `CP_ME1_PIPE0_INT_CNTL` and the beginning of `CP_ME1_PIPE1_INT_CNTL`. These cover VM doorbell writes, ECC, GPF, WRM timeout, busy/empty/idle, privileged instruction/register, opcode, timestamp, reserved-bit, generic, query status, dequeue request, and SUA violation interrupt enables/status bits.
- Defines F32 interrupt fields for ME, PFP, CE, MEC1, and MEC2; CP fatal error bits; power and memory sleep controls; ECC first-occurrence fields; GB EDC mode fields; CP/CPF/CPC debug fields; CPC debug queue-switch counters; and PQ write-pointer polling control.

## Control Flow

There is no direct control flow in this chunk. All behavior is implicit through macro expansion in code that includes this header.

At runtime, AMDGPU code combines these shift/mask constants with companion register address definitions and register access helpers. Writers pack field values into MMIO register words, and readers extract status fields from MMIO readbacks. Shader setup paths use the `SPI_SHADER_*` and `COMPUTE_*` constants to program stage resources, user SGPR mappings, program addresses, wave/CU limits, scratch/LDS use, and dispatch dimensions. Command processor paths use the `CP_*` constants to initialize rings, doorbells, interrupts, VMIDs, UTCL1 behavior, error handling, debug controls, and power-management settings. Cache and ECC paths use `TCC_*`, `TCA_*`, and `TCX_*` constants for DSM/error-injection setup, status decode, and cache-control operations.

## State And Data Effects

- The chunk declares no memory and mutates no C state by itself.
- These constants indirectly affect GPU hardware state whenever consumed by register accessor macros. A wrong shift or mask can silently program the wrong register bits while still compiling cleanly.
- Several registers represent stateful control points: soft reset, writeback invalidation, clock-gating disables, burst masks, SED/ECC injection enables, UTCL1 invalidate/drop/reset controls, ring-buffer enable/read-pointer behavior, doorbell enable/hit/drop controls, interrupt enables, fatal-error controls, debug overrides, and memory sleep/power controls.
- Several registers represent hardware status or diagnostics: UE/CE error status, CP graphics errors, UTCL1 error halt status, CP interrupt status, ring active status, DFY status, ECC first occurrence, F32 interrupts, debug counters, and PQ polling active state.
- Address-bearing fields are split across low/high registers or masked/aligned fields. Examples include shader program bases, dispatch packet addresses, scratch bases, wave restore addresses, CP DFY addresses, CPC interrupt addresses, ring-buffer bases, read-pointer addresses, write-pointer poll addresses, and doorbell ranges.
- Repeated register families are semantically distinct despite similar layouts. Examples include PS/VS/GS/ES/HS/LS shader user-data blocks, SE0-SE3 static thread management, ring 0-2 interrupt controls/status, RB/RB0/RB1/RB2 ring-buffer registers, CPG/CPC/CPF UTCL1 controls, and ME/PFP/CE/MEC F32 interrupt registers.

## Dependencies

- Depends on companion GC 9.4.3 register offset headers for the actual MMIO addresses corresponding to these register names.
- Depends on AMDGPU register helper macros and generated register tables that expect the `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` naming convention.
- Depends on higher-level AMDGPU graphics, compute, command processor, VM, interrupt, power, and error-handling code for legal field values and sequencing.
- Depends on the hardware register database that generated this file. This header does not encode reset values, access permissions, write-one-clear semantics, legal enum names, side effects, or required ordering.
- Shader and compute fields depend on compiler/runtime metadata for SGPR/VGPR counts, user SGPR layout, scratch/LDS sizes, trap/exception configuration, CU masks, dispatch dimensions, and program addresses.
- Ring and doorbell fields depend on kernel queue/ring allocation code, VMID assignment, PASID handling, write-pointer polling memory, and interrupt routing outside this chunk.

## Risks And Invariants

- This is hardware ABI data. Manual edits are high risk because malformed constants can cause shader launch failures, hangs, bad memory accesses, missed interrupts, broken ring submission, invalid VM behavior, incorrect ECC reporting, or power/debug side effects.
- Complete register sections should preserve one shift and one mask per field. This chunk itself begins and ends inside logical sections, so local completeness checks must account for boundary artifacts.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` require unsigned-width-safe packing and comparisons in consumers.
- Fields named `ENABLE`, `DISABLE`, `RESET`, `INVALIDATE`, `DROP`, `HALT`, `INT_ENABLE`, `INT_STAT`, `ERROR`, `FATAL`, `POISON`, `BYPASS`, `FORCE`, `ACK`, `ACTIVE`, and `HIT` are behaviorally sensitive and may trigger side effects or alter error/interrupt handling.
- Low/high address pairs and aligned address masks must be matched correctly. Mixing shader stage program bases, dispatch packet/scratch addresses, ring-buffer bases, read-pointer addresses, and doorbell ranges can redirect hardware to the wrong memory.
- Repeated shader-stage fields are similar but not identical. For example, PS/VS/GS/HS `PGM_RSRC*` fields have stage-specific CU, VGPR component, LDS, exception, and stream-out controls; consumers must not assume all stages share one packed layout.
- Repeated CP interrupt status/control families are similar but not identical; global CP status uses `CNTX_BUSY`, while ring status uses `GCNTX_BUSY` in the visible ring-specific status sections.

## Unresolved Cross-Chunk References

- Lines before 11978 contain the start of `TCC_CTRL2`, including the shift definitions and earlier masks for the register whose final masks appear at this chunk start.
- Lines after 14509 contain the rest of `CP_ME1_PIPE1_INT_CNTL` masks and likely subsequent ME1 pipe interrupt-control sections.
- Companion register address definitions are outside this chunk and must be resolved from the matching GC 9.4.3 offset headers.
- Driver call sites that consume these constants are outside this chunk, so exact programming sequences for cache DSM/error injection, ECC handling, shader stage setup, compute dispatch, ring initialization, doorbell setup, interrupt enable/status handling, UTCL1 setup, and CP debug/power controls remain cross-file dependencies.
- Legal enum values, reset defaults, write-clear behavior, and hardware sequencing constraints are not visible here and must be obtained from AMDGPU code, generated metadata, or hardware documentation.


### chunk_7b4728f0fdc5_0007 lines 14510-16935

# Chunk Research: chunk_7b4728f0fdc5_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`  
Line range: 14510-16935

## Scope

This chunk is a middle slice of a generated AMD GPU GC 9.4.3 shift/mask header. It contains C preprocessor constants only: register-field `__SHIFT` values and matching `_MASK` values. There are no functions, structs, enums, inline helpers, executable statements, or local storage in this range.

Within the requested range there are 2,171 visible `#define` directives: 1,084 `__SHIFT` macros and 1,087 `_MASK` macros. The range starts inside the `CP_ME1_PIPE1_INT_CNTL` register block, so that block's comment and first field shifts are outside the chunk. The range ends inside `TCP_UTCL1_CNTL2`, with the last visible line defining `FORCE_FRAG_2M_TO_64K_MASK`; later masks for the same register are outside the chunk.

The visible content covers the tail of CP/MEC interrupt-control definitions, CP context and queue status fields, CP error/status and doorbell blocks, SPI arbitration/debug/resource-reservation fields, HQD/MQD queue descriptor fields, and the start of TCP/UTCL1 cache/watchpoint control fields.

## APIs And Data Defined

The exported API surface is the generated macro namespace:

- `REGISTER__FIELD__SHIFT` gives the bit position for a field.
- `REGISTER__FIELD_MASK` gives the already shifted bit mask for the same field.

Consumers include this header with the matching GC 9.4.3 register offset header and use these constants in MMIO read/modify/write helpers, field extraction helpers, polling loops, interrupt handling, queue setup, debug paths, or error-reporting code. The chunk itself provides no type checking, field-width validation, reset values, access permissions, or side-effect documentation.

Major visible register groups:

- CP ME/MEC interrupt surfaces: `CP_ME1_PIPE{1..3}_INT_CNTL`, `CP_ME2_PIPE{0..3}_INT_CNTL`, `CP_ME{1,2}_PIPE{0..3}_INT_STATUS`, `CP_ME{1,2}_INT_STAT_DEBUG`, `CPC_INT_CNTL`, and `CPC_INT_STATUS`. These expose enable/status/asserted bits for query completion, dequeue request, CP ECC, SUA violation, GPF, WRM timeout, privileged register access, opcode error, timestamp, reserved-bit error, and generic interrupt sources.
- CP scheduling and execution setup: pipe priority counters, per-pipe priority, program-counter and interrupt-routine start fields for CE/PFP/ME/MEC, context limits, instruction-queue wait timers, ring-base high fields, VMID reset/preempt/status, PQ doorbell status, CPC instruction-cache base/control/operation fields, and MEC F32 interrupt-disable masks.
- CP reliability/error state: `CPC`, `CPF`, and `CPG` correctable/uncorrectable error status low/high registers with valid flags, address fragments, memory IDs, ECC/parity/other indicators, error info, counters, poison/FED counters, and reserved fields.
- `xcd0_gc_cppdec2` block: scheduler doorbell controls `CP_RB_DOORBELL_CONTROL_SCH_0` through `_7`, doorbell clear, CP CPF/CPG/CPC DSM error-injection controls, EDC FUE controls, GFX MQD control/base registers, RB status, CPF/CPG/CPC UTCL1 status, CP SD control, soft reset controls, and CPC graphics controls.
- `xcd0_gc_spipdec` block: SPI arbiter priority/cycle controls, shader-stage debug enables, compute pipe debug masks, workload pipe percentage registers, global debug wave/trap/per-VMID controls, scratch address status, reset/debug and compute queue reset fields, CU resource reservation and reservation-enable registers for CU 0 through CU 15, compute wavefront context-save controls, and export arbiter weights.
- `xcd0_gc_cpphqddec` block: HQD/HPD/MQD queue descriptor control and status fields, including GFX messages, ROQ offsets, HPD status, UTCL1 error reporting, MQD/HQD base addresses, active/VMID/persistent state, priorities, quantum, PQ base/rptr/wptr/doorbell/control, IB base/control/rptr, IQ timer/rptr, dequeue/offload/semaphore/message controls, HQ scheduler/status/control words, EOP ring controls and pointers, context-save addresses/sizes, GDS resource state, HQD error flags, AQL controls, and AQL dispatch ID fields.
- `xcd0_gc_tcpdec` block start: TCP watchpoint address/control registers for watchpoints 0 through 3, GATCL1 cache control, ATC EDC count, TCP DSM irritator controls, clock-gating controls, `TCP_UTCL1_CNTL1`, and the first part of `TCP_UTCL1_CNTL2`.

## Control Flow

There is no runtime control flow in this chunk. The only flow is compile-time macro substitution:

1. A driver source includes this generated header and the companion register-address header.
2. Register access code combines an address macro with a field `SHIFT`/`MASK` pair from this file.
3. The resulting value is written to, read from, or polled against hardware registers.

Hardware-level flows are implied by field names. Interrupt enable/status/debug masks gate or observe CP interrupt delivery. Doorbell and queue pointer fields participate in queue scheduling. Cache invalidate, prime, force-miss, clock-gating, and UTCL1 fields affect memory/cache behavior. Queue descriptor fields drive HQD/MQD activation, dequeue, offload, EOP, IB/IQ/PQ, AQL, and context-save behavior. DSM and EDC fields support diagnostic/error-injection and reliability flows.

## State And Data Effects

This header stores no software state and performs no reads or writes. It describes hardware state surfaces that are mutable elsewhere:

- Interrupt state for ME1/ME2 pipes and CPC, including enable, status, and debug/asserted views.
- Queue and scheduling state: pipe priority, context counts, IQ wait times, VMID reset/preempt/status, doorbell update/hit/enable state, HQD active state, queue priority, quantum, PQ/IB/IQ/EOP read/write pointers, queue sizes, and dequeue/offload controls.
- Address and memory state: ring bases, CPC instruction-cache base and VMID/cache-policy fields, MQD and HQD base addresses, EOP and context-save addresses, UTCL1 error address fragments, TCP watchpoint addresses, and TCP/UTCL1 cache invalidation controls.
- Reliability and diagnostics: EDC enable/disable and FUE controls, correctable/uncorrectable error status registers for CPC/CPF/CPG, DSM irritator/error-injection controls for CPF/CPG/CPC/TCP, scratch address overflow/status, reset-debug state, and HQD/TCP UTCL1 error flags.
- Shader/debug/resource state: SPI stage enables, compute pipe masks, wave/trap/per-VMID debug controls, workload pipe percentages, CU resource reservations, and compute wavefront context-save busy/interrupt controls.
- Cache/translation control state: CPC instruction-cache operations, TCP GATCL1 and UTCL1 invalidation/force-miss/fifo/cache-size controls, TCP clock-gating disables, and TCP watchpoint VMID/ATC/mode/valid fields.

## Dependencies

- The normal C preprocessor and the include guard established earlier in the file.
- The generated GC 9.4.3 register offset/address header, which maps the register names represented here to MMIO addresses.
- AMDGPU/DRM register access helpers and token-pasting field macros elsewhere in the driver tree. This chunk only supplies constants; it does not define the helper APIs that consume them.
- Hardware register metadata or programming guides for legal field values, reset values, access type, clear semantics, sticky status behavior, and side effects.
- Adjacent chunks of this same generated header for complete register families at the range boundaries and for related CP/SPI/HQD/TCP definitions that are not visible here.

## Risks And Invariants

- Numeric fidelity is the core invariant. Any incorrect shift or mask can silently program the wrong hardware bit, read the wrong status, or clear/enable the wrong interrupt.
- Shift/mask pairs must stay aligned. This chunk is generated in the common pattern of listing shifts first and masks second, but the requested line boundaries split complete register blocks at both ends.
- Many registers have similar names but different semantics: `*_INT_CNTL`, `*_INT_STATUS`, and `*_INT_STAT_DEBUG` compile interchangeably as constants but represent enable, latched status, or debug/asserted views.
- Queue descriptor fields control active scheduling state. Misprogramming HQD/MQD/PQ/IB/IQ/EOP/AQL fields can hang queues, drop doorbells, misreport read/write pointers, or break preemption/context-save flows.
- Error and diagnostic fields may be sticky, write-one-to-clear, hardware-owned, or error-injection controls. The header does not encode those access rules.
- Repeated indexed blocks invite wrong-instance mistakes: ME pipes 0-3, scheduler doorbells 0-7, CU resource reservations 0-15, TCP watchpoints 0-3, and CP CPF/CPG/CPC variants have nearly identical field shapes.
- Reserved fields such as `RSV_*`, `RSVR_*`, `SPARE`, and `RESERVED` are exposed as macros because the generator emits them, but they should not be treated as usable software controls without hardware documentation.
- Some masks use full-width `0xFFFFFFFFL` values and others are narrower 16-bit-looking masks. Callers must not infer register width or signedness from the `L` suffix alone.

## Unresolved Cross-Chunk References

- Earlier lines contain the `CP_ME1_PIPE1_INT_CNTL` comment and its first shifts: `CMP_QUERY_STATUS_INT_ENABLE`, `DEQUEUE_REQUEST_INT_ENABLE`, `CP_ECC_ERROR_INT_ENABLE`, `SUA_VIOLATION_INT_ENABLE`, and `GPF_INT_ENABLE`. This chunk starts at `WRM_POLL_TIMEOUT_INT_ENABLE__SHIFT`.
- Earlier chunks also contain `CP_ME1_PIPE0_INT_CNTL` and likely the preceding CP queue/write-pointer polling definitions that lead into this repeated interrupt-control family.
- Later lines complete `TCP_UTCL1_CNTL2` with masks for `THRASHING_TIMEOUT_PROTECT_ENABLE` and `THRASHING_ENABLE`, then continue into TCP status, DSM2, performance-counter, and later TCP/TCA-related definitions.
- The matching offset/default headers are outside this chunk, so absolute addresses, reset values, and register access classes cannot be verified here.
- Actual driver call sites are outside this generated header; this chunk cannot determine which fields are actively used, which are diagnostic-only, or which are generated but unused for GC 9.4.3 hardware.


### chunk_b912ff47b97f_0008 lines 16936-19513

# Chunk Research: chunk_b912ff47b97f_0008

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`
Line range: 16936-19513

## Scope

This chunk is a generated AMD GC 9.4.3 register bitfield header fragment. It contains preprocessor macros only: `#define` constants for register field shifts and masks, plus comment markers naming registers and address blocks. There are no C functions, data structures, runtime branches, or executable control flow in this range.

The range includes 2141 `#define` lines and 428 register comment markers. It covers the tail of the preceding TCP register area, all visible `xcd0_gc_gdspdec` and `xcd0_gc_rasdec` definitions in this slice, and the beginning/middle of `xcd0_gc_gfxdec0` graphics/depth/raster state definitions through `SPI_PS_INPUT_CNTL_19`.

## APIs And Provided Macros

The public surface of this chunk is the set of C preprocessor symbols named in the generated register format:

- `<REGISTER>__<FIELD>__SHIFT`: bit position for a field within a 32-bit register value.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the same field.

Consumers are expected to combine these with register offsets from sibling generated headers, especially `gc_9_4_3_offset.h`, and with AMDGPU register access helpers elsewhere in the driver. This file itself provides field encodings only; it does not define register addresses or access functions.

Major register groups in this chunk:

- TCP/UTCL1 and TCP diagnostics: `TCP_UTCL1_STATUS`, `TCP_DSM_CNTL2`, `TCP_PERFCOUNTER_FILTER`, and `TCP_PERFCOUNTER_FILTER_EN`.
- GDS per-VMID resources under `addressBlock: xcd0_gc_gdspdec`: `GDS_VMID{0..15}_BASE`, `GDS_VMID{0..15}_SIZE`, `GDS_GWS_VMID{0..15}`, `GDS_OA_VMID{0..15}`, reset masks, context-switch status/counters, and GDS enhancement/restore controls.
- RAS signature registers under `addressBlock: xcd0_gc_rasdec`: `RAS_SIGNATURE_CONTROL`, `RAS_SIGNATURE_MASK`, and block-specific signature registers for SX, DB, PA, VGT, SQ, SC, IA, SPI, TA, TD, CB, and BCI.
- Graphics/depth/raster registers under `addressBlock: xcd0_gc_gfxdec0`: DB render/depth/stencil state, HTILE and Z/stencil base high/low pieces, scissor/window/clip rectangles, color buffer target and shader masks, raster configuration, CP context IDs, viewport/scissor/Z ranges, clip viewport scale/offset registers, user clip planes, and pixel shader input controls.

## Control Flow

There is no runtime control flow. The only ordering is textual declaration order, which mirrors hardware register group ordering from the generated source. C compilation sees these as constants after preprocessing.

The repeated register families imply external iteration patterns but do not implement them here. Examples include VMID-indexed GDS resources, viewport-indexed `PA_SC_VPORT_*` and `PA_CL_VPORT_*` registers, and attribute-indexed `SPI_PS_INPUT_CNTL_*` registers.

## State Model

The chunk models hardware register state as bit positions and masks. The important state categories visible here are:

- Fault and diagnostic state: `TCP_UTCL1_STATUS` exposes fault, retry, PRT, and timeout detection bits; `TCP_DSM_CNTL2` exposes RAM/FIFO error-injection controls and inject delay.
- Performance counter filtering state: `TCP_PERFCOUNTER_FILTER` encodes buffer/flat/dimension/data-format/numeric-format/sample/opcode/cache/compression/address filters, while `TCP_PERFCOUNTER_FILTER_EN` independently enables those filter dimensions.
- GDS allocation and reset state: VMID base/size windows, GWS base/size allocations, ordered-append masks, GWS resource reset bits, OA reset masks, and GDS context-switch counters/status.
- RAS signature state: signature control/mask and per-block signature fields used for hardware error detection or validation.
- DB and raster state: depth/stencil render control, overrides, depth bounds, clear values, Z/stencil buffer base addresses, compression/HTILE metadata, DFSM control, and coherent destination bases.
- Screen and viewport state: screen/window/generic/viewport scissors, clip rectangles, edge rules, raster config, tile steering, grid registers, viewport scale/offset/Z range, and user clip plane coefficients.
- Pixel shader input state: `SPI_PS_INPUT_CNTL_0` through `_19` encode interpolation/source offset controls such as default values, flat shade, cylindrical wrap, point-sprite texture, duplicate, FP16 interpolation mode, second-attribute defaults, and attribute-valid bits.

## Dependencies

This header fragment depends on standard C preprocessing only. It is normally included by AMDGPU driver code that also has access to:

- Register offset/address definitions from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_offset.h`.
- Generic AMDGPU register read/write and field packing helpers in the wider driver tree.
- Hardware documentation or generated register databases that define the semantic meaning and legal values for each field.

No local include directives, typedefs, enums, function declarations, or external symbols are introduced inside this line range.

## Risks

- The chunk begins in the middle of `TCP_UTCL1_CNTL2`; only the final mask definitions for that register are visible in this range. Any full-register analysis must include the previous chunk for its comment marker and shift definitions.
- The chunk ends after `SPI_PS_INPUT_CNTL_19__ATTR1_VALID_MASK`; `SPI_PS_INPUT_CNTL_20` starts immediately after the requested range and is not part of this report.
- Because these are generated constants, manual edits are high risk. A one-bit mismatch between a `__SHIFT` and its corresponding `_MASK` can silently corrupt hardware programming.
- Many repeated register families rely on consistent numeric suffixes. Copy/paste or generator defects in one suffix would be difficult to detect by type checking because all macros are untyped integer constants.
- The `L` suffix makes masks `long` constants. On supported kernel builds this is conventional, but external tooling that assumes fixed-width unsigned values should normalize them explicitly.
- Reserved or `UNUSED` fields appear in several places. Consumers should avoid writing nonzero values to reserved fields unless hardware documentation explicitly requires it.

## Unresolved Cross-Chunk References

- `TCP_UTCL1_CNTL2` is split across the previous line range. The visible lines 16936-16937 contain only `THRASHING_TIMEOUT_PROTECT_ENABLE_MASK` and `THRASHING_ENABLE_MASK`, while the preceding shift definitions and earlier masks are outside this chunk.
- Later `SPI_PS_INPUT_CNTL_*` registers, starting with `SPI_PS_INPUT_CNTL_20`, are outside this chunk. Any complete summary of the SPI pixel shader input-control family must merge with the next chunk.
- Address offsets for every register named here live outside this file in the companion offset header. This chunk alone cannot identify MMIO addresses.
- Driver call sites that consume these macros are outside the requested range, so write ordering, synchronization, locking, and validation behavior must be researched in consumer code or merged per-file analysis.


### chunk_6c4883bea9c0_0009 lines 19514-21923

# Chunk Research: chunk_6c4883bea9c0_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`
Line range: 19514-21923

## Scope

This chunk is a generated-style section of the AMD GC 9.4.3 shader/register mask header. It contains C preprocessor constants only: no functions, structs, enums, executable statements, include directives, or include-guard boundaries are visible in this range.

The range defines 2,172 `#define` macros under 238 visible register comment blocks. The macro API follows the standard AMD register-header convention: `REGISTER__FIELD__SHIFT` gives a field's low bit position, and `REGISTER__FIELD_MASK` gives the packed mask. Consumers normally combine these with matching `mm...` register address macros from `gc_9_4_3_offset.h` and common AMDGPU register field helpers.

## APIs And Data Defined

The chunk exports bitfield metadata for graphics pipeline state across SPI, CB, DB, PA, SC, SU, CL, and VGT blocks:

- Shader input/interpolation and export format fields: the slice starts with the final mask for `SPI_PS_INPUT_CNTL_19`, then defines complete repeated blocks for `SPI_PS_INPUT_CNTL_20` through `SPI_PS_INPUT_CNTL_31`, plus `SPI_VS_OUT_CONFIG`, `SPI_PS_INPUT_ENA`, `SPI_PS_INPUT_ADDR`, `SPI_INTERP_CONTROL_0`, `SPI_PS_IN_CONTROL`, `SPI_BARYC_CNTL`, `SPI_TMPRING_SIZE`, `SPI_SHADER_POS_FORMAT`, `SPI_SHADER_Z_FORMAT`, and `SPI_SHADER_COL_FORMAT`.
- Color blend and render target state: `CB_BLEND0_CONTROL` through `CB_BLEND7_CONTROL`, `CB_MRT0_EPITCH` through `CB_MRT7_EPITCH`, `CB_COLOR_CONTROL`, and the beginning of color target descriptors `CB_COLOR0_*` through `CB_COLOR3_DCC_CONTROL`. The color target blocks cover base addresses, high address extensions, dimensions, view slice/mip fields, format/type/swap/compression flags, color/FMASK swizzle modes, DCC control, CMASK/FMASK/DCC bases, and clear words.
- Depth, stencil, alpha, and HTILE state: `DB_DEPTH_CONTROL`, `DB_EQAA`, `DB_SHADER_CONTROL`, `DB_HTILE_SURFACE`, `DB_SRESULTS_COMPARE_STATE0`, `DB_SRESULTS_COMPARE_STATE1`, `DB_PRELOAD_CONTROL`, and `DB_ALPHA_TO_MASK`.
- Clip, transform, rasterization, and sample state: `PA_CL_CLIP_CNTL`, `PA_CL_VTE_CNTL`, `PA_CL_VS_OUT_CNTL`, `PA_CL_NANINF_CNTL`, `PA_STEREO_CNTL`, `PA_SU_POINT_SIZE`, `PA_SU_POINT_MINMAX`, `PA_SU_LINE_CNTL`, `PA_SC_LINE_STIPPLE`, `PA_SC_LINE_CNTL`, `PA_SC_AA_CONFIG`, `PA_SU_VTX_CNTL`, `PA_CL_GB_*_ADJ`, centroid priority registers, 16 `PA_SC_AA_SAMPLE_LOCS_PIXEL_*` blocks, AA mask registers, `PA_SC_SHADER_CONTROL`, binning controls, conservative rasterization control, `PA_SC_NGG_MODE_CNTL`, and over-rasterization-related setup.
- Primitive assembly, geometry, tessellation, streamout, and draw control: `CS_COPY_STATE`, `GFX_COPY_STATE`, point parameter registers, `VGT_DMA_BASE*`, `VGT_DRAW_INITIATOR`, `VGT_IMMED_DATA`, event initiators/address registers, output path and tessellation controls, group primitive/vector controls, GS mode/on-chip sizing, DMA size/index/instance controls, primitive ID controls, draw payload control, ESGS/GSVS ring item sizes and offsets, streamout buffer size/stride/offset registers 0-3, opaque streamout draw registers, shader stage enables, LS/HS config, GS vertex item sizes, tessellation factor parameters, GS instance count, vertex reuse/deallocation controls, and related enhance/reuse flags.

Several families are repeated by instance number. Important repeated layouts in this chunk include 12 pixel shader input controls, 8 blend controls, 8 MRT epitch registers, 4 streamout buffer groups, 16 AA sample-location registers, and color target descriptors for render targets 0-3. These suffixes are part of the exported macro API.

## Control Flow

There is no runtime control flow in this chunk. The file contributes compile-time constants that affect control flow indirectly when driver code constructs register packets or branches on decoded register fields.

Typical consuming flow:

1. A GC 9.4.3 implementation includes `gc_9_4_3_offset.h` for register addresses and `gc_9_4_3_sh_mask.h` for masks and shifts.
2. Code uses helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, or equivalent mask/shift expressions to pack values into a 32-bit register payload.
3. The packed payload is written through MMIO, command streams, or kernel/device queue manager programming paths.

The visible constants describe graphics state programming rather than algorithmic logic: shader input routing, interpolation, blend/depth/stencil behavior, primitive and tessellation setup, streamout sizing, sample positions, binning, conservative rasterization, and color target surface layout/compression.

## State And Data Effects

The chunk itself has no mutable state, performs no reads or writes, and allocates no storage. Its constants describe mutable hardware state in the GPU:

- SPI fields control pixel shader input selection, barycentric/interpolation behavior, shader export formats, and temporary ring sizing.
- CB fields control blend equations, render target formats, color target memory bases, CMASK/FMASK/DCC metadata bases, compression flags, clear words, and DCC encoding behavior.
- DB fields control depth/stencil tests, EQAA/sample behavior, HTILE preload/alignment, shader depth/export interaction, and alpha-to-mask state.
- PA/SC/SU/CL fields control clipping, viewport transform behavior, primitive filtering, line/point rasterization, sample positions, centroid priorities, binning, conservative rasterization, and NaN/Inf handling.
- VGT fields control draw initiation, DMA/index parameters, tessellation, geometry shader rings and on-chip grouping, streamout, shader stage enables, primitive IDs, vertex reuse, and deallocation distance.

Any incorrect constant here would not corrupt local memory in this header, but it could cause consumers to program the wrong hardware bits, preserve stale fields, or clear unrelated fields.

## Dependencies

- Direct GC 9.4.3 consumers visible in this tree include `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_v9.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_2.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gc_9_4_3.c`, and `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_3.c`.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_offset.h` supplies the matching register address macros. This chunk supplies only field positions and masks.
- Common AMDGPU register helpers and token-pasting macros depend on exact spelling of the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` forms.
- The values are ASIC-specific generated contract data. Similar register families exist in other GC generation headers, but GC 9.4.3 consumers must use this version's masks and shifts.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A one-bit error in a mask or shift can silently program an unrelated hardware field.
- Macro names are part of the API. Renaming a register or field macro can break token-pasting users even if the numeric value is unchanged.
- Repeated instance blocks must remain layout-consistent. For example, `SPI_PS_INPUT_CNTL_20` through `31`, `CB_BLEND0_CONTROL` through `7`, streamout buffers 0-3, AA sample location quadrants, and `CB_COLOR0_*` through `CB_COLOR3_*` need matching suffixes and field layouts.
- Some fields intentionally consume all 32 bits, including many base, size, clear-word, data-register, and floating/scalar payload fields. Consumers must not assume every field is narrow.
- Reserved fields are visible in some registers such as `VGT_GS_MODE`; consumers should preserve or program them only according to the hardware contract.
- The chunk starts and ends inside register blocks, so local completeness checks must account for adjacent chunks.
- Manual edits to this generated-style header risk divergence from the authoritative hardware register database and from the matching offset header.

## Unresolved Cross-Chunk References

- Line 19514 is only `SPI_PS_INPUT_CNTL_19__ATTR1_VALID_MASK`; the rest of `SPI_PS_INPUT_CNTL_19` is in the previous chunk.
- The full header prologue, include guard, earlier register groups, and any generation metadata are outside this range.
- The chunk ends at line 21923 inside `CB_COLOR3_DCC_CONTROL`; later masks for that register and subsequent `CB_COLOR3_*` color target metadata are in the next chunk.
- Absolute MMIO addresses and register index/base metadata are not present here; they must be resolved through `gc_9_4_3_offset.h` or other generated register address headers.
- Actual programming paths for shader inputs, render target descriptors, depth/stencil, tessellation, streamout, sample locations, and binning are outside this chunk. The visible direct include sites show likely consumers, but this chunk alone does not identify every runtime path that references each macro.


### chunk_82e9100bc62b_0010 lines 21924-24645

# Chunk Research: chunk_82e9100bc62b_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`
Line range: 21924-24645

## Scope

This chunk is a generated-style AMD GC 9.4.3 shift/mask register header slice. It contains C preprocessor `#define` constants only: no functions, structs, enums, inline helpers, or executable statements.

The range starts in the middle of `CB_COLOR3_DCC_CONTROL` mask definitions, continues through complete color-buffer target groups for `CB_COLOR4` through `CB_COLOR7`, enters several address blocks (`xcd0_gc_gfxudec`, `xcd0_gc_gccanedec`, `xcd0_gc_perfddec`, `xcd0_gc_utcl2_*`, and `xcd0_gc_perfsdec`), and ends inside the `GRBM_PERFCOUNTER0_SELECT` block. The first and last register groups are therefore partial and require neighboring chunks for full local completeness.

The visible macro API has 2,103 `#define` lines: 1,054 `__SHIFT` constants and 1,049 `_MASK` constants. The five-count difference comes from the chunk starting with trailing masks from a prior register group and ending after shifts plus only part of the masks for `GRBM_PERFCOUNTER0_SELECT`.

## APIs And Data Defined

- The public API surface is macro names shaped as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` macros encode bit positions, for example `CP_DMA_ME_COMMAND__BYTE_COUNT__SHIFT`, `SQ_THREAD_TRACE_MODE__CAPTURE_MODE__SHIFT`, and `CP_PERFMON_CNTL__PERFMON_STATE__SHIFT`.
- `_MASK` macros encode the corresponding bit masks, usually as 32-bit `L` suffixed hexadecimal constants such as `0xFFFFFFFFL`, `0x0000FFFFL`, or narrow field masks.
- Simple full-register fields use a single shift/mask pair, often at shift `0x0` with mask `0xFFFFFFFFL`. Examples include many counter low/high registers, scratch registers, base registers, and data payload registers.
- Address low registers commonly enforce alignment by shifting at bit 2 or bit 3 and masking low address bits off, for example `CP_EOP_DONE_ADDR_LO`, `CP_STREAM_OUT_ADDR_LO`, `CP_APPEND_ADDR_LO`, and semaphore address low registers.

Major visible register families:

- Color buffer render-target state: trailing `CB_COLOR3_DCC_CONTROL` masks plus full `CB_COLOR4`, `CB_COLOR5`, `CB_COLOR6`, and `CB_COLOR7` base/base-ext, attrib2, view, info, attrib, DCC control, CMASK, FMASK, clear words, DCC base, and DCC base-ext fields. These define surface dimensions, slice/mip view, format/number type/component swap, DCC enable/compression controls, sample/fragment metadata, swizzle modes, resource type, and 256-byte-aligned metadata addresses.
- Command processor and graphics user-data/decode state under `xcd0_gc_gfxudec`: EOP done/fence addresses and data, streamout address and controls, primitive/statistics counters, scratch registers, append/fence registers, PFP/ME atomic preop registers, semaphore wait/signal registers, CP DMA source/destination/control/command registers, coherency base/size/control/status registers, indirect buffer offsets/bases/sizes, completion status, metadata base addresses, indirect draw/dispatch/index addresses, GDS backup addresses, and sample/coherency status.
- Front-end and geometry/raster state: `GRBM_GFX_INDEX`, VGT ring/index/instance/streamout/tessellation fields, WD buffer bases, `IA_MULTI_VGT_PARAM`, line stipple state, screen extent and trap-screen registers, and stereo X state.
- Shader/thread-trace and cache control: `SQ_THREAD_TRACE_*` base/size/mask/token/perf/control/mode/write-pointer/status/high-water/counter/userdata definitions plus `SQC_CACHES` and `SQC_WRITEBACK`.
- Depth, GDS, and SPI control: DB occlusion/Z-pass counters, GDS read/write/burst/atomic/GWS/OA fields, and SPI configuration plus wave limit controls.
- GC CANE error status under `xcd0_gc_gccanedec`: fatal/correctable/uncorrectable status fields, address validity, memory ID, ECC/parity flags, error info, and error counters.
- Performance data registers under `xcd0_gc_perfddec`: low/high counter data for CP, GRBM, shader engine, WD, IA, VGT, PA, SPI, SQ, SX, GDS, TA/TD/TCP/TCC/TCA, CB, DB, RLC, RMI, ATC L2, VM L2, and L2TLB counters, plus CP latency statistic data.
- Performance select/control registers under `xcd0_gc_perfsdec`: CP counter select fields for CPG/CPC/CPF, `CP_PERFMON_CNTL`, TC performance counter windows, latency stat selectors, draw object/window controls, and the beginning of `GRBM_PERFCOUNTER0_SELECT`.

## Control Flow

There is no runtime control flow in this chunk. It is compile-time data used by C code and macros that compose register values.

Typical consuming flow:

1. A GC 9.4.3 source file includes `gc_9_4_3_offset.h` for register offsets and `gc_9_4_3_sh_mask.h` for bit fields.
2. Driver code writes or updates a register by combining a field value with the visible `__SHIFT` and `_MASK` macros, often through AMDGPU helper macros that clear a mask and insert a shifted value.
3. MMIO writes then program hardware state such as color-buffer descriptors, CP coherency/DMA commands, SQ thread tracing, GDS atomics, SPI scheduling controls, or performance monitor selection.
4. MMIO reads use the same masks and shifts to decode status, counters, errors, and completion bits.

The register values defined here can alter driver behavior indirectly by changing how consumers pack or unpack hardware fields. A wrong shift or mask can make an otherwise correct register access program a different bit field.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants define bit-level ABI contracts between the Linux AMDGPU/KFD driver and GC 9.4.3 hardware registers.
- Consumer-visible state includes render target/color-compression setup, CP fences and events, streamout statistics, scratch state, semaphore signaling/waiting, DMA operations, cache coherency operations, indirect buffer bookkeeping, shader thread trace capture, GDS atomic/global-wave-sync resources, SPI scheduler behavior, error reporting, and performance counter collection.
- Many field pairs describe write-sensitive hardware state. Examples include `CP_COHER_CNTL` cache action bits, `CP_DMA_*_COMMAND` command bits, `GDS_ATOM_*` atomic operation controls, `SQ_THREAD_TRACE_MODE`, and performance monitor enable/state fields.
- Many other field pairs describe readback state: performance counter low/high data, CP completion/status, DB occlusion/Z-pass counts, CANE error status, and GDS atomic/OA readback registers.

## Dependencies

- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_offset.h`; this chunk supplies fields, not register addresses.
- Direct in-tree includes of this header are visible in:
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_3.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_2.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gc_9_4_3.c`
  - `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_v9.c`
- The constants depend on AMD's generated ASIC register database for GC 9.4.3. This file is not self-validating and should be regenerated from the same source as the offset/default headers rather than hand-edited.
- Consumers also depend on AMDGPU register access and field helper macros in the wider driver tree, such as helpers that use `REG_SET_FIELD`/`REG_GET_FIELD`-style token pasting with `__SHIFT` and `_MASK` names.
- Similar macro names exist in other ASIC generation headers. The same register or field name in another generation may have different fields or masks, so cross-generation reuse must include the correct header for the active IP version.

## Risks And Invariants

- Exact numeric fidelity is the main invariant. Any shift or mask change can silently corrupt MMIO field packing or unpacking.
- Macro spelling is part of the API. Token-pasting consumers require exact `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` names.
- Shift/mask pairs must remain coherent. A mask must correspond to the shifted field width and position; mismatched pairs can pass compilation while corrupting only the affected field.
- Full-register masks such as `0xFFFFFFFFL` are common and intentional. They should not be simplified or treated as suspicious duplicates.
- Fields named `UNUSED`, `RESERVED`, or `OBSOLETE` are still part of the generated register layout. Removing them may break consumers that preserve or intentionally clear those bits.
- Address fields with low-bit alignment masks, such as `ADDR_LO` or `BASE_256B`, must preserve their shifts and masks because they encode hardware alignment requirements.
- Repeated indexed families (`CB_COLOR4` through `CB_COLOR7`, performance counters, VGT/PA screen extents, GDS atomic/read pairs) are intentionally regular. Copy/paste or regeneration errors can be hard to notice because surrounding groups compile with nearly identical shapes.
- This chunk is not standalone complete: it begins after `CB_COLOR3_DCC_CONTROL` shifts and some masks, and ends before all `GRBM_PERFCOUNTER0_SELECT` masks are visible.

## Unresolved Cross-Chunk References

- Lines before 21924 contain the start of `CB_COLOR3_DCC_CONTROL` and likely the earlier `CB_COLOR0` through `CB_COLOR3` groups needed to compare all render-target slots.
- Lines after 24645 contain the rest of `GRBM_PERFCOUNTER0_SELECT`, subsequent GRBM performance select blocks, and later register fields in the same generated header.
- The offset values for every register named here are outside this chunk in `gc_9_4_3_offset.h`; absolute MMIO addresses cannot be derived from this chunk alone.
- Default/reset values, where available, are outside this chunk in related default headers or hardware documentation.
- The actual programming sequences for CP DMA, coherency, SQ thread trace, GDS atomics, CANE error handling, and performance counters live in AMDGPU/KFD source files outside this chunk.


### chunk_639f6ca783e3_0011 lines 24646-27099

# Chunk Research: chunk_639f6ca783e3_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`
Line range: 24646-27099

## Scope

This chunk is a generated-style AMD GC 9.4.3 register mask header slice. It contains only C preprocessor `#define` constants for register field shifts and masks; there are no functions, structs, enums, variables, executable statements, or local algorithms in this range.

The visible API is the macro naming contract used by AMDGPU register programming code:

- `<REGISTER>__<FIELD>__SHIFT` gives the starting bit position of a register field.
- `<REGISTER>__<FIELD>_MASK` gives the pre-shifted bit mask for that field.

The range contains 2,155 `#define` lines across 285 visible register names. It starts in the middle of `GRBM_PERFCOUNTER0_SELECT`, after earlier field shifts/masks were defined in the previous chunk, and ends after only the `RLC_SRM_INDEX_CNTL_ADDR_0__ADDRESS__SHIFT` macro for the next register is visible.

## API Surface

The first section completes global graphics register-bus performance counter selection and then defines many per-block performance-counter selectors:

- `GRBM_PERFCOUNTER1_SELECT` and `GRBM_SE0_PERFCOUNTER_SELECT` through `GRBM_SE3_PERFCOUNTER_SELECT` expose `PERF_SEL` fields plus user-defined busy/clean masks for DB, CB, VGT, TA, SX, SPI, SC, PA, GRBM, CP, IA, GDS, BCI, RLC, TC, WD, UTCL2, EA, and RMI style units depending on the selector.
- `WD`, `IA`, `VGT`, `PA_SU`, `PA_SC`, `SPI`, `SQ`, `SX`, `GDS`, `TA`, `TD`, `TCP`, `TCC`, `TCA`, `CB`, `DB`, `RLC`, and `RMI` performance counter select registers expose repeated `PERF_SEL`, optional secondary `PERF_SEL1/2/3`, `CNTR_MODE`, `PERF_MODE`, and block-specific filter fields.
- `SQ_PERFCOUNTER0_SELECT` through `SQ_PERFCOUNTER15_SELECT` add shader-queue-specific `SQC_BANK_MASK`, `SQC_CLIENT_MASK`, `SPM_MODE`, `SIMD_MASK`, and `PERF_MODE` fields.
- `SQ_PERFCOUNTER_CTRL`, `SQ_PERFCOUNTER_MASK`, and `SQ_PERFCOUNTER_CTRL2` define shader performance-counter enable/trace controls and masks.
- `SPI_PERFCOUNTER_BINS` defines four min/max bin pairs packed into 4-bit nibbles.
- `CB_PERFCOUNTER_FILTER` defines optional filters by operation, format, clear, MRT, sample count, and fragment count.

The middle of the chunk defines RLC streaming/performance monitoring and virtualization-oriented counter access:

- `RLC_SPM_PERFMON_CNTL`, ring base low/high, ring size, segment size, mux select address/data, ring read pointer, segment threshold, and per-block sample-delay registers describe RLC streaming performance monitor buffer layout and sampling cadence.
- Per-block RLC SPM sample delays cover CPG, CPC, CPF, CB, DB, PA, GDS, IA, SC, TCC, TCA, TCP, TA, TD, VGT, SPI, SQG, SX, and RMI, plus a global max sample delay.
- `RLC_PERFMON_CNTL`, `RLC_PERFCOUNTER0_SELECT`, and `RLC_PERFCOUNTER1_SELECT` expose RLC local performance monitor state and selector fields.
- `RLC_GPU_IOV_PERF_CNT_*` defines enable/mode/reset controls and indexed VFID/CNT_ID read/write address/data fields for GPU IOV performance counter access.
- `RMI_PERFCOUNTER*` and `RMI_PERF_COUNTER_CNTL` expose RMI counter selector, mode, instance, slice, start/stop/enable/clear, and saturate behavior.

The chunk then moves through address-block-labeled UTCL2 and GDFLL areas:

- `ATC_L2_PERFCOUNTER0_CFG`, `ATC_L2_PERFCOUNTER1_CFG`, and `ATC_L2_PERFCOUNTER_RSLT_CNTL` define ATC L2 event range, mode, enable, clear, start/stop trigger, enable-any, clear-all, and stop-on-saturate fields.
- `MC_VM_L2_PERFCOUNTER0_CFG` through `MC_VM_L2_PERFCOUNTER7_CFG` and `MC_VM_L2_PERFCOUNTER_RSLT_CNTL` repeat the same pattern for VM L2 counters.
- `L2TLB_PERFCOUNTER0_CFG` through `L2TLB_PERFCOUNTER3_CFG` and `L2TLB_PERFCOUNTER_RSLT_CNTL` repeat it for L2 TLB counters.
- `GDFLL_EDC_HYSTERESIS_CNTL` and `GDFLL_EDC_HYSTERESIS_STAT` define max hysteresis, hysteresis count, and EDC status fields.

The final and largest section is RLC control/state:

- Core RLC control and status registers include `RLC_CNTL`, `RLC_STAT`, `RLC_SAFE_MODE`, `RLC_RLCV_SAFE_MODE`, `RLC_SMU_SAFE_MODE`, `RLC_RLCV_COMMAND`, `SMU_RLC_RESPONSE`, and timestamp/clock count registers.
- Power and clock-management fields include `RLC_MEM_SLP_CNTL`, `RLC_MGCG_CTRL`, `RLC_CGCG_CGLS_CTRL`, `RLC_CGCG_CGLS_CTRL_2`, `RLC_CGCG_RAMP_CTRL`, `RLC_CGTT_MGCG_OVERRIDE`, `RLC_PG_CNTL`, `RLC_PG_DELAY`, `RLC_PG_DELAY_2`, `RLC_PG_DELAY_3`, `RLC_AUTO_PG_CTRL`, dynamic/static PG status/request registers, and CU power-gating masks.
- GPM and load-balancing fields include timer interrupt/control/status registers, `RLC_GPM_THREAD_RESET`, `RLC_GPM_THREAD_PRIORITY`, `RLC_GPM_THREAD_ENABLE`, `RLC_GPM_STAT`, general-purpose data registers, scratch address/data, log controls, interrupt disable/force controls, and load-balance counter/mask/parameter registers.
- SERDES register access and busy tracking includes CU and non-CU master mask/busy registers, read pending/master index/data registers, write masks, `RLC_SERDES_WR_CTRL`, and write data. These fields identify SE, GC, GC_GFX, TC, EA, spare, BPM, SRBM override, address, and index controls.
- SRM/GPM transfer fields include `RLC_SRM_CNTL`, ARAM/DRAM address/data registers, `RLC_SRM_GPM_COMMAND`, `RLC_SRM_GPM_COMMAND_STATUS`, `RLC_SRM_RLCV_COMMAND`, and `RLC_SRM_RLCV_COMMAND_STATUS`.

## Control Flow

There is no runtime control flow in this chunk. The effective flow is compile-time substitution:

1. AMDGPU GC 9.4.3 code includes this mask header together with matching register address headers.
2. Consumers construct register values by shifting field values using `__SHIFT` and masking with `_MASK`.
3. Register access helpers elsewhere perform MMIO, indirect, packet, or firmware-mediated reads and writes.

Hardware sequencing is implied by field names but not implemented here. For example, counter enable/clear/start/stop fields, safe-mode command/response fields, RLC timer controls, SERDES read/write controls, SRM FIFO command/status fields, power-gating delays, clock-gating overrides, and busy/status fields all require ordering and polling in driver code outside this header.

## State Model

This file owns no C state. It describes bit-level views of mutable hardware state:

- Performance observation state: selector IDs, counter modes, sample modes, SPM ring base/size/segment settings, mux selections, per-block delays, trigger fields, clear/enable flags, and result selection for many graphics, memory, TLB, RLC, RMI, and shader units.
- RLC execution state: enable/step/retry/read-cache controls, busy flags for RLC subunits and threads, safe-mode handshakes, RLCV commands, SMU responses/messages, microcode control, GPM thread reset/priority/enable, timer state, and general-purpose scratch/log data.
- Power and clock state: memory light/deep sleep controls, clock-gating and medium-grain clock-gating controls, CGCG/CGLS ramp and delay settings, PG control/status/request bits, CU masks, always-on masks, max power-gated CU settings, and load-balancing counters.
- SERDES and SRM state: master masks and busy indicators for CU/non-CU masters, indexed SERDES read/write addressing/data, SRM ARAM/DRAM address/data, and command FIFO status for GPM and RLCV transfers.
- Virtualization/IOV counter state: VFID and counter ID indexed read/write windows plus enable/mode/reset controls.

The actual state lives in GPU registers. These macros are constant encodings that downstream code uses to mutate or observe that hardware state.

## Dependencies

Direct dependencies are limited to the C preprocessor. The macros are useful only when paired with matching GC 9.4.3 register-offset definitions, typically in sibling `*_offset.h` or generated ASIC register headers.

Downstream dependencies are conceptual and behavioral:

- AMDGPU register helpers must use compatible 32-bit register types and combine these masks with the correct register addresses.
- Performance-monitoring code must know legal event IDs and mode values for `PERF_SEL`, `PERF_MODE`, `CNTR_MODE`, trigger, selector, instance, slice, and SPM fields; this header only gives bit positions.
- RLC, SMU, SRM, SERDES, clock-gating, and power-gating consumers must provide safe hardware sequencing, polling, privilege checks, and quiescence rules.
- Address-block labels such as `xcd0_gc_utcl2_atcl2pfcntldec`, `xcd0_gc_utcl2_vml2pldec`, `xcd0_gc_utcl2_l2tlbpldec`, `xcd0_gc_gdflldec`, and `xcd0_gc_rlcpdec` imply the generated ASIC register database organization but do not themselves define C namespaces.

## Risks

- Boundary incompleteness: line 24646 starts after the beginning of `GRBM_PERFCOUNTER0_SELECT`, so earlier fields for that register must be recovered from the previous chunk. Line 27099 ends after only `RLC_SRM_INDEX_CNTL_ADDR_0__ADDRESS__SHIFT`, so the rest of that register belongs to the next chunk.
- Generated repetition risk: many performance-counter blocks repeat similar layouts with small width differences, such as 8-bit, 9-bit, or 10-bit `PERF_SEL` masks and swapped `PERF_MODE2/PERF_MODE3` positions in some `SELECT1` registers. Mechanical consumers should use exact macro names and masks instead of assuming all units share one layout.
- High-bit signedness risk: masks use an `L` suffix, including values such as `0x80000000L`, `0xF0000000L`, `0xFFFF0000L`, and `0xFFFFFFFFL`. Callers should keep operations in unsigned 32-bit register types to avoid signed conversion surprises.
- Reserved/debug/ECO field risk: many RLC, clock-gating, SERDES, and performance-monitoring registers include `RESERVED`, spare, or low-level control fields. Writing non-reset values without ASIC-specific guidance can affect firmware, power management, or register-bus access.
- Sequencing risk: enable, reset, clear, start/stop, safe-mode command, SERDES write/read, SRM command FIFO, RLC thread, and power-gating controls are hardware-sensitive. The macros do not enforce polling of busy/status bits or ordering around firmware/SMU interactions.
- Counter programming risk: event selector and trigger fields are encoded but legal event IDs, filter meanings, overflow behavior, and saturation policies are not present here. Incorrect programming can silently collect meaningless data or disturb profiling sessions.
- Virtualization risk: GPU IOV fields expose VFID-indexed counter access. Consumers must ensure privilege and VF isolation outside this header.
- Naming irregularity risk: fields such as `*_MASK_MASK`, `BUSY_BUSY`, `RLC_SPM_INT_CNTL__RLC_SPM_INT_CNTL`, and numbered variants such as `TC0_1_MASTER_MASK` are generated names with repeated words. Any code-generation or search logic must preserve exact spelling.

## Unresolved Cross-Chunk References

- The previous chunk must provide the start of `GRBM_PERFCOUNTER0_SELECT`, including the register comment and earlier field definitions before `PA_BUSY_USER_DEFINED_MASK_MASK`.
- The next chunk must provide the remaining `RLC_SRM_INDEX_CNTL_ADDR_0` definitions, likely its address mask and reserved field, plus subsequent SRM index-control address registers.
- Whole-file synthesis should correlate this mask header with the matching GC 9.4.3 offset header so each field macro can be tied to an actual register address.
- Runtime usage and safe sequencing for RLC safe mode, SMU messages, SRM commands, SERDES access, power/clock gating, GPU IOV counters, and performance-monitoring setup must be resolved in AMDGPU source files that consume these macros.


### chunk_5d07c7f321ba_0012 lines 27100-29470

# Chunk Research: chunk_5d07c7f321ba_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`
Line range: 27100-29470

## Scope

This chunk is a middle slice of the generated GC 9.4.3 shift/mask header. It defines C preprocessor constants for register bitfield positions and masks; it does not define register offsets. The matching addresses live in `gc_9_4_3_offset.h`.

The requested range starts inside `RLC_SRM_INDEX_CNTL_ADDR_0`: line 27100 contains `RLC_SRM_INDEX_CNTL_ADDR_0__RESERVED__SHIFT`, while the preceding line 27099 contains `RLC_SRM_INDEX_CNTL_ADDR_0__ADDRESS__SHIFT`. The range ends inside `CGTS_CU10_TCPI_CTRL_REG`: line 29470 contains `CGTS_CU10_TCPI_CTRL_REG__TCPI_OVERRIDE__SHIFT`, and the remaining shifts/masks for that register continue after the chunk.

The visible range contains 2,179 `#define` lines, with 1,090 `__SHIFT` macros and 1,097 `_MASK` macros. The mismatch is expected because both boundaries split register blocks: the first visible register is missing one shift from the previous chunk, and the final visible register has only two visible shifts and no visible masks.

## APIs And Data Defined

- The API surface is generated macro data in the form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- These macros are consumed by AMDGPU/KFD field helpers such as `REG_SET_FIELD()` and `REG_GET_FIELD()`, which paste the register and field names into the generated macro identifiers.
- The chunk contains no functions, structs, enums, typedefs, inline helpers, variables, include guards, or executable C statements.
- Mask constants are 32-bit `L`-suffixed hexadecimal literals. Common patterns include full-word payload masks such as `0xFFFFFFFFL`, low-bit status masks, high reserved masks, and paired low/high halfword fields for two units in one register.

Major visible register families include:

- RLC save/restore memory indexed-control registers: `RLC_SRM_INDEX_CNTL_ADDR_0` through `_7` and `RLC_SRM_INDEX_CNTL_DATA_0` through `_7`.
- RLC SRM, CSIB, SMU, scheduler, general-purpose, semaphore, interrupt, spare interrupt, GPU clock count, and capture registers.
- UTCL1 control/status/error registers for GPM threads, SPM, and prewalker paths, including XNACK redo timer, drop/invalidate/fragment/snoop controls, busy/stall status, translated request error fields, VMID fields, and address fragments.
- RLC prewalker trigger/address/size controls and UTCL2 controls.
- RLC DSM/error-injection controls: `RLC_DSM_CNTL`, `RLC_DSM_CNTLA`, `RLC_DSM_CNTL2`, and `RLC_DSM_CNTL2A`, with fields for RLCG/RLCV instruction RAM, scratch RAM, TCTAG RAM, SPM scratch RAM, SRM data RAM, SRM address RAM, shader-engine scratch RAM lanes, and inject delay selection.
- RLC correctable/uncorrectable error status registers with validity flags, address fragments, memory IDs, ECC/parity/other/poison indicators, error info, and count fields.
- The `addressBlock: xcd0_gc_pwrdec` group, starting at line 27700, for CGTS power/clock-gating and disable-control fields.
- CGTS global controls: `CGTS_SM_CTRL_REG`, `CGTS_RD_CTRL_REG`, `CGTS_RD_REG`, `CGTS_TCC_DISABLE`, and `CGTS_USER_TCC_DISABLE`.
- Repeated CGTS per-CU control registers for CUs 0-15: `SP0`, `LDS_SQ`, `TA_SQC`, `SP1`, and `TD_TCP` register layouts, plus the beginning of `TCPI` register layouts for CUs 0-10.

## Control Flow

There is no runtime control flow in this chunk. The effective flow is compile-time macro expansion followed by runtime MMIO in consumer code:

1. A GC 9.4.3 consumer includes this shift/mask header, usually with `gc_9_4_3_offset.h`.
2. Driver code reads, composes, or modifies a 32-bit register value using helpers such as `RREG32_SOC15()`, `WREG32_SOC15()`, `SOC15_REG_OFFSET()`, or KFD/amdgpu wrapper functions.
3. Field helpers such as `REG_SET_FIELD(value, REG, FIELD, x)` and `REG_GET_FIELD(value, REG, FIELD)` expand to the matching `REG__FIELD_MASK` and `REG__FIELD__SHIFT` constants from this file.
4. The helper masks, shifts, and merges or extracts the requested bitfield.

The macros therefore affect hardware behavior indirectly. A wrong bit position or mask in this file can make otherwise correct driver code program or decode the wrong RLC, UTCL1, DSM, error-status, CGTS, CU, TCC, or TCPI field.

## State And Data Effects

- This chunk has no mutable software state and performs no MMIO itself.
- It describes hardware register layout state. Consumers use these constants to interpret status registers and to construct writes to control registers.
- RLC SRM index/data fields determine how save/restore memory index payloads are addressed and written by external routines.
- RLC/SMU command and argument fields expose full-register command payloads; scheduler and general-purpose fields expose packed or full-width control data.
- UTCL1 and prewalker fields affect or report translation/cache behavior: retry timer counts, drop mode, invalidate requests, fragment limit mode, force snoop, busy/stall status, request-error type, VMID, and error address fragments.
- DSM fields describe RAM irritator and error-injection controls. These are diagnostic or validation-oriented knobs, and incorrect writes may intentionally inject or simulate hardware errors.
- UE/CE status fields expose error reporting state, including validity, address, memory ID, ECC/parity/other/poison type, info fields, and counters.
- CGTS fields define clock/power-gating policy and override state for shader microblocks: sequence delays, MGCG enable, SM mode, light-sleep override, TCC disable masks, and per-CU SP/LDS/SQ/TA/SQC/TD/TCPF/TCPI override and busy/light-sleep/SIMD-busy controls.
- Reserved masks document bit occupancy. Read-modify-write code should preserve reserved bits unless the hardware sequence explicitly requires a different value.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_offset.h` supplies the matching `reg*` address and `*_BASE_IDX` definitions. For example, this chunk's field names correspond to offsets such as `regRLC_SRM_INDEX_CNTL_ADDR_0`, `regRLC_DSM_CNTL`, `regCGTS_SM_CTRL_REG`, and `regCGTS_CU10_TCPI_CTRL_REG`.
- Direct includes of this GC 9.4.3 mask header are visible in `amdgpu/gfx_v9_4_3.c`, `amdgpu/gfxhub_v1_2.c`, `amdgpu/amdgpu_amdkfd_gc_9_4_3.c`, and `amdkfd/kfd_device_queue_manager_v9.c`.
- Field helpers are defined in `amdgpu/amdgpu.h`: `REG_FIELD_SHIFT`, `REG_FIELD_MASK`, `REG_SET_FIELD`, and `REG_GET_FIELD` paste tokens into this header's generated macro names.
- MMIO and SOC15 address helpers outside this chunk, including `SOC15_REG_OFFSET()` and RREG/WREG variants, are needed to turn the offset header plus these field macros into actual register reads and writes.
- Hardware semantics come from the GC 9.4.3 ASIC register database or documentation that generated this header; this chunk only exposes bit positions and masks, not legal values, reset values, access permissions, or sequencing requirements.

## Risks And Invariants

- Macro names are a source-level ABI for token-pasting helpers. Renaming a register or field macro breaks consumers even when numeric values are unchanged.
- Shift/mask pairs must remain aligned. A single-bit drift in fields such as `TCPI_LS_OVERRIDE`, `RLC_DSM_CNTL2__INJECT_DELAY`, or `RLC_UE_ERR_STATUS_HIGH__ERR_INFO` can silently alter unrelated hardware state.
- The chunk starts and ends inside register blocks. Local pair-count validation must account for `RLC_SRM_INDEX_CNTL_ADDR_0__ADDRESS__SHIFT` before line 27100 and the rest of `CGTS_CU10_TCPI_CTRL_REG` after line 29470.
- Repeated CGTS CU blocks are highly mechanical but not perfectly uniform. Several odd-numbered `TA_SQC` registers in the visible range expose only the `TA` half, while even-numbered or other visible CUs often expose both `TA` and `SQC` halves. Tooling should not assume every CU has identical field counts.
- `CGTS_TCC_DISABLE` in this GC 9.4.3 chunk uses `WRITE_DIS` plus `TCC_DISABLE`, while other GC generations may expose additional high disable fields. Cross-generation reuse must compare exact field names.
- Full-width masks such as `*_DATA_MASK`, `*_ADDRESS_MASK`, `*_LENGTH_MASK`, `*_CMD_MASK`, and `*_ARG_MASK` do not imply identical semantics; they may represent payload data, address fragments, lengths, commands, counters, or status words.
- Reserved masks are not normal writable feature fields. Clearing or setting them by direct mask arithmetic can violate hardware reserved-bit requirements.
- Some generated field spellings are intentionally mixed-case, including `Translated_ReqError`, `Translated_ReqErrorVmid`, `StallOnTrans`, and `CPG_stat_inval`; case changes break preprocessor lookup.
- DSM and error-injection fields are especially risky for runtime writes because they can enable RAM irritators or error injection. Consumer code should gate such access behind the intended diagnostic paths.

## Unresolved Cross-Chunk References

- The preceding chunk contains the start of `RLC_SRM_INDEX_CNTL_ADDR_0`, including the `ADDRESS__SHIFT` line and the preceding `RLC_SRM_RLCV_COMMAND_STATUS` block.
- The following chunk contains the remainder of `CGTS_CU10_TCPI_CTRL_REG`, including its remaining shifts and masks, then continues with later TCPI/CU/power-decoding fields.
- The actual register addresses for all visible field blocks are in `gc_9_4_3_offset.h`, not in this chunk.
- Driver code that sequences RLC SRM programming, UTCL1/prewalker programming, DSM/error-injection operations, and CGTS override policy lives outside this header. This report identifies the field contracts but cannot validate those runtime sequences from this chunk alone.
- Legal values for enumerated fields such as `SM_MODE`, `BASE_MODE`, `ROW_MUX_SEL`, `REG_MUX_SEL`, `PRIME_MODE`, DSM data-select fields, and error-injection delay controls are not defined here.


### chunk_a23939ec4c63_0013 lines 29471-31649

# Chunk Research: chunk_a23939ec4c63_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`
Line range: 29471-31649

## Scope

This chunk is the final slice of the generated AMD GC 9.4.3 shader-mask header. It contains C preprocessor constants for register field bit shifts and bit masks, followed by the file-closing `#endif` at line 31649. The range is data-only header content: there are no functions, structs, enums, inline helpers, executable statements, or runtime branches.

The chunk starts in the middle of the `CGTS_CU10_TCPI_CTRL_REG` field block, after its `TCPI` and `TCPI_OVERRIDE` shift definitions from the previous chunk. It then completes the CU10 TCPI masks, covers complete TCPI blocks for CUs 11 through 15, a large group of clock-gating and clock-throttle registers, several hypervisor/IOV/VM register address blocks, PSP security/debug blocks, and the final `sqind` wave/debug/interrupt-word register fields.

Within lines 29471-31649, there are 1,914 visible `#define` lines and 253 comment/address-block marker lines. Most register blocks follow the generated pattern `<REGISTER>__<FIELD>__SHIFT` plus `<REGISTER>__<FIELD>_MASK`.

## APIs And Data Defined

- The public API surface is a generated macro set. Downstream code includes this header and refers to constants by exact macro names such as `CGTT_SPI_PS_CLK_CTRL__ON_DELAY__SHIFT`, `RLC_GPU_IOV_VF_ENABLE__VF_ENABLE_MASK`, or `SQ_WAVE_STATUS__HALT_MASK`.
- Shift macros encode bit positions as hexadecimal integers. Mask macros encode the corresponding bit ranges as hexadecimal constants with an `L` suffix.
- The visible field constants target 32-bit hardware register values. Many full-width data fields use `0xFFFFFFFFL`; narrower fields use masks such as `0x0000007FL`, `0xFFFF0000L`, or `0x80000000L`.
- The range exposes no callable functions. Its "API" is entirely compile-time symbol names consumed by AMDGPU register helper macros, token-pasting field encoders, direct read/modify/write code, and debug or virtualization paths.

Major register families visible in this chunk:

- Compute-unit TCPI clock state: the tail of `CGTS_CU10_TCPI_CTRL_REG` plus complete `CGTS_CU11_TCPI_CTRL_REG` through `CGTS_CU15_TCPI_CTRL_REG`. These define `TCPI`, override, busy override, light-sleep override, SIMD-busy override, and reserved-bit fields.
- Graphics clock-gating controls: `CGTT_SPI_PS_CLK_CTRL`, `CGTT_SPIS_CLK_CTRL`, `CGTX_SPI_DEBUG_CLK_CTRL`, `CGTT_SPI_CLK_CTRL`, `CGTT_PC_CLK_CTRL`, `CGTT_BCI_CLK_CTRL`, `CGTT_VGT_CLK_CTRL`, `CGTT_IA_CLK_CTRL`, `CGTT_WD_CLK_CTRL`, `CGTT_PA_CLK_CTRL`, `CGTT_SC_CLK_CTRL0/1/2`, `CGTT_SQ_CLK_CTRL`, `CGTT_SQG_CLK_CTRL`, `SQ_ALU_CLK_CTRL`, `SQ_TEX_CLK_CTRL`, `SQ_LDS_CLK_CTRL`, `SQ_POWER_THROTTLE`, `SQ_POWER_THROTTLE2`, `TD_CGTT_CTRL`, `TA_CGTT_CTRL`, `CGTT_TCPI_CLK_CTRL`, `TCX_CGTT_SCLK_CTRL`, `DB_CGTT_CLK_CTRL_0`, `CB_CGTT_SCLK_CTRL`, `TCC_CGTT_SCLK_CTRL`, `TCC_CGTT_SCLK_CTRL2/3`, `TCA_CGTT_SCLK_CTRL`, `CGTT_CP_CLK_CTRL`, `CGTT_CPC_CLK_CTRL`, `CGTT_RLC_CLK_CTRL`, `RLC_GFX_RM_CNTL`, `RMI_CGTT_SCLK_CTRL`, and `CGTT_TCPF_CLK_CTRL`.
- `xcd0_gc_hypdec` command processor and RLC hypervisor registers: CP microcode address/data/checksum registers for PFP, ME, CE, MEC1, and MEC2; `CP_HYP_XCP_CTL`; RLC GPM microcode address/data; GRBM SR select/data registers; MCM address; GPU IOV VF enable/config/timer/doorbell/mask/semaphore/clock registers; scheduler and active-function fields; IOV microcode and scratch access; F32 controls; SDMA0 through SDMA7 status and busy-status registers; SMU/RLC response and IOV interrupt force/disable registers.
- `xcd0_gc_utcl2_vmsharedhvdec` VM and peer-memory controls: `MC_VM_FB_SIZE_OFFSET_VF0` through `MC_VM_FB_SIZE_OFFSET_VF15`, MARC base/relocation/length low and high registers, `VM_IOMMU_CONTROL_REGISTER`, `VM_IOMMU_PERFORMANCE_OPTIMIZATION_CONTROL_REGISTER`, `VM_PCIE_ATS_CNTL`, `VM_PCIE_ATS_CNTL_VF_0` through `VM_PCIE_ATS_CNTL_VF_15`, `MC_SHARED_ACTIVE_FCN_ID`, and `MC_VM_XGMI_GPUIOV_ENABLE`.
- `xcd0_gc_pspdec` security/debug registers: `CPG_PSP_DEBUG`, `CPC_PSP_DEBUG`, `CP_PSP_XCP_CTL`, `GRBM_SEC_CNTL`, `GRBM_IOV_ERROR_FIFO_DATA`, `GRBM_DSM_BYPASS`, CAM index/data registers for normal and hypervisor paths, and `RLC_FWL_FIRST_VIOL_ADDR`.
- `sqind` shader queue indirect/debug registers: local SQ debug status/control, wave validity, wave mode/status/trap status/hardware ID/allocation/IB state/debug registers, wave PC/instruction/TTMP/M0/EXEC fields, and interrupt-word encodings for auto, common, and wave contexts.

Several comment-only register names appear in the `sqind` section without fields in this chunk: `SQ_PERF_SNAPSHOT_DATA`, `SQ_PERF_SNAPSHOT_DATA1`, `SQ_PERF_SNAPSHOT_PC_LO`, and `SQ_PERF_SNAPSHOT_PC_HI`. These markers are still part of the generated register map context, but no field macros are emitted locally for them.

## Control Flow

There is no runtime control flow in this chunk. The effective flow is compile-time and downstream:

1. AMDGPU GC 9.4.3 code includes this generated mask header with the matching offset/header set.
2. Driver code or register helper macros select a register field by name.
3. The selected `__SHIFT` and `_MASK` constants are used to encode a field value into a 32-bit register word, clear/update an existing field, or decode hardware state read back from a register.
4. The resulting values are sent to the GPU through MMIO, command packets, firmware-facing paths, virtualization state management, debug reads, or wave inspection paths outside this file.

If a macro in this chunk is wrong, C control flow in consumers usually remains unchanged. The failure mode is indirect: the driver compiles but writes, tests, or decodes the wrong hardware bits.

## State And Data Effects

- This chunk has no mutable software state. It only defines compile-time integer constants.
- The constants describe hardware state domains that can become mutable when consumers write registers using these masks.
- The clock-gating blocks affect how individual graphics front-end, shader, texture/cache, render-backend, command-processor, RLC, and TCPI clock domains are delayed, stalled, overridden, or force-enabled. Fields such as `ON_DELAY`, `OFF_HYSTERESIS`, `SOFT_STALL_OVERRIDE*`, `GRP*_OVERRIDE`, `REG_OVERRIDE`, `CLKON`, `CLKOFF`, and `*_CLKON_OVERRIDDEN` indicate both policy and status/control bits.
- The hypervisor/IOV blocks describe state for virtual functions, PF/VF doorbells, VM busy reporting, scheduling, active function IDs, virtual reset requests, SDMA save/preempt/restore status, scratch/ucode access windows, and semaphore client IDs.
- The VM shared-hypervisor block describes per-VF framebuffer size/offset windows, MARC base/relocation/length apertures, IOMMU enable/performance bits, PCIe ATS enablement, active VF identification, and XGMI GPUIOV PF/VF enable masks.
- The PSP/security block describes privilege/VMID violation controls, physical XCC identity, GRBM debug enable, IOV error FIFO layout, CAM remapping fields, DSM bypass, and first firewall-violation address/status fields.
- The SQ indirect block describes wavefront debug and execution state: mode bits, trap status, hardware coordinates, queue/VM identity, GPR/LDS allocation, instruction-buffer counters, PC/instruction data, temporary registers, EXEC masks, and interrupt packet layout.

## Dependencies

- The chunk depends on the C preprocessor and on inclusion from AMDGPU GC 9.4.3 sources. No local declarations are usable without being included into C translation units.
- It is paired with the corresponding GC 9.4.3 register offset/address headers, especially the matching `gc_9_4_3_offset.h` family in the same ASIC register tree. This chunk supplies field layout, not register addresses.
- Consumers typically depend on AMD register helper macros that paste register and field tokens into `__SHIFT` and `_MASK` names, plus read/modify/write helpers that expect masks to be unshifted field masks in the final register position.
- Hardware semantics are external to this header and come from AMD's generated register database or hardware specification. This file encodes numeric positions and masks but does not explain legal values, side effects, privilege requirements, or reset behavior.
- Address-block comments such as `xcd0_gc_hypdec`, `xcd0_gc_utcl2_vmsharedhvdec`, `xcd0_gc_pspdec`, and `sqind` are integration hints for register space ownership and access path, but the actual routing/access methods are outside this chunk.

## Risks And Invariants

- Macro spelling is part of the ABI between generated headers and driver code. Token-pasting consumers require exact register names, field names, double-underscore placement, and suffixes.
- Shift/mask pairs must stay consistent. A single-bit mismatch can silently corrupt clock gating, virtualization scheduling, VM apertures, security/debug controls, or wavefront debug reads.
- Repeated VF and SDMA instance blocks are particularly copy-sensitive. `MC_VM_FB_SIZE_OFFSET_VF0` through `VF15`, `VM_PCIE_ATS_CNTL_VF_0` through `VF_15`, `MC_VM_XGMI_GPUIOV_ENABLE__ENABLE_VF*`, and `RLC_GPU_IOV_SDMA0_STATUS` through `SDMA7_STATUS` must remain instance-aligned.
- Many fields are reserved or high-bit control/status fields. Consumers should preserve reserved bits according to the hardware programming guide rather than treating every generated mask as safe to write.
- The clock-gating registers contain negative and override-style controls. Misinterpreting `SOFT_STALL_OVERRIDE*`, `GRP*_OVERRIDE`, `*_CLKON_OVERRIDDEN`, or throttle fields as ordinary enables can cause power-management, hang-detection, or performance problems.
- Hypervisor, PSP, firewall, IOV, and VM fields have elevated security and isolation implications. Incorrect masks in these blocks can expose the wrong VF/PF state, mis-handle doorbells, misreport active function IDs, or decode violation data incorrectly.
- Wave debug/status fields expose live execution context. Wrong masks can make debug, trap handling, profiling, or postmortem diagnostics misleading even when normal rendering/compute paths still run.
- Because this is generated content, manual edits are high risk. Regeneration from the authoritative register specification is safer than local hand changes.

## Unresolved Cross-Chunk References

- Lines before 29471 contain the start of `CGTS_CU10_TCPI_CTRL_REG`, including at least the block comment and early shift macros for `TCPI` and `TCPI_OVERRIDE`. This chunk only sees the later CU10 shifts and masks.
- Earlier chunks contain the include guard opening, file-level license/provenance, and the preceding GC 9.4.3 register families. This chunk only observes the closing `#endif` at line 31649.
- No lines follow this chunk; line 31649 is the end of `gc_9_4_3_sh_mask.h`.
- The matching offset headers and all C source files that program these fields are outside this chunk, so this report cannot verify which macros are actively used or whether any visible comment-only registers intentionally have no field macros.
- The hardware register specification and generator inputs are not present here, so legal values, reset values, access permissions, and side effects for reserved, security, IOV, and wave-debug fields remain external.

