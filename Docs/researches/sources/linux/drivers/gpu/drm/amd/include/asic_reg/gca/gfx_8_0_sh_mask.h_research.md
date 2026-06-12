# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_0d2a5bccefb0_0001: lines 1-4699
- chunk_0df4d048ad87_0002: lines 4700-9311
- chunk_e089f7cd235c_0003: lines 9312-13973
- chunk_defb6a0e9dc3_0004: lines 13974-19167
- chunk_c11b71415112_0005: lines 19168-20836

## Synthesized Findings

### chunk_0d2a5bccefb0_0001 lines 1-4699

# Chunk Research: chunk_0d2a5bccefb0_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_sh_mask.h`
Line range: 1-4699

## Scope Overview

This chunk is the opening 4,699 lines of a generated AMD GFX 8.0 register mask header. It contains the MIT-style AMD register-documentation license, the include guard `GFX_8_0_SH_MASK_H`, and a large sequence of preprocessor constants. There are no C functions, structs, enums, inline helpers, or executable statements in this range.

The exposed API is the macro namespace itself. Each field is represented by a pair of constants named like `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`. Consumers combine these with AMDGPU helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, direct shifts, and bitwise masks to pack or unpack 32-bit MMIO register values for GFX 8.0 hardware. The matching register address definitions live outside this file, for example `gfx_8_0_d.h`; this header supplies bit layout only.

## API Surface

### Header Guard and License

- Lines 1-25 define the license block and `GFX_8_0_SH_MASK_H` include guard.
- The file-level contract is entirely preprocessor-based. Including this header makes all visible field masks and shifts available globally.
- The guard is not closed inside this chunk because the full file continues to line 20836.

### Color Buffer Register Fields

- Lines 27-34 define full-width blend constant registers: `CB_BLEND_RED`, `CB_BLEND_GREEN`, `CB_BLEND_BLUE`, and `CB_BLEND_ALPHA`.
- Lines 35-46 expose global color-buffer DCC and color-control fields:
  - `CB_DCC_CONTROL` overwrite-combiner disable/sharing/watermark bits.
  - `CB_COLOR_CONTROL` degamma, mode, and `ROP3` fields.
- Lines 47-174 define repeated `CB_BLEND0_CONTROL` through `CB_BLEND7_CONTROL` fields. Each render target gets the same blend layout: color source blend, color combine function, color destination blend, alpha source/combine/destination blend, separate-alpha enable, global enable, and ROP3 disable.
- Lines 175-318 define per-render-target color base, pitch, slice, and view fields:
  - `CB_COLOR[0-7]_BASE__BASE_256B` full-width base addresses.
  - `CB_COLOR[0-7]_PITCH` tile and FMASK tile maxima.
  - `CB_COLOR[0-7]_SLICE` tile maxima.
  - `CB_COLOR[0-7]_VIEW` slice start/max fields.
- Lines 319-574 define `CB_COLOR[0-7]_INFO`. These include surface endian/format/type/swap fields, fast clear, compression, blend behavior, CMASK/FMASK/DCC enablement, and `CMASK_ADDR_TYPE`.
- Lines 575-910 define `CB_COLOR[0-7]_ATTRIB`, per-target `CB_COLOR[0-7]_DCC_CONTROL`, CMASK/FMASK base and slice fields, clear words, and DCC base fields.
- Lines 927-958 define global target and shader write masks, with 4-bit lanes for targets/outputs 0-7.
- Lines 959-1046 define color-buffer hardware control/configuration fields such as cache eviction points, FIFO/tag counts, overwrite-combiner controls, and debug-oriented "chicken bits".
- Lines 1047-1136 define CB performance counter filters/selectors and 64-bit counter low/high halves.
- Lines 1117-1136 also define CB clock-gating control fields via `CB_CGTT_SCLK_CTRL`.
- Lines 1137-1284 define CB debug buses 17-22. These expose busy, pending, FIFO, state, credit, and outstanding transaction fields for color-buffer pipeline diagnosis.

### Command Processor and Ring State

- Lines 1285-1330 define `CP_DFY_*` fields for a DFY/data-fill style engine: policy, memory type, reset/mode/enable, status counters, address high/low, data words 0-15, and command offset/size.
- Lines 1331-1420 define CPC/CP ring-buffer base and control fields:
  - `CP_CPC_MGCG_SYNC_CNTL` warmup/cooldown.
  - `CP_RB0_BASE`, `CP_RB_BASE`, `CP_RB1_BASE`, `CP_RB2_BASE` and high-address variants.
  - `CP_RB*_CNTL` buffer size, block size, memory type, swap, minimum availability, cache policy, no-update, and read-pointer-write enable fields.
  - `CP_RB*_RPTR_ADDR`, `CP_RB*_RPTR_ADDR_HI`, and `CP_RB*_WPTR` fields.
- Lines 1421-1702 define CP interrupt enable/status fields for global and ring-specific variants:
  - `CP_INT_CNTL`, `CP_INT_CNTL_RING[0-2]`.
  - `CP_INT_STATUS`, `CP_INT_STATUS_RING[0-2]`.
  - Repeated bit positions cover VM doorbell writes, ECC, WRM timeout, busy/context events, idle, privilege violations, opcode errors, timestamp, reserved-bit errors, and generic interrupts.
  - `CP_INT_STATUS_RING0` uses `GCNTX_BUSY_INT_STAT` where the generic status uses `CNTX_BUSY_INT_STAT`; consumers must use the exact macro name for that register variant.
- Lines 1703-1758 define device ID, ring/pipe priority counters, endian swap, ring VMIDs, pipe VMIDs, and CP/MEC doorbell range controls.
- Lines 1759-1816 define PFP, ME, CE, and MEC microcode address/data RAM fields.
- Lines 1817-1846 define CP/CPC/CPF clock-gating controls.
- Lines 1847-1868 define F32 interrupt and interrupt-disable fields for PFP, MEC1, and MEC2.
- Lines 1869-1912 define virtualization, CP power, memory sleep, ECC first occurrence, PQ write-pointer polling, and queue mask fields.

### CPC, CPF, MEC, and Performance State

- Lines 1913-2354 define CPC and per-MEC-pipe interrupt controls and statuses. The fields repeat over `CP_ME1_PIPE[0-3]` and `CP_ME2_PIPE[0-3]` for query status, dequeue request, ECC, SUA violation, WRM timeout, privilege, opcode, timestamp, reserved-bit, and generic interrupt bits.
- Lines 2355-2386 define `CP_ME1_INT_STAT_DEBUG` and `CP_ME2_INT_STAT_DEBUG` asserted-state debug bits.
- Lines 2387-2450 define ME1/ME2 priority counters, per-pipe priority fields, program counter starts, and interrupt routine starts.
- Lines 2451-2496 define context count limits, IQ wait timers, VMID reset/preempt/status, CPC interrupt context IDs, and PQ doorbell status.
- Lines 2497-2514 define CPC instruction-cache base/control/operation fields.
- Lines 2515-2598 define CPC busy/status registers, including MEC1/MEC2 busy bits, RCIU/ROQ/TCIU/scratch/QU/ATCL2IU status, and split busy-stat fields for MEC1 and MEC2 queues/pipes.
- Lines 2599-2628 define CPC stalled-state bits for RCIU, TCIU, MEC1/MEC2 packet decode/wait states, and ATC waits.
- Lines 2629-2708 define CPF status and busy-state fields for ROQ, CSF, semaphore, interrupt, TCIU, HQD, PRT, ATCL2IU, and dispatch/fetch subunits.
- Lines 2709-2728 define CPF stalled-state fields.
- Lines 2729-2752 define CPC free-count, MEC control halt/step/reset bits, MEC header dumps, and CPC scratch index/data.
- Lines 2753-2818 define CPG, CPC, and CPF performance counter select and low/high fields.

### Draw, Stream-Out, Atomics, Coherency, and DMA

- Lines 2819-2890 define draw object/window controls, PRT LOD stats, primitive-written/needed counters, pipe stats address, and many graphics-pipeline invocation/counter registers.
- Lines 2891-2912 define pipe-stats and stream-out memory type/cache controls, stream-out completion, and scratch registers.
- Lines 2913-2962 define PFP/ME atomic pre-operation words, GDS atomic pre-operation words, append address/data/fence fields, and memory read/write address/data registers.
- Lines 2963-3156 define semaphore, wait-reg-mem timeout, and CP coherency controls. `CP_COHER_CNTL` is a broad synchronization register covering TC, CB, DB, shader K-cache/I-cache, destination bases, and writeback/volatile-style action bits.
- Lines 3157-3224 define coherency size/base/status and destination base low/high fields.
- Lines 3225-3338 define CP DMA ME/PFP source/destination addresses, control fields, command fields, DMA buffer status, and read tag validity. ME and PFP variants share the same field layout.
- Lines 3339-3422 define PFP load controls, scratch access, ring/IB offsets, CE ring/IB offsets, completion status, predicate visibility, metadata bases, indirect draw/dispatch/index/GDS backup addresses, and sample status bits.

### CP Pipeline Diagnostics and Queue State

- Lines 3423-3538 define `CP_STALLED_STAT1`, `CP_STALLED_STAT2`, and `CP_STALLED_STAT3`, covering ME/PFP/CE/RBIU/RCIU/TCIU/ATCL stall causes, buffer waits, partial flush waits, append waits, and surface-sync clean/idle waits.
- Lines 3539-3576 define `CP_BUSY_STAT` and `CP_STAT` fields for parsing, ring/ROQ, DC, ATCL2IU, PFP, MEQ, ME, query, semaphore, interrupt, surface sync, DMA, RCIU, scratch RAM, CPC/CPG, CE, TCIU, and global `CP_BUSY`.
- Lines 3577-3726 define header dumps, GRBM free counts, CSF state, ME control, context status, ring read pointer, write-pointer polling/delay, CE/IB/ST base and buffer sizes, queue thresholds, available counts, command data, ROQ/STQ/MEQ/CEQ pointer stats, interrupt debug state, perfmon control, ring/pipe/VMID selectors, and HPD/HQD setup.
- Lines 3887-4152 define many HQD/MQD queue-management fields:
  - HQD active/VMID/persistent state, priorities, quantum, PQ base/RPTR/WPTR/doorbell/control, IB base/RPTR/control, IQ timer/RPTR, dequeue request, offload, semaphore command, message type, atomic pre-ops, HQ scheduler/status/control, MQD control, EOP base/control/RPTR/WPTR/events, context-save base/control/size, GDS resource state, HQD error, EOP memory write pointer, and done counts.
  - These are directly used by VI-generation KFD queue/MQD setup code, e.g. `kfd_mqd_manager_vi.c` includes this header and sets fields such as `CP_HQD_PQ_CONTROL__RPTR_BLOCK_SIZE__SHIFT`, `CP_HQD_PQ_CONTROL__PQ_ATC__SHIFT`, `CP_HQD_PQ_CONTROL__MTYPE__SHIFT`, and HQD doorbell/control bits.

### Depth Buffer Register Fields

- Lines 4169-4212 begin the DB/depth-buffer family with Z/stencil read/write bases, `DB_DEPTH_INFO`, `DB_Z_INFO`, and `DB_STENCIL_INFO`.
- Lines 4213-4260 define depth size/slice/view and DB render/count controls.
- Lines 4261-4308 define `DB_RENDER_OVERRIDE` bits for forcing HiZ/HiS behavior, shader Z order, fast-Z/stencil disables, cull/read/color-kill behavior, viewport/range controls, compression preservation, and valid/dirty forcing.
- Lines 4309-4332 define `DB_RENDER_OVERRIDE2` fields for partial squad launch, expclear optimizations, reg snoop, depth bounds, separate HiZ/HiS functions, preserve controls, and fast-pass disabling.
- Lines 4333-4380 define EQAA, shader control, depth bounds, clear values, HTILE base/surface/preload, and stencil ref/mask fields.
- Lines 4381-4440 define stencil compare-state, depth control, stencil operations, alpha-to-mask, and DB performance counter selects.
- Lines 4441-4500 define DB performance counter select1, low, and high registers.
- Lines 4501-4668 define `DB_DEBUG` and `DB_DEBUG2` fields for compression-disable/debug read controls, forced HiZ/HiS, cache miss behavior, sync disables, TC Z/range cache behavior, PREZ/REZ stalls, tile grouping, HTILE pairing, forwarding/coherency controls, and write-stall behavior.
- Lines 4669-4699 begin `DB_DEBUG3`, ending mid-register field list at `DB_DEBUG3__SLOW_PREZ_TO_A2M_OMASK_RATE_MASK`.

## Control Flow

There is no runtime control flow in this chunk. The effective flow is compile-time textual inclusion:

1. A source file includes `gfx_8_0_sh_mask.h`.
2. The include guard prevents duplicate macro definitions in one translation unit.
3. Call sites build or decode register values using paired mask/shift macros.
4. The resulting constants flow into MMIO reads/writes, saved MQD images, firmware/queue initialization, diagnostics, and performance-counter setup in other AMDGPU/KFD code.

The chunk therefore acts as data consumed by other code. Any behavioral sequencing, locking, register ordering, or MMIO side effects are outside this header and must be studied in consumers such as `amdgpu/gfx_v8_0.c`, `amdkfd/kfd_mqd_manager_vi.c`, and register access helpers.

## State and Data Model

- All state represented here is hardware register state. The header does not allocate storage or hold runtime state.
- Masks are 32-bit field masks. Many full-register fields use `0xffffffff`.
- Shifts are hexadecimal integer bit offsets. For a field, the intended packed value is typically `(value << FIELD__SHIFT) & FIELD_MASK`, or the repository's `REG_SET_FIELD` equivalent.
- Repeated register families encode indexed hardware instances:
  - Color render targets 0-7.
  - CB blend controls 0-7.
  - CP rings 0-2.
  - ME1/ME2 pipes 0-3.
  - Performance counters 0-3.
  - HQD queue state fields used by compute queues.
- Address fields use several alignment conventions visible in field names and masks:
  - `BASE_256B` fields are 256-byte granular.
  - Some low address fields start at shift 2 or 3, indicating 4- or 8-byte alignment.
  - High-address fields are often 8-bit or 16-bit upper portions, depending on register family.

## Dependencies

- Register offsets are not in this chunk. Consumers need matching definitions such as `mmCP_HQD_PQ_CONTROL` from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_d.h`.
- Consumer macros such as `REG_SET_FIELD` and `REG_GET_FIELD` are defined elsewhere in AMDGPU headers and assume this naming convention: `<REG>__<FIELD>_MASK` and `<REG>__<FIELD>__SHIFT`.
- The register semantics are hardware-defined for AMD GFX 8.0/VI ASICs; this header does not validate legal values.
- KFD VI MQD management includes this header directly and consumes HQD/MQD fields for queue setup.
- The broader `gfx_v8_0.c` driver includes this header and uses many generated masks/shifts for device initialization, queue setup, clock/power controls, and diagnostics.
- Neighboring generated headers for GFX 6/7/9+ show similar macro families but with bit-layout differences. Code must include the generation-specific header that matches the target ASIC.

## Risks and Edge Cases

- This file is generated-style register data. Manual edits can silently corrupt MMIO programming with no compiler error if the macro still exists and has an integer value.
- Mask/shift pairs are atomic from a consumer perspective. Splitting or losing one side breaks `REG_SET_FIELD`/`REG_GET_FIELD` expansion.
- Some macro names contain unusual or misspelled hardware nomenclature, such as `SEMAPOHRE`, `Z_PASS_ACITVE`, `ADDR5_SWIZZLE_MASK_MASK`, `DISABLE_RAM_READ_SUPPRESION_ON_FWD`, and `RSVR`/`RSV` fields. These should not be "corrected" without regenerating all related headers and consumers.
- Related ASIC generations reuse register names with different layouts. For example, `DB_DEBUG3__SLOW_PREZ_TO_A2M_OMASK_RATE` differs between older GFX 6 and this GFX 8 header. Cross-generation code must not assume one header's bit positions apply to another.
- The chunk includes many debug and reserved fields. Setting them outside documented initialization sequences can change hardware scheduling, cache, compression, or synchronization behavior.
- Full-width masks such as `0xffffffff` can produce signed/unsigned warning or formatting differences in some contexts, depending on helper macro types. Existing AMDGPU code usually treats these as unsigned register values.
- Some fields affect cache coherency and synchronization (`CP_COHER_CNTL`, DB/CB compression and sync controls). Incorrect combinations can cause rendering corruption, stale cache data, hangs, or unreliable performance counters.
- This chunk ends at line 4699 in the middle of the `DB_DEBUG3` register definition. Any report or automated consumer that treats chunk-local data as complete will miss the matching shift for the last visible mask.

## Unresolved Cross-Chunk References

- The include guard closes after line 4699; the end of the header is in a later chunk.
- `DB_DEBUG3__SLOW_PREZ_TO_A2M_OMASK_RATE_MASK` is visible at line 4699, but its paired `DB_DEBUG3__SLOW_PREZ_TO_A2M_OMASK_RATE__SHIFT` is on line 4700, outside this chunk.
- Additional `DB_DEBUG3` fields continue after line 4699, including more forwarding, write-combine, EQAA, and stall-control bits.
- The DB register family continues substantially after this chunk; later chunks are needed for the rest of DB debug/control/performance state and all later graphics blocks.
- The corresponding register offset header, helper macro definitions, and consumer code are outside this chunk and are required to map these bitfields to actual MMIO addresses and behavior.


### chunk_0df4d048ad87_0002 lines 4700-9311

# Chunk Research: chunk_0df4d048ad87_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_sh_mask.h`
Line range: 4700-9311

## Scope

This chunk is a generated AMD GFX 8.0 register shift/mask header slice. It contains 4,612 preprocessor `#define` constants: 2,306 `_MASK` macros and 2,306 `__SHIFT` macros. There are no C functions, structs, enums, declarations with storage, or executable statements in this range.

The range starts inside the `DB_DEBUG3` register-field definitions: line 4700 is the `SLOW_PREZ_TO_A2M_OMASK_RATE` shift, while the matching mask is immediately before the chunk at line 4699. The chunk then covers depth-buffer, render-backend, graphics-backend, RAS signature, GRBM, PA/SC/SU/CL, setup/clipper, compute, CSPRIV, and a large RLC block. It ends inside the RLC SPM performance-monitor sample-delay series: line 9311 defines only the `RLC_SPM_IA_PERFMON_SAMPLE_DELAY__PERFMON_SAMPLE_DELAY_MASK`, with its shift and reserved field definitions in the next chunk.

## APIs And Data Defined

- The public surface is preprocessor metadata named like `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`.
- `_MASK` constants provide already-positioned bit masks; `__SHIFT` constants provide the least-significant bit index used to encode or extract a field.
- This file supplies field positions and masks, not register offsets. Consumers must pair it with the matching GFX 8.0 offset/header tables that define register addresses and register-list macros.
- `DB_*` definitions cover depth-buffer debug, credit, watermark, subtile, free-cacheline, FIFO-depth, clock-gating, Z-pass/occlusion count, ring-control, and read-debug registers.
- `CC_*`, `GC_USER_*`, and `GB_*` definitions cover render-backend redundancy/backend disable, graphics-backend address configuration, backend mapping, GPU ID, RB daisy-chain mapping, EDC mode, 32 `GB_TILE_MODE*` entries, and 16 `GB_MACROTILE_MODE*` entries.
- `RAS_*` definitions expose signature-control, signature-mask, and per-block signature registers for BCI, CB, DB, IA, PA, SC, SPI, SQ, SX, TA, TD, and VGT.
- `GRBM_*` definitions cover graphics register-bus manager control/status, soft reset, debug, power, clock gating, traps, scratch registers, CAM data/index, read/write error, and global plus per-SE performance counters.
- `PA_CL_*`, `PA_SU_*`, and `PA_SC_*` definitions cover primitive assembly/clipper/scan-converter state: clip controls, viewport scales/offsets, user clip planes, scissor rectangles, AA sample locations/masks, centroid priorities, raster config, line/stipple state, polygon offset, trap-screen state, perf counters, FIFO sizing, and debug/enhance controls.
- `CLIPPER_DEBUG_REG*`, `SETUP_DEBUG_REG*`, `SXIFCCG_DEBUG_REG*`, `CGTT_*`, `GPU_BIST_CONTROL`, `DEBUG_INDEX`, `DEBUG_DATA`, and `SMU_RLC_RESPONSE` provide miscellaneous debug, setup, clock-gating, BIST, and response field metadata.
- `COMPUTE_*` definitions cover compute dispatch state: program/TBA/TMA addresses, resource registers, dispatch dimensions and start/restart coordinates, thread-group IDs, user data 0-15, VMID, static thread management, scratch/tmprings, relaunch, perf/pipeline stats, and wave restore controls.
- `CSPRIV_*` definitions cover private thread-trace connection/event/thread-group fields.
- `RLC_*` definitions cover run-list/controller state: control/status/debug, safe mode, GPM thread control and microcode access, VMID mapping, power-gating and clock-gating controls, load-balancing CU masks, memory sleep, SMU/CP messaging, SERDES controls/status, scratch/log/general registers, SRM commands/status/indexed data, CSIB, SPM perfmon ring setup, and the start of SPM sample-delay fields.

## Control Flow

There is no runtime control flow in this chunk. All lines are object-like preprocessor constants.

The constants influence runtime behavior indirectly:

1. AMDGPU GFX 8.0 code includes this generated header with the corresponding offset header.
2. Register-list and field-list macros elsewhere bind a register address to the mask/shift constants defined here.
3. Runtime register helpers compose, update, or extract MMIO register fields by applying the appropriate mask and shift.
4. Hardware side effects occur only when consuming driver code reads or writes the corresponding registers.

Because this chunk is data-only, branch behavior, ordering constraints, waits, polling loops, and error handling live in the consuming driver code, not in this header range.

## State And Data Effects

- The header itself has no mutable software state and performs no hardware access.
- Consuming code uses these constants to mutate or inspect GPU hardware state in DB, CB/RB, GB, GRBM, PA, SC, SU, compute, CSPRIV, and RLC blocks.
- Many macros describe enable/reset/status/clear fields. Examples include DB process reset/debug controls, GRBM soft reset/status/error fields, PA/SC/SU debug and perf-counter controls, compute dispatch initiator/resource fields, RLC safe-mode and GPM/SRM command bits, and SPM interrupt/status/perfmon controls.
- Address/data fields are represented as full-width masks in many places, such as debug data, performance counter lows/highs, scratch registers, program addresses, user data registers, RLC log/control data, and SRM indexed data.
- Repeated indexed blocks are prominent. Tile modes `GB_TILE_MODE0-31`, macrotile modes `GB_MACROTILE_MODE0-15`, viewport/scissor state for slots 0-15, user data 0-15, clip/debug register series, per-SE GRBM counters/status, and RLC SRM index-control entries all depend on consumer code selecting the matching instance.
- The line range includes several status-style registers and hardware command fields whose semantics cannot be inferred from masks alone. Correct use depends on reset values, write-one-to-clear rules, legal encodings, and sequencing documented outside this chunk.

## Dependencies

- The include guard and file-level boilerplate are outside this slice; this chunk depends on the surrounding `GFX_8_0_SH_MASK_H` header context.
- The matching generated register-offset definitions are required to turn these field constants into MMIO accesses. This chunk only names fields and bit positions.
- Consumers are AMDGPU GFX 8.0 register programming paths under `sources/linux/drivers/gpu/drm/amd/`, especially code that builds register tables or uses generated `*_MASK`/`__SHIFT` names with `REG_SET`, `REG_GET`, `WREG32`, `RREG32`, or equivalent AMD register helpers.
- Numeric field meanings depend on the AMD ASIC register database/specification used to generate `asic_reg/gca/gfx_8_0_sh_mask.h`; enumerated legal values are not present here.
- The compute, GRBM, PA/SC/SU, DB, GB, and RLC blocks interact through hardware state. This header does not encode those runtime dependencies, but consumers must coordinate them when programming dispatch, graphics pipeline setup, power management, performance monitoring, and debug flows.

## Risks And Invariants

- Numeric fidelity is the central invariant. A wrong mask or shift silently compiles but can update the wrong hardware bits.
- Every complete field should have a matching `_MASK` and `__SHIFT` pair. The chunk has balanced totals, but the requested boundaries intentionally split two fields across chunks: `DB_DEBUG3__SLOW_PREZ_TO_A2M_OMASK_RATE` at the start and `RLC_SPM_IA_PERFMON_SAMPLE_DELAY` at the end.
- Repeated register families are vulnerable to generation drift or accidental instance mismatch. Examples include `GB_TILE_MODE*`, `GB_MACROTILE_MODE*`, viewport/scissor slots, clipper/setup debug registers, GRBM per-SE counters, compute user data, and RLC SRM indexed address/data entries.
- Reserved and unused fields are explicitly defined in many registers. Consumers should preserve reserved bits unless the hardware specification requires a specific write value.
- Full-width masks such as `0xffffffff` are expected for data, address, debug, signature, counter, and scratch fields. They should not be treated as suspicious without register semantics.
- Several fields have names implying reset, force, abort, command, safe-mode, interrupt, or clock/power gating behavior. Incorrect writes can affect GPU liveness, power state, debug capture, dispatch execution, or performance-monitor collection.
- Because this is generated hardware ABI metadata, manual edits are high risk unless regenerated from the same ASIC source data and checked against the matching offset header and driver consumers.

## Unresolved Cross-Chunk References

- Lines before 4700 contain the beginning of the file and the earlier part of `DB_DEBUG3`, including the matching mask for the first visible shift at line 4700.
- Lines after 9311 contain the rest of `RLC_SPM_IA_PERFMON_SAMPLE_DELAY`, additional SPM sample-delay registers such as SC/TCC/TCA/TCP, later GFX 8.0 field families, and the closing include guard.
- This chunk cannot verify matching register-address macros because those live in the corresponding offset headers outside the requested range.
- This chunk cannot verify runtime register access patterns, sequencing, reset values, write-one-to-clear behavior, or legal field encodings; those are defined by driver consumers and AMD ASIC documentation outside the slice.
- The generator inputs that establish authoritative field names, masks, and shifts are not present in this repository slice.


### chunk_e089f7cd235c_0003 lines 9312-13973

# Chunk Research: chunk_e089f7cd235c_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_sh_mask.h`
Line range: 9312-13973

## Scope

This chunk is a large middle slice of the generated-style GFX 8.0 shader/register mask header. It contains only C preprocessor `#define` constants that describe register bit masks and bit shifts. There are no functions, structs, enums, inline helpers, includes, conditionals, or executable statements in the requested range.

The chunk starts inside the `RLC_SPM_IA_PERFMON_SAMPLE_DELAY` field group and ends inside the `SQ_THREAD_TRACE_MASK` field group. It covers register-field definitions for RLC streaming/perfmon and virtualization controls, SPI pixel/shader input and shader-program state, CGTS/CGTT clock gating/test controls, SQ/SQC shader queue configuration and counters, and the start of SQ thread-trace control.

## APIs And Exports

The API surface is the set of exported preprocessor macros. Each register field is represented by a pair of macros:

- `<REGISTER>__<FIELD>_MASK`, a hexadecimal bit mask.
- `<REGISTER>__<FIELD>__SHIFT`, the corresponding low-bit shift.

Major macro families visible in this chunk:

- `RLC_SPM_*`: streaming performance monitor sample-delay fields for IA, SC, TCC, TCA, TCP, TA, TD, VGT, SPI, SQG, SX, DBR/CBR instances, plus global mux select, ring read pointer, and segment threshold fields.
- `RLC_GPU_IOV_*` and `RLC_GPM_VMID_THREAD2`: SR-IOV/virtualization control and status fields for VF enablement, command/config registers, active function IDs, time quanta for PF and VF0-VF15, microcode and scratch windows, F32 control/reset, SDMA preempt/save/restore status, SMU/RLC responses, reset requests, interrupt disable/force, busy status, scheduler data, and scheduler interrupt bits.
- `SPI_PS_INPUT_CNTL_0` through `SPI_PS_INPUT_CNTL_31`: repeated pixel-shader input control fields, including attribute offsets, default values, flat shading, cylindrical wrap, point-sprite texture selection, duplication, FP16 interpolation, secondary-attribute defaults, and attribute-valid bits. Entries 0-20 expose the fuller field set; entries 21-31 omit some trailing attribute-1 validity fields.
- `SPI_*` graphics/shader controls: VS output count, PS input enable/address masks, interpolation and barycentric controls, temporary-ring sizing, shader export formats, arbiter priorities/cycles, debug/trap control, reset/debug controls, compute queue reset, resource reservation masks/enables for CU0-CU15, compute wavefront context save, PS wave ID limit, phase/start/config/debug controls, debug-read/status registers, and SPI perfcounter select/count/bin fields.
- `CGTS_*` and `CGTT_*`: clock-gating/test and clock-throttle controls for SM, TCC, CU0-CU15 subblocks, SPI, PC, BCI, SQ, and SQG. The CU groups repeat SP0, LDS/SQ, TA/SQC or TA, SP1, and TD/TCP control register field layouts.
- `SPI_WF_LIFETIME_*`, `SPI_SLAVE_DEBUG_BUSY`, `SPI_LB_*`, `SPI_GDS_CREDITS`, `SPI_SX_*`, and `SPI_CSQ_*`: wavefront lifetime limits/status, debug busy flags, load-balancer data, GDS credits, SX export/scoreboard buffer sizing, and CSQ active wavefront status/counts.
- `SPI_SHADER_*`: trap-screen, trap-base, trap-memory, program-address, program-resource, late-allocation, and user-data fields for PS, VS, GS, ES, HS, and LS shader stages. These define resource bits such as VGPR/SGPR counts, priority, float mode, privilege, DX10 clamp, debug/IEEE mode, scratch enable, user SGPR count, trap present, exception enables, LDS size, stream-out enables, wave limits, CU masks, group FIFO depth, and per-stage user data.
- `SQ_*`, `SQC_*`, `CC_GC_*`, `GC_USER_*`, `CC_SQC_*`, and `USER_SQC_*`: shader queue and shader cache configuration fields, random wave priority, register credits, FIFO sizes, DSM controls, shader-rate configuration, interrupt controls, SQC bank-disable controls, SQ perfcounter control/mask/count/select fields, SQ clock controls, ALU/TEX/LDS forced-CU masks, power throttle parameters, SQ time registers, and the beginning of SQ thread-trace base/size/mask fields.

Because these are preprocessor definitions, consumers get them by including this header. There is no C symbol linkage.

## Control Flow

There is no direct runtime control flow in this chunk. The only "flow" is declarative ordering:

1. Continue the RLC SPM performance-monitor sample-delay definitions from the previous chunk.
2. Define RLC GPU IOV virtualization/scheduler bitfields.
3. Switch into SPI pixel input, shader interpolation, shader debug, resource reservation, performance counter, lifetime, and shader-program register fields.
4. Emit repeated CGTS CU0-CU15 and CGTT clock-control field layouts.
5. Define SQ/SQC configuration and counter fields.
6. Enter SQ thread-trace fields and stop before the final shift macro for the visible `SQ_STALL_EN` field.

Runtime driver control flow outside this header will typically combine `_MASK` and `__SHIFT` macros to construct or decode MMIO register values. This chunk does not show those reads/writes, ordering requirements, locking, polling loops, or hardware sequencing.

## State And Data Model

The represented state is hardware register bit layout for the AMD GFX 8.0 graphics/shader block, not software-owned mutable state.

- Most macros describe 32-bit register fields. Full-width data/register fields use `0xffffffff` masks and shift `0x0`.
- Reserved fields are explicitly represented in several RLC and SPI/SQ control registers, documenting bits callers should avoid changing or should preserve through read-modify-write operations.
- Repeated indexed register families encode positional hardware structure: 32 pixel-shader input controls, 16 CU resource-reservation masks and enables, 16 CU CGTS control groups, multiple SPI and SQ performance counters, and per-stage shader resource/user-data banks.
- Stage-specific shader resource registers share a common pattern but are not identical. PS, VS, GS, ES, HS, and LS differ in fields such as VGPR component count, CU group enable/disable, stream-out enables, LDS size, wave-limit placement, and group FIFO depth.
- The perfcounter families split setup state from sampled/readback state: select/control/bin/mask registers configure event capture, while LO/HI counter registers expose accumulated values.
- The RLC GPU IOV block models virtualization scheduler state, including command execution/status, active PF/VF function identity, per-VF time quanta, VF reset requests, SDMA save/restore status, interrupt masks/forcing, and busy state.

The chunk itself mutates no state. State changes occur only when downstream driver code uses these macros while writing MMIO or indexed registers.

## Dependencies

This chunk depends on the surrounding header context for:

- The file-level include guard `GFX_8_0_SH_MASK_H`, opened before the chunk and closed after it.
- The generated naming convention shared by the rest of `gfx_8_0_sh_mask.h`.
- Matching register offset/address definitions in nearby AMDGPU generated headers, especially files that map register names to MMIO or indexed addresses. This chunk defines only field masks and shifts, not register addresses.
- Consumers in AMDGPU GFX 8.0 initialization, ring setup, shader setup, power/clock-gating, virtualization, debugging, and performance-monitoring code that include this header and refer to exact macro names.
- Hardware documentation or generator inputs that define the authoritative bit positions. No generator metadata or semantic comments are visible in this range.

There are no local include directives or type dependencies in the chunk.

## Risks And Invariants

- Boundary integrity is important. Line 9312 is the `__SHIFT` half of a field whose `_MASK` macro is on line 9311, outside this chunk. Line 13973 is the `_MASK` half of `SQ_THREAD_TRACE_MASK__SQ_STALL_EN`; its `__SHIFT` macro is on line 13974, outside this chunk.
- Field pairs must remain synchronized. Changing a mask without the matching shift, or vice versa, can silently corrupt register packing/unpacking.
- The repeated families are vulnerable to one-off generator or manual-edit drift. SPI PS input controls, CU reservation/enables, CGTS CU groups, shader-stage resource registers, and SQ perfcounter selects look similar but contain intentional per-index or per-stage differences.
- Reserved-bit masks are a hardware contract. Downstream writers should preserve or program only documented fields; treating reserved masks as usable bits can create undefined hardware behavior.
- Full-width fields such as data, response, address, counter, and user-data macros all use shift zero. A bulk formatter or validator that assumes every register has narrow subfields could misclassify these as missing layout detail.
- Some macro names contain repeated `MASK` tokens by design, for example `SQ_THREAD_TRACE_MASK__VM_ID_MASK_MASK`; tools that parse names by simple suffix stripping need to handle field names that themselves end in `MASK`.
- This file is likely generated from ASIC register specifications. Manual changes to masks or shifts may compile cleanly while breaking GPU initialization, shader dispatch, profiling, virtualization, or debug/trace behavior at runtime.

## Unresolved Cross-Chunk References

- The `RLC_SPM_IA_PERFMON_SAMPLE_DELAY__PERFMON_SAMPLE_DELAY_MASK` macro immediately preceding this chunk is needed to complete the first visible field pair.
- The `SQ_THREAD_TRACE_MASK__SQ_STALL_EN__SHIFT` macro immediately following this chunk is needed to complete the final visible field pair.
- Earlier chunks contain the header license, include guard opening, and many preceding register groups; later chunks contain the rest of SQ thread-trace fields and the include guard close.
- Register address macros and reset/default-value macros are outside this file range, so this chunk alone cannot identify the MMIO addresses, indexed access paths, reset values, or initialization order for these fields.
- Driver consumers that perform the actual register reads/writes are outside this chunk. The report can identify bitfield APIs but not the call sites, lock requirements, hardware sequencing, or runtime error handling that surround their use.
- The generator or hardware spec source for these field definitions is not visible here, so intentional differences among repeated SPI, CGTS, SQC, and SQ families must be verified against adjacent chunks or generated-source metadata during any broader audit.


### chunk_defb6a0e9dc3_0004 lines 13974-19167

# Chunk Research: chunk_defb6a0e9dc3_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_sh_mask.h`
Line range: 13974-19167

## Scope

This chunk is a middle slice of the generated AMD GFX 8.0 GCA register shift/mask header. It contains 5,194 preprocessor `#define` lines: 2,597 `_MASK` macros and 2,597 matching `__SHIFT` macros. There are no C functions, structs, enums, declarations, branches, or executable statements in this range.

The range starts inside the `SQ_THREAD_TRACE_MASK` register-field definitions, at the `SQ_STALL_EN` shift after earlier fields for thread-trace size and mask selection. It ends inside `VGT_DEBUG_REG1`, after the `gog_out_prim_valid` mask/shift pair and before the next chunk's remaining VGT debug fields. This means both chunk boundaries split larger generated register families.

## APIs And Data Defined

- The public API is a large set of generated preprocessor constants named like `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`.
- `_MASK` values are pre-positioned bit masks for a field inside a 32-bit GFX register or packed hardware word.
- `__SHIFT` values are the least-significant bit positions used by helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, and `WREG32_FIELD`.
- The constants are not register offsets. For this GFX 8.0 family, the matching register-address header present in the repo is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_d.h`.
- The first major visible block is `SQ_*`: shader queue thread tracing, user data, token/perf masks, load-balancer counters, EDC counters, buffer/image resource descriptor words, sampler descriptor words, flat scratch/M0/indexed access, wave debug/status/register-allocation fields, shader memory config, thread-trace output-token layouts, SQ interrupt words, and packed instruction encodings (`SOP*`, `VOP*`, `MUBUF`, `MTBUF`, `MIMG`, `SMEM`, `DS`, `FLAT`, `VINTRP`).
- The `CGTT_*`, `SX_*`, `TCC_*`, `TCA_*`, `TCI_*`, `TD_*`, `TA_*`, and `TCP_*` groups define clock-gating, debug, cache, texture, data-path, address-hashing, policy, watchpoint, EDC, status, and performance-counter fields for shader export, texture/cache, and texture-data blocks.
- The `TC_CFG_*` policy registers define dense 2-bit policies for L1/L2 load, store, and atomic behavior. These appear as repeated `POLICY_0` through `POLICY_31` or `POLICY_15` field sets.
- The `GDS_*` groups define global data share status, protection-fault, EDC, debug, direct read/write, atomic, GWS resource, ordered-append, per-VMID base/size/mask, reset, context-switch, and performance-counter fields.
- The `VGT_*`, `IA_*`, and `WD_*` groups define input-assembler, vertex grouper/tessellator, workload distributor, draw/DMA initiator, primitive, tessellation, streamout, shader-stage, geometry-shader, debug, clock-gating, and busy/status fields.
- The final visible debug groups, especially `WD_DEBUG_REG*`, `IA_DEBUG_REG*`, and `VGT_DEBUG_REG0/1`, expose internal ready/valid, FIFO, busy, pipe, SE routing, DMA, draw, tessellation, primitive grouping, and clock-valid signals.

## Control Flow

This chunk has no local runtime control flow. It influences driver behavior indirectly:

1. AMDGPU, KFD, and PowerPlay source files include `gca/gfx_8_0_sh_mask.h` together with generated register-address definitions.
2. Driver code calls field helpers such as `REG_SET_FIELD(value, REG, FIELD, x)`, `REG_GET_FIELD(value, REG, FIELD)`, and `WREG32_FIELD(REG, FIELD, x)`.
3. Those helpers token-paste the visible `REG__FIELD_MASK` and `REG__FIELD__SHIFT` constants to compose write values or extract read values.
4. MMIO helpers then write or read the corresponding GFX 8.0 hardware registers.

Concrete consumers visible in this repo include `amdgpu/gfx_v8_0.c`, `amdgpu/amdgpu_amdkfd_gfx_v8.c`, KFD VI queue/MQD managers, VI platform code, SDMA/VCE files that share the generated header set, and SMU/PowerPlay GFX8 code.

## State And Data Effects

- The header itself has no mutable software state and performs no hardware access.
- Consumers use these constants to mutate or inspect GPU hardware state: SQ thread trace buffers and interrupts, shader memory modes, descriptor interpretation, cache policy, texture/cache invalidation, watchpoints, clock gating, EDC accounting, GDS/GWS resources, draw and DMA initiation, streamout buffers, tessellation rings, shader-stage enablement, and low-level VGT/IA/WD debug state.
- Several field families are read-only status surfaces: busy bits, FIFO empty/full flags, ready/valid handshakes, EDC counters, protection-fault latches, wave status, and debug-register internals.
- Other fields are control surfaces: reset bits, enable bits, cache invalidate controls, policy selectors, address/base/size fields, clock-gating overrides, shader-stage controls, draw/DMA initiator fields, and queue/wave commands such as `SQ_CMD`.
- The packed instruction encoding macros are data-layout metadata, not MMIO fields. They allow code or debug tooling to decode or build AMD GCN instruction words consistently with the hardware ISA.
- Repeated structures are common. Examples include per-counter selector/lo/hi registers, per-VMID GDS windows, GWS resource reset bits 0-63, streamout buffer 0-3 fields, and debug pipeline signals across multiple IA/WD/VGT debug registers.

## Dependencies

- Direct dependency: the C preprocessor. Every item is consumed by macro token pasting and constant folding.
- Register-address dependency: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_d.h` supplies the `mm...` register offsets for the same GFX 8.0 register names.
- Consumer helpers: AMDGPU/KFD register helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32_FIELD`, `RREG32`, and `WREG32`.
- Runtime users visible in this repository include:
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v8_0.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v8.c`
  - `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_vi.c`
  - `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_vi.c`
  - `sources/linux/drivers/gpu/drm/amd/pm/powerplay/smumgr/smu8_smumgr.c`
  - `sources/linux/drivers/gpu/drm/amd/pm/powerplay/inc/smu7_common.h`
- Cross-ASIC generated headers such as `gfx_8_1_sh_mask.h` and later `gc_9_0_sh_mask.h` carry similar field families. They are useful for comparison but not authoritative for this GFX 8.0 header.
- The authoritative source for field encodings, reset values, legal values, and side effects is outside this chunk, likely AMD's generated ASIC register database and hardware specification.

## Risks And Invariants

- Numeric fidelity is the core invariant. A wrong shift or mask can silently read or write the wrong hardware bits while still compiling.
- Each `_MASK` macro must stay paired with the same field's `__SHIFT` macro. This chunk is internally pair-balanced, but the start and end boundaries split larger register groups.
- Full-width masks such as `0xffffffff` and high-bit masks such as `0x80000000` are expected for payload, address, data, status, and reset fields. Width alone is not suspicious.
- Many fields are control/status bits with hardware side effects: cache invalidation, reset, interrupt, EDC, protection-fault, GDS/GWS resource, clock-gating, debug, and command fields. A one-bit drift can cause hangs, lost interrupts, stale cache state, incorrect fault attribution, or context-switch corruption.
- Dense repeated fields are easy to regenerate or review incorrectly. The `TC_CFG_*_POLICY_*`, `GDS_GWS_RESET*`, and per-VMID GDS/GWS/OA groups require exact sequential bit layout.
- Some names contain doubled semantic suffixes, for example `MASK_MASK`, because the hardware field itself is named `MASK`. Consumers depend on exact token names and should not normalize them.
- Debug register fields expose internal pipeline signals and may change across ASIC revisions. Reusing GFX 8.0 field positions for GFX 8.1/GC 9.0 without the matching header would be unsafe even when names look similar.
- Because this is generated hardware ABI metadata, manual edits should be treated as high risk unless they are regenerated and checked against the matching address header and ASIC source data.

## Unresolved Cross-Chunk References

- Lines before 13974 contain the beginning of the `SQ_THREAD_TRACE_*` block, including `SQ_THREAD_TRACE_SIZE` and earlier `SQ_THREAD_TRACE_MASK` field definitions needed for a complete thread-trace summary.
- Lines after 19167 continue from `VGT_DEBUG_REG1`; this chunk cannot describe the rest of the VGT debug register family or later generated definitions.
- This chunk does not include the file prologue, include guard, license, or generator metadata, so the complete generation context is outside the requested range.
- The matching register offsets and any special register aliases are in `gfx_8_0_d.h`, not in this chunk.
- Runtime semantics of legal field values require consumer code and hardware documentation. The chunk shows bit layout, not value enumerations, reset defaults, privilege rules, write-one-to-clear behavior, or sequencing constraints.
- Complete per-file analysis should merge this report with adjacent chunk reports to verify that every register family has all mask/shift pairs and that no line-boundary split loses a field.


### chunk_c11b71415112_0005 lines 19168-20836

# Chunk Research: chunk_c11b71415112_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_sh_mask.h`
Line range: 19168-20836

## Scope

This chunk is the final slice of the generated GFX 8.0 graphics-core register mask/shift header. It starts at the last shift macro for `VGT_DEBUG_REG1`, covers the remaining visible VGT debug register fields, VGT/IA/WD performance counter field definitions, DIDT indirect/control/weight/stall/tuning masks, and ends with the file's include-guard close.

The content is data-only C preprocessor material. It contains no structs, enums, functions, inline helpers, or executable statements. The chunk defines 1,647 `#define` lines, almost all in paired `*_MASK` and `*__SHIFT` form.

## APIs And Data Defined

- The public API surface is macro constants named like `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`.
- `*_MASK` macros identify the bit mask for a field inside a 32-bit register value.
- `*__SHIFT` macros identify the right-shift count needed to extract or encode that field.
- Line 19168 is a cross-chunk continuation: it defines only `VGT_DEBUG_REG1__out_prim_read__SHIFT`; the matching mask is immediately before the requested range.
- Lines 19169-20340 define VGT debug and VGT performance-counter field macros:
  - `VGT_DEBUG_REG2` through `VGT_DEBUG_REG36`, with gaps such as no visible `VGT_DEBUG_REG30` or `VGT_DEBUG_REG35` in this chunk.
  - Hull/domain/tessellation debug state such as HS/LS FIFO busy/full/empty flags, patch and wave counts, GS/ES/VS table and ring-buffer state, GOG/RCM/TM/CM/FRMT state, primitive/index/vertex valid flags, tessellation ring and pipe handshakes, and PA/SPI ready-to-receive signals.
  - `VGT_PERFCOUNTER_SEID_MASK`, `VGT_PERFCOUNTER[0-3]_SELECT`, `VGT_PERFCOUNTER[0-1]_SELECT1`, and `VGT_PERFCOUNTER[0-3]_{LO,HI}`.
- Lines 20403-20480 define IA and WD performance-counter field macros:
  - `IA_PERFCOUNTER0_SELECT` has wider multi-event fields similar to VGT counter 0, while IA counters 1-3 and all WD counters use simpler `PERF_SEL` plus `PERF_MODE` fields.
  - `*_LO` and `*_HI` macros expose full 32-bit low/high counter words with mask `0xffffffff` and shift `0`.
- Lines 20481-20834 define DIDT fields:
  - `DIDT_IND_INDEX` and `DIDT_IND_DATA` full-register fields for indirect DIDT access.
  - Repeated DIDT block families for `SQ`, `DB`, `TD`, `TCP`, and `DBR`: `CTRL0`, `CTRL1`, `CTRL2`, `CTRL_OCP`, and `WEIGHT0_3`/`WEIGHT4_7`/`WEIGHT8_11`.
  - Stall and tuning controls for `SQ`, `TD`, and `TCP`, including stall enable, split stall-delay fields, high-power thresholds, tuning enable, split max-power-delta fields, and added max-stalls-allowed fields on `DIDT_*_CTRL0`.
- Line 20836 closes `#ifndef GFX_8_0_SH_MASK_H`; the matching guard open and earlier register families are outside this chunk.

## Control Flow

There is no runtime control flow in the chunk itself. Control flow is indirect through consumers that include this header and use the macros while programming, reading, or decoding MMIO/config registers.

Typical consuming patterns are:

1. A GFX 8.0 source file includes `gca/gfx_8_0_sh_mask.h` together with generated address definitions from `gca/gfx_8_0_d.h`.
2. Driver code reads a register or prepares a register write.
3. A field value is encoded as `(value << FIELD__SHIFT) & FIELD_MASK`, or decoded as `(reg & FIELD_MASK) >> FIELD__SHIFT`.
4. Power-management or profiling/debug code uses the resulting register values to configure DIDT throttling/power tuning, select performance counter events, or inspect hardware debug state.

The visible chunk therefore affects runtime behavior only through correctness of bit positions. A wrong mask or shift can make downstream code set or inspect the wrong hardware field while still compiling cleanly.

## State And Data Effects

- The chunk has no mutable program state and performs no reads or writes.
- Its constants describe hardware register layout for GFX 8.0 blocks.
- VGT debug macros are mostly observational: consumers can decode busy, FIFO, ring, table, event, primitive, vertex, tessellation, and handshake state from debug registers.
- VGT/IA/WD performance counter macros affect profiling state by selecting counter events/modes and reading 64-bit counter values split across low/high 32-bit registers.
- DIDT macros affect power-management state. Consumers use them to program dynamic inductive/droop throttling limits, control enable/reset/clock behavior, power bounds, over-current protection power, weights, stall delays, high-power thresholds, tuning controls, and max-stalls-allowed fields.
- Reserved or unused fields such as `SPARE*` and `UNUSED_*` are still part of the published macro surface; consumers may preserve or explicitly write them in table-driven register programming.

## Dependencies

- The sibling address header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_8_0_d.h` provides register addresses such as `ixDIDT_SQ_STALL_CTRL`; this chunk provides field masks and shifts for those registers.
- GFX 8.0 consumers include this header from files such as `sources/linux/drivers/gpu/drm/amd/amdgpu/vi.c`, `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_vi.c`, `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_vi.c`, `sources/linux/drivers/gpu/drm/amd/pm/powerplay/inc/smu7_common.h`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/smumgr/smu8_smumgr.c`.
- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu7_powertune.c` directly uses DIDT stall-control macros from this chunk in table-driven PowerTune configuration entries.
- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_powertune.c` uses macro names that overlap with the later DIDT stall/max-stall definitions visible here; the exact include path and ASIC target need cross-file confirmation before treating that as a GFX 8.0 consumer.
- Register access depends on AMDGPU/PowerPlay helpers for MMIO/config/indirect register reads and writes. Those helpers are outside this header.
- Closely related generated headers `gfx_7_2_sh_mask.h` and `gfx_8_1_sh_mask.h` contain similar VGT/DIDT macro families; this file must still be treated as the GFX 8.0 contract.

## Risks And Invariants

- Mask and shift values must exactly match the ASIC register specification. These constants are hardware ABI data; small numeric changes can silently misprogram hardware.
- Paired field definitions are an invariant: each field generally needs both a `*_MASK` and a `*__SHIFT`. The requested range intentionally violates this at the start because it begins with only the shift for `VGT_DEBUG_REG1__out_prim_read`.
- Token-pasting and table-driven consumers require exact macro spelling. Renaming a field or changing prefix/suffix structure is a compile-time API break even if the numeric value is unchanged.
- Repeated register families are not interchangeable. VGT, IA, and WD performance counters share shapes but have different field widths for some selectors; blindly copying masks between families can change valid event ranges.
- Repeated DIDT blocks are structurally similar across `SQ`, `DB`, `TD`, `TCP`, and `DBR`, but the chunk only includes stall/tuning/max-stall extensions for `SQ`, `TD`, and `TCP`. A generator or manual edit must not assume every DIDT block has every extension.
- Split fields such as `DIDT_STALL_DELAY_HI/LO`, `MAX_POWER_DELTA_HI/LO`, and `DIDT_MAX_STALLS_ALLOWED_HI/LO` require consumers to compose values consistently across non-contiguous bit ranges.
- Some masks use an `L` suffix while others do not. Formatting or regeneration should preserve literal values and avoid introducing signedness or width surprises in 32-bit build contexts.
- The include guard closes in this chunk. Removing or moving the final `#endif` would affect the whole header, not just the local definitions.

## Unresolved Cross-Chunk References

- The opening license, include guard, and all earlier register-mask families are before this range.
- The matching mask for `VGT_DEBUG_REG1__out_prim_read__SHIFT` is before line 19168.
- Address macros for the registers named here are outside this chunk in `gfx_8_0_d.h`.
- Enumeration values for fields such as performance-counter event selectors, counter modes, DIDT mode values, and tessellation/primitive states are outside this chunk, likely in generated enum headers or hardware documentation.
- The runtime code paths that read VGT debug registers, program performance counters, and apply DIDT/PowerTune tables are outside the requested source range.
- The generator or source database for this generated header is not visible here, so gaps such as missing VGT debug register numbers and block-specific DIDT extensions cannot be justified from this chunk alone.

