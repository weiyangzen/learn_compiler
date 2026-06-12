# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_4ad79d0e95c2_0001: lines 1-2406
- chunk_5eab88da3ae1_0002: lines 2407-4822
- chunk_00690b7247de_0003: lines 4823-7172
- chunk_1d5c3402b5ab_0004: lines 7173-9637
- chunk_5ccad098c6ab_0005: lines 9638-12153
- chunk_bcd4d2769d4f_0006: lines 12154-14611
- chunk_fa1fae8f7927_0007: lines 14612-17192
- chunk_8bd7ce01ee48_0008: lines 17193-19595
- chunk_6360141dc4d1_0009: lines 19596-22313
- chunk_1595fa0e44c0_0010: lines 22314-24761
- chunk_3e2be57d1ea5_0011: lines 24762-27140
- chunk_791546032f29_0012: lines 27141-29649
- chunk_98e05e24bc67_0013: lines 29650-31186

## Synthesized Findings

### chunk_4ad79d0e95c2_0001 lines 1-2406

# Chunk Research: chunk_4ad79d0e95c2_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`
Line range: 1-2406

## Scope

This chunk is the opening slice of the generated AMD GC 9.2.1 shift/mask header. It contains the AMD MIT-style license, opens the `_gc_9_2_1_SH_MASK_HEADER` include guard, and defines bitfield constants for early graphics-core register address blocks.

The range is declarative preprocessor data only. There are no functions, structs, enums, variables, executable statements, branches, loops, or inline helpers. Lines 1-2406 contain 2,175 `#define` directives: one include-guard definition, 1,093 `__SHIFT` macros, and 1,081 `_MASK` macros. The shift/mask count is intentionally unbalanced because the chunk ends in the middle of `SQC_DSM_CNTL2B`, before its remaining mask definitions.

Visible address blocks are:

- `gc_grbmdec` from line 25: GRBM control, global and per-shader-engine status, soft reset, read/write/IOV/RSMU error reporting, trap windows, power controls, UTCL2 invalidation ranges, fence ranges, `GRBM_GFX_CNTL`, and scratch registers.
- `gc_cpdec` from line 463: command processor CPC/CPF/CP status, busy and stalled-state diagnostics, MEC/ME control, scratch/index/data registers, header dumps, counters, ring read pointers, queue thresholds, queue availability, command index/data, ROQ/STQ/MEQ state, and CE queue state.
- `gc_padec` from line 1197: VGT/IA/WD/PA control and status, primitive and shader-array configuration, VGT DMA controls, cache invalidation, UTCL1 controls/status, PA CL/SU/SC controls, binner event mapping, binner performance thresholds, FIFO sizing, PA enhancement/chicken controls, DSM, and tile steering.
- `gc_sqdec` from line 1932: SQ/SQC/LDS configuration, random wave priority, SQ credits/FIFO sizing, DSM/error-injection controls, runtime/shared-memory setup, shader-rate configuration, interrupt controls, UTCL1 controls/status, shader trap base/memory addresses, and SQC DSM/error-injection controls through the start of `SQC_DSM_CNTL2B`.

## API Surface

The public interface exported by this chunk is a large macro namespace with the generated pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These constants provide field bit positions and masks for 32-bit GC 9.2.1 hardware registers. They are intended to be paired with companion register-offset macros, normally from the matching generated GC 9.2.1 offset/address header, and with AMDGPU register helpers such as field set/get or read-modify-write helpers.

Important visible macro groups include:

- GRBM status and control fields such as `GRBM_STATUS__GUI_ACTIVE_MASK`, per-SE busy/clean fields, `GRBM_STATUS2` CP/RLC/TC/UTCL2 busy and request-pending fields, `GRBM_SOFT_RESET` reset bits, `GRBM_READ_ERROR`, `GRBM_WRITE_ERROR`, `GRBM_IOV_ERROR`, and `GRBM_GFX_CNTL` pipe/ME/VMID/queue selection fields.
- CP diagnostics and control fields for `CP_CPC_STATUS`, `CP_CPC_BUSY_STAT`, `CP_CPF_STATUS`, `CP_CPF_BUSY_STAT`, `CP_STALLED_STAT1/2/3`, `CP_BUSY_STAT`, `CP_STAT`, `CP_MEC_CNTL`, `CP_ME_CNTL`, instruction pointers, GRBM free counts, ring pointers, ROQ/STQ/MEQ thresholds and availability, and CE queue statistics.
- PA/VGT/WD/IA fields for DMA FIFO depths, VGT cache invalidation policy, VGT/IA/WD busy states, UTCL1 invalidation and fault behavior, shader-array/user primitive configuration, binner event selection, binner thresholds, SC FIFO sizing, and PA enhancement/override controls.
- SQ/SQC fields for shader-core configuration, cache configuration, LDS config, wave priority, register credits, FIFO sizes, SQ and SQC DSM/error-injection controls, shared-memory bases and policy, shader-rate config, interrupt auto-mask/message behavior, UTCL1 controls/status, and shader trap address registers.

The header does not define register addresses, reset values, legal enumerations, access permissions, sequencing rules, polling timeouts, or power-domain requirements. Field names carry most semantic information.

## Control Flow

There is no software control flow in this chunk. Runtime behavior is supplied by code that includes the header, selects a matching MMIO register address, composes or extracts fields with these constants, and performs hardware reads or writes.

The implied usage flow is:

1. Include a GC 9.2.1 register offset header and this shift/mask header through a chip-specific include path.
2. Read a 32-bit register value or start from a desired write value.
3. Use a field's `_MASK` to isolate or preserve bits and its `__SHIFT` to position or decode field values.
4. Write the composed register value or test status/error bits in polling and diagnostic paths.

Within the generated data, the structural flow is by hardware block rather than algorithm. The chunk moves from global graphics register-bus management, to command processor, to primitive assembler/front-end controls, then into shader queue controls.

## State And Side Effects

The macros themselves have no storage, runtime state, or side effects. They only populate the C preprocessor namespace.

When consumed by driver code, the fields describe hardware-visible state, including:

- Global graphics idleness and liveness: `GUI_ACTIVE`, CP/CPF/CPC/CPG/CPAXI busy bits, RLC busy/request bits, TC/TCC/UTCL2/EA/RMI busy bits, and per-SE PA/VGT/SPI/SX/TA/SC/DB/CB busy or clean state.
- Reset and power state: GRBM soft reset bits for CP/RLC/GFX/CPF/CPC/CPG/CAC/CPAXI/EA, GRBM power request/response controls, halt controls, and clock-enable delay controls.
- Error and virtualization state: read/write/IOV/RSMU error address, requester, VF/VFID/VMID, ME/pipe, and error-valid fields.
- Command processor state: MEC/ME halt, step, reset, and icache invalidation controls; CPC/CPF/CP busy and stalled diagnostics; queue, ring, ROQ/STQ/MEQ/CEQ pointers, thresholds, free counts, and availability; header/instruction-pointer dumps; and scratch/counter state.
- Front-end graphics state: VGT/IA/WD busy status, primitive configuration, DMA/fetch FIFO depths, cache invalidation behavior, shader-array configuration, binner event mapping, binner thresholds, PA/SC enhancement controls, FIFO sizing, and UTCL1 invalidation/fault controls.
- Shader-core state: SQ/SQC configuration, LDS settings, wave priority, register credits, FIFO sizes, runtime/shared-memory mode, shader-rate configuration, interrupts, UTCL1 controls/status, shader trap address registers, and DSM/error-injection controls for SQ and SQC arrays.

Many visible fields are writable controls or debug overrides. Others are read-only or status-like by name, but this header does not encode access mode. Consumers must rely on the hardware specification and surrounding driver sequences for whether a field can be written, needs read-modify-write preservation, has write-one-to-clear behavior, or is safe only while the block is idle.

## Dependencies

This visible range has no local `#include` directives. It depends on:

- The rest of `gc_9_2_1_sh_mask.h` for the final portion of the `gc_sqdec` block, later address blocks, and the closing include guard.
- The matching GC 9.2.1 register offset/address header for actual MMIO register numbers. This file provides field positions and masks only.
- AMDGPU register helper macros and register accessors that know how to combine register names, field names, masks, and shifts.
- Chip-specific include aggregation. In this tree, `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_inc.h` includes this header for Vega12/GC 9.2.1 register definitions.
- Hardware documentation or generated register databases for field legality, reset values, access type, reserved-bit behavior, and required sequencing.

The macro names are not namespaced beyond the register/field spelling. Other ASIC versions define many of the same macro names with version-specific values, so build units must include the correct chip header set and avoid mixing incompatible generated GC families in one preprocessor namespace.

## Risks And Invariants

- The chunk boundary is not semantic. Line 2406 stops after early `SQC_DSM_CNTL2B` masks; the remaining masks for that register start in the next chunk.
- Shift/mask pairing is mandatory. A field's `__SHIFT` and `_MASK` must come from the same register and same ASIC-generation header.
- Similar register names represent different hardware paths. Examples include global `GRBM_STATUS` versus per-SE `GRBM_STATUS_SE*`, `CP_CPC_*` versus `CP_CPF_*`, `CP_ROQ_*` versus `CP_CE_ROQ_*`, and PA/IA/WD/VGT UTCL1 controls.
- Busy/status fields and control fields often share similar block prefixes. Confusing a status mask with a control mask can compile cleanly but target the wrong bit.
- Error-report registers expose packed requester, VMID/VFID, address, and error-valid fields. Incorrect masks would corrupt diagnostics and can mislead fault handling.
- Reset, halt, step, cache-invalidation, DSM, UTCL1 invalidation, and error-injection fields are sensitive hardware controls. This header does not encode required idle checks or ordering.
- Several fields are named `RESERVED_*`, `SPARE`, or `RSVD`. The presence of generated masks does not make those bits safe for software writes.
- High-bit masks use `L` suffix constants such as `0x80000000L`. Consumers should preserve the intended 32-bit unsigned MMIO semantics when complementing, shifting, or combining these masks.
- The generated regularity is an invariant. Manual edits risk desynchronizing this header from the ASIC register database and from companion offset headers.

## Unresolved Cross-Chunk References

- The next chunk is required to complete `SQC_DSM_CNTL2B`, beginning with the remaining masks after `SQC_DSM_CNTL2B__INST_MISS_FIFO_SELECT_INJECT_DELAY_MASK`.
- Later chunks are required for the rest of `gc_sqdec`, any following GC address blocks, and the final `#endif` for `_gc_9_2_1_SH_MASK_HEADER`.
- Companion GC 9.2.1 offset/address headers are required to map each visible register name to an MMIO address.
- Runtime call sites are required to identify which visible fields are actively programmed, which are diagnostic-only, which require read-modify-write preservation, and which require idle/power/reset sequencing.
- Hardware documentation or the register generator source is required to resolve access modes, reserved-bit values, reset defaults, legal enumerations, interrupt-clear semantics, and DSM/error-injection safety rules.


### chunk_5eab88da3ae1_0002 lines 2407-4822

# Chunk Research: chunk_5eab88da3ae1_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`
Line range: 2407-4822

## Scope

This chunk is a generated-style AMD GC 9.2.1 register bitfield header segment. It exports C preprocessor constants only: `*_SHIFT` values and `*_MASK` bit masks for fields inside shader, texture, GDS, DB/RB, GB, and related graphics-core registers. There are no functions, structs, enums, includes, runtime branches, or executable statements in this range.

The visible API consists of 2178 `#define` lines. Field groups are introduced by `//REGISTER_NAME` comments, with address-block comments splitting the later part of the chunk into `gc_shsdec`, `gc_tpdec`, `gc_gdsdec`, and `gc_rbdec`.

## API Surface

The exported macro pattern is:

- `REGISTER__FIELD__SHIFT`: bit position for a hardware register field.
- `REGISTER__FIELD_MASK`: unshifted mask for that field in a 32-bit register word.

Major visible register families:

- Lines 2407-2418: tail of `SQC_DSM_CNTL2B`, covering ECC/error-injection masks for instruction/data RAMs and FIFOs.
- Lines 2419-2467: SQ timestamp, indirect-index/data, command, and time registers (`SQ_REG_TIMESTAMP`, `SQ_CMD_TIMESTAMP`, `SQ_IND_INDEX`, `SQ_IND_DATA`, `SQ_CMD`, `SQ_TIME_HI`, `SQ_TIME_LO`).
- Lines 2468-2929: SQ instruction encoding field layouts for DS, EXP, FLAT, GLBL, MIMG, MTBUF, MUBUF, SCRATCH, SMEM, SOP, VINTRP, VOP, VOP3, DPP, and SDWA forms. These macros describe operands, opcodes, encoding fields, modifiers, register indexes, and write masks for instruction decoding or debug formatting.
- Lines 2930-2977: SQ load-balancer counter controls and per-CU counter data registers.
- Lines 2978-3176: SQ thread-trace word formats for common, event, instruction, PC, userdata, issue, misc, perf, register, timestamp, wave, and wave-start records.
- Lines 3177-3395: SQ wave execution and resource descriptor fields, including `EXEC_HI/LO`, buffer resource words, image resource words, sampler words, flat scratch words, and `M0` GPR index state.
- Lines 3396-3535: SQC instruction/data cache UTCL1 control and status registers, with retry, fault, ATC, ordering, XNACK, probe, and status fields.
- Lines 3536-3928: `gc_shsdec` graphics shader front-end fields: `SX_DEBUG_1`, SPI phase/control/debug-busy masks, CU enable/static CU masks, wavefront lifetime limits/status, load-balancer data, GDS credits, SX export/scoreboard buffer sizing, CSQ wave activity, per-CU wave data, and trap-screen base/mask/GPR-min registers.
- Lines 3929-4097: `gc_tpdec` texture pipe fields: `TD_CNTL`, `TD_STATUS`, TD DSM controls, TD scratch, `TA_CNTL`, `TA_CNTL_AUX`, reserved/status/scratch fields. These cover texture address/data behavior, debug controls, cache policy, filter/border behavior, and fault/status bits.
- Lines 4098-4236: `gc_gdsdec` global data share fields: `GDS_CONFIG`, `GDS_CNTL_STATUS`, enhancement/protection-fault fields, VM protection fault reporting, DSM controls, and watchdog/control-sideband fields.
- Lines 4237-4822: `gc_rbdec` render-backend and graphics-banking fields: DB debug/configuration registers, DB credit/watermark/subtile/free-cacheline/FIFO/exception/ring/RMI/DFSM controls, CC RB redundancy/backend-disable/daisy-chain fields, `GB_ADDR_CONFIG` and readback fields, backend map/GPU ID fields, and `GB_TILE_MODE0` through `GB_TILE_MODE10` tiling layout masks.

## Control Flow

There is no local control flow. The file segment is declarative data for the preprocessor.

The effective data flow is macro expansion in external AMDGPU code. Consumers combine these `*_SHIFT` and `*_MASK` constants with register values from companion offset headers, register read/write helpers, packet emitters, debug tooling, or generated decode code. In this chunk, ordering matters mainly for human and script parsing: a `//REGISTER` comment is followed by a contiguous set of field definitions for that register, and later address-block comments group registers by hardware block.

## State Represented

The macros describe hardware-visible bitfields rather than driver-owned state:

- SQ command/debug state: indirect register access fields, wave/SIMD/thread targeting, command VMID checks, timestamps, and time values.
- Instruction word state: packed instruction encodings and operand fields for scalar, vector, memory, image, scratch, interpolation, DPP, and SDWA instruction forms.
- Trace/perf/debug state: SQ load-balancer counters, thread-trace record formats, SPI debug-busy subfields, wave lifetime limits/status, CSQ active status/counts, SQC UTCL1 status, and DB/TA/GDS debug fields.
- Descriptor state: buffer, image, sampler, flat-scratch, and GPR-index descriptor layouts used by shader execution.
- Cache and memory-management state: SQC ICACHE/DCACHE UTCL1 controls, retry/fault behavior, GDS protection faults, texture address cache policy fields, and DB RMI cache policy.
- Graphics pipeline state: SPI wave/control and trap-screen state, TA/TD texture pipe control/status, GDS configuration, DB render-backend controls, CC RB backend mapping/redundancy, GB address configuration, and tile-mode descriptors.

## Dependencies

This chunk has no explicit include dependencies, but its macro API is conventionally coupled to:

- `gc_9_2_1_offset.h`, which provides register offset macros for the register names whose fields are defined here.
- AMDGPU register access helpers that expect mask and shift macros to be named exactly as `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`.
- Generated hardware register databases or scripts that produce these headers; consumers should treat the literal constants as authoritative rather than recalculating masks from names.
- Adjacent sections of this same header for complete register-family coverage. The first visible lines are the end of a prior `SQC_DSM_CNTL2B` field group, and the final visible lines stop after `GB_TILE_MODE10`.

## Risks

- Boundary incompleteness: lines 2407-2418 are only the mask tail of `SQC_DSM_CNTL2B`; the matching shift definitions and earlier fields are outside this chunk.
- Mask/shift pairing is implicit by name. Parser or refactor tooling must pair `REGISTER__FIELD__SHIFT` with `REGISTER__FIELD_MASK` and must not assume every pair appears adjacent at chunk boundaries.
- These are 32-bit hardware bit layouts encoded as `L`-suffixed integer constants. Changing literal width, signedness assumptions, or suffix formatting can affect builds or static checks in consumers.
- Several register groups have repeated patterns with numeric suffixes, such as `GB_TILE_MODE0` through `GB_TILE_MODE10` and `SPI_WF_LIFETIME_STATUS_0` through `_20`. Scripts should preserve explicit names and not infer missing or future registers.
- Debug and fault-control fields have hardware side effects when used by external code. A wrong mask or shift could target unrelated bits in SQ/SQC/SPI/TA/GDS/DB/GB registers.
- Address-block comments appear only starting at line 3536 in this chunk. Earlier SQ/SQC groups are still in the same generated header but lack a visible address-block marker in the requested range.

## Unresolved Cross-Chunk References

- The complete `SQC_DSM_CNTL2B` definition begins before line 2407; adjacent previous lines are required for the shift definitions and full field set.
- `GB_TILE_MODE` definitions likely continue after line 4822 with additional numbered modes or related GB macro groups; following chunks are needed for the rest of the render-backend/tile-mode section.
- Exact register offsets, base indices, and address-block bases are not defined in this mask header segment and must be resolved from the companion `gc_9_2_1_offset.h` and nearby generated comments.
- Legal programming sequences, reset values, read/write permissions, and side effects are not visible here. They require hardware documentation or the driver code that uses these macros.
- External call sites are outside this chunk, so the report cannot identify which masks are used for initialization, debug dumps, tracing, RAS handling, or command emission without cross-file research.


### chunk_00690b7247de_0003 lines 4823-7172

# Chunk Research: chunk_00690b7247de_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`  
Line range: 4823-7172

## Scope

This chunk is a generated-style AMD GPU register field mask header segment for GC 9.2.1. It contains only C preprocessor constants: no functions, structs, enums, inline helpers, or executable statements. Within the requested range there are 2,190 `#define` entries across 145 register-prefix groups. Each register group is expressed as paired `__SHIFT` and `_MASK` constants used by DRM/AMDGPU register programming code to pack, extract, or test bitfields in 32-bit MMIO register values.

The chunk begins at `GB_TILE_MODE11` and ends partway through `VM_CONTEXT13_CNTL`. It covers graphics buffer tiling/macrotile descriptors, color-buffer hardware control fields, graphics cache/eA controls, RMI controls/status, ATC L2 controls/status, VM L2 fault/status controls, and VM context control fields for contexts 0 through the first part of context 13.

## APIs And Exports

The exported API is the macro namespace consumed by other kernel C files and headers after including this generated register mask header. Macro names follow the pattern:

- `<REGISTER>__<FIELD>__SHIFT` for the bit offset.
- `<REGISTER>__<FIELD>_MASK` for the aligned bit mask.

Major register families visible in this chunk:

- `GB_TILE_MODE11` through `GB_TILE_MODE31`: tile mode fields for array mode, pipe config, tile split, micro-tile mode, and sample split.
- `GB_MACROTILE_MODE0` through `GB_MACROTILE_MODE15`: macrotiling bank/pipe/height/aspect fields.
- `CB_HW_CONTROL`, `CB_HW_CONTROL_1`, `CB_HW_CONTROL_2`, `CB_HW_CONTROL_3`, `CB_HW_MEM_ARBITER_RD`, `CB_HW_MEM_ARBITER_WR`, `CB_DCC_CONFIG`, `GC_USER_RB_REDUNDANCY`, and `GC_USER_RB_BACKEND_DISABLE`: color-buffer/backend control, arbitration, DCC, and render-backend redundancy/disable masks.
- `GCEA_*`: graphics cache/eA DSM, error injection, TCC crossbar credit/maxburst, probe, error status, DRAM bank arbitration, SDP backdoor credit, and SDP enable fields.
- `RMI_*`: RMI general control/status, subblock status, xbar config/arbitration, probe pop logic, UTC XNACK controls, demux, UTCL1 controls/status, TCIW formatter controls, scoreboard controls/status, clock control, and spare register fields.
- `ATC_L2_*`: ATC L2 control, cache data registers, status, clock-gating, memory light-sleep, and CGTT clock control fields.
- `VM_L2_*`, `VM_DUMMY_PAGE_FAULT_*`, and `VM_L2_PROTECTION_FAULT_*`: VM L2 cache control/status, invalidation controls, protection fault controls/status/address/default-address fields, identity aperture fields, MM group realtime class fields, reserved client ID bank select fields, parity control, and clock control.
- `VM_CONTEXT0_CNTL` through partial `VM_CONTEXT13_CNTL`: per-VM-context enable, page table depth/block size, retry policy, and protection fault interrupt/default fields.

These macros are intended to be combined with register address macros from companion headers, usually through AMDGPU helpers such as bitfield packing/extraction macros or direct mask/shift arithmetic in driver code.

## Control Flow

There is no runtime control flow in this chunk. The only "flow" is lexical organization:

1. Continuation of graphics buffer register field definitions from earlier tile-mode entries.
2. Color-buffer hardware control and render-backend control definitions.
3. Address block `gc_ea_gceadec2`, containing `GCEA_*` field definitions.
4. Address block `gc_rmi_rmidec`, containing `RMI_*` field definitions.
5. Address block `gc_utcl2_atcl2dec`, containing `ATC_L2_*` field definitions.
6. Address block `gc_utcl2_vml2pfdec`, containing VM L2, dummy page fault, and protection fault definitions.
7. Address block `gc_utcl2_vml2vcdec`, containing repeated VM context control definitions.

Consumers impose the actual control flow by reading or writing registers, waiting on status bits, clearing fault bits, programming context policy, or configuring arbitration/cache behavior.

## State Model

The chunk models hardware register state as named bitfields. Important state categories include:

- Tiling and macrotiling state: `GB_TILE_MODE*` and `GB_MACROTILE_MODE*` define how memory layout fields are encoded for graphics surfaces.
- Color-buffer/backend state: `CB_*` and `GC_USER_RB_*` fields describe hardware control toggles, memory arbitration limits, DCC settings, and RB redundancy/disable state.
- GCEA state: DSM single-write/error-injection controls, injection delay, probe routing, TCC/SDP credit counters, error-status clear/busy/FUE bits, and DRAM bank arbitration knobs.
- RMI state: xbar mux/harvest/loopback controls, error masks and combined status, per-subblock busy/error status, UTCL1 queue/credit/arb controls, XNACK handling, scoreboard behavior, and spare/debug fields.
- ATC L2 state: translation request counts, invalidate/cache update behavior, cache data register contents, busy/parity status, and clock/power gating timings.
- VM L2 and protection fault state: cache enable/invalidation modes, context-domain busy bits, page fault controls, recorded fault status/address, default physical page address, identity aperture bounds/offset, client-ID interrupt masks, retry fault controls, and parity controls.
- VM context state: per-context enablement, page table geometry, retry policy, and per-fault interrupt/default behavior for contexts 0-13, with context 13 incomplete in this chunk.

All values are compile-time constants. There is no storage allocated by this header.

## Dependencies

This chunk has no direct `#include` dependencies and defines no symbols requiring other local declarations. Its dependencies are semantic:

- It depends on AMD's GC 9.2.1 register specification being correct, because each mask must align with the corresponding shift and hardware bit layout.
- It depends on companion address/register headers that define register offsets for the same register names.
- It depends on conventional AMDGPU register helper usage, where masks and shifts are used consistently for 32-bit register read/modify/write operations.
- The trailing `L` suffix on masks makes these long integer constants; consumers should avoid assumptions that silently narrow or sign-extend when mixing with wider integer arithmetic.

## Risks

- Manual edits are high risk. A one-bit error in a `__SHIFT` or `_MASK` value can misprogram hardware registers, hide real errors, or corrupt fault reporting.
- Repeated register families are prone to copy/paste drift. `GB_TILE_MODE11-31`, `GB_MACROTILE_MODE0-15`, and `VM_CONTEXT*_CNTL` intentionally repeat layouts; a single inconsistent field may be difficult to spot in review.
- Some fields represent destructive or diagnostic behavior, including error injection, fault status clearing, crash-on-fault controls, dummy page fault controls, and cache invalidation. Incorrect use by consumers can change system behavior sharply.
- The chunk boundary splits a repeated register family: `VM_CONTEXT13_CNTL` masks continue after line 7172. Any per-register validation must include the next chunk before declaring context 13 complete.
- This file appears generated or specification-derived. Regenerating from a newer hardware database may overwrite local edits, so fixes should normally be made in the source specification or generator path rather than by hand.

## Unresolved Cross-Chunk References

- Earlier chunks define `GB_TILE_MODE0` through `GB_TILE_MODE10`; this chunk starts at `GB_TILE_MODE11`, so whole-family tile-mode analysis needs the previous chunk.
- Earlier chunks likely contain the file guard, license/header metadata, address macros in companion files, and definitions for preceding GC register blocks.
- The `VM_CONTEXT13_CNTL` group is incomplete at the end of this chunk. Lines after 7172 define the remaining `VALID`, `READ`, `WRITE`, and `EXECUTE` protection fault masks for context 13 and then continue into `VM_CONTEXT14_CNTL`.
- Consumer code that writes these registers is outside this chunk. This report cannot determine which fields are actively used, default-programmed, or hardware-workaround-specific without searching driver call sites.


### chunk_1d5c3402b5ab_0004 lines 7173-9637

# Chunk Research: chunk_1d5c3402b5ab_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`
Line range: 7173-9637

## Scope Summary

This chunk is part of a generated AMD GC 9.2.1 register shift/mask header. It contains C preprocessor constants only: `__SHIFT` bit positions and `_MASK` bit masks for packed hardware register fields. There are no functions, structs, enums, variables, branches, loops, or executable statements.

The requested range starts inside the tail of `VM_CONTEXT13_CNTL`, where only the later protection-fault mask definitions are visible. It then covers complete definitions for `VM_CONTEXT14_CNTL`, `VM_CONTEXT15_CNTL`, VM context-disable bits, VM invalidate engine fields, page-table base/start/end address fields for contexts 0-15, shared VM/aperture registers, and a large GCEA memory-controller/effective-address section. The range ends mid-register in `GCEA_IO_WR_PRI_URGENCY_MASK`; only `CID0_MASK` through `CID18_MASK` shift definitions are visible, with the remaining fields and all matching masks in the next chunk.

Address-block boundaries visible in this chunk:

- Continuation of a VM context/invalidation block from an earlier chunk.
- `gc_utcl2_vmsharedpfdec`, beginning at `MC_VM_NB_MMIOBASE`.
- `gc_utcl2_vmsharedvcdec`, beginning at `MC_VM_FB_LOCATION_BASE`.
- `gc_ea_gceadec`, beginning at `GCEA_DRAM_RD_CLI2GRP_MAP0`.

## APIs And Data Surface

The public API surface is macro-based. Consumers include this header and use names of the form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` when packing, unpacking, or read-modify-writing GC 9.2.1 registers. The matching register offsets live in companion `*_offset.h` headers; this file only describes field locations within each register value.

Major macro families in this chunk:

- VM context fault control fields for contexts 13-15. `VM_CONTEXT14_CNTL` and `VM_CONTEXT15_CNTL` expose context enable, page-table depth/block size, retry controls, and interrupt/default enables for range, dummy page, PDE0, valid, read, write, and execute protection faults. The chunk begins with only the tail masks for the same field pattern on `VM_CONTEXT13_CNTL`.
- `VM_CONTEXTS_DISABLE`, a one-bit-per-context disable map for contexts 0-15.
- `VM_INVALIDATE_ENG0_SEM` through `VM_INVALIDATE_ENG17_SEM`, each exposing a single semaphore bit.
- `VM_INVALIDATE_ENG0_REQ` through `VM_INVALIDATE_ENG17_REQ`, each exposing a 16-bit per-VMID invalidate request field plus flush/invalidate control bits for L2 PTEs, L2 PDE0/PDE1/PDE2, L1 PTEs, and protection-fault status address clearing.
- `VM_INVALIDATE_ENG0_ACK` through `VM_INVALIDATE_ENG17_ACK`, each exposing a 16-bit per-VMID acknowledge field and semaphore acknowledge bit.
- `VM_INVALIDATE_ENG0_ADDR_RANGE_*` through `VM_INVALIDATE_ENG17_ADDR_RANGE_*`, splitting logical page address ranges into low `S_BIT`/`LOGI_PAGE_ADDR_RANGE_LO31` fields and high `LOGI_PAGE_ADDR_RANGE_HI5` fields.
- `VM_CONTEXT0_PAGE_TABLE_BASE_ADDR_*`, `START_ADDR_*`, and `END_ADDR_*` through context 15, exposing low 32-bit and high 28-bit address fields for page-table bases and aperture ranges.
- Shared VM memory-controller and aperture registers: northbridge MMIO base/limit, PCI control/arbitration, top-of-DRAM and framebuffer offset/location, default system aperture address, steering, shared virtual reset, memory power light sleep, cacheable DRAM start/end, APT control, local HBM ranges/lock, XGMI local frame-buffer control/size, AGP top/bottom/base, system aperture low/high, and MX L1 TLB controls.
- GCEA DRAM client-to-group and group-to-VC maps for read/write paths. These map client IDs `CID0`-`CID31` into two-bit groups and group IDs into virtual-channel fields.
- GCEA DRAM scheduling controls: lazy request accumulation, CAM depth/reorder limits, page burst limits, priority age, queuing, fixed, urgency, and quantum threshold registers for read/write paths.
- GCEA address normalization and address decode controls: normalized base/limit windows, offsets, DRAM hole/trichannel settings, bank and miscellaneous decode configuration, DRAM address hash controls, harvest enable, per-decoder base addresses for chip-select and secondary chip-select groups, masks, address configuration, bank/row/column/rank-multiplier selectors, and row-bit inversion controls.
- GCEA I/O client-to-group maps and scheduling controls: read/write client maps, combine flush timers, group burst limits, priority age/queuing/fixed/urgency registers, and read urgency masks. The write urgency-mask register begins but is incomplete in this line range.

## Control Flow And Programming Model

There is no direct software control flow in this header. The implied usage flow is:

1. ASIC-specific AMDGPU code selects a GC 9.2.1 register offset from a companion offset header.
2. The caller uses these shift and mask macros to pack a desired field value or extract a field from a register read.
3. The caller performs the required MMIO, indirect register, or firmware-mediated access through driver helpers outside this file.
4. Hardware applies the field semantics; any ordering, polling, locking, or reset sequencing is encoded in the consuming driver code, not here.

Several hardware workflows are implied by naming. VM-management paths configure page-table depths and apertures, enable or disable contexts, issue TLB/cache invalidation requests per VMID, poll acknowledge bits, and program invalidation address ranges. Memory-aperture setup paths program system, framebuffer, AGP, HBM, XGMI, and cacheable DRAM windows. GCEA memory scheduling and address-decode paths configure request grouping, virtual-channel mapping, priority/urgency policies, address hashing, channel/bank/rank/column selection, and chip-select ranges.

The macro order follows generated register order, not a safe programming sequence. Repeated engine/context/register families are mechanically laid out so table-driven code can use the same field pattern across instances, but this header does not define loops or instance counts as C constructs.

## State Represented

The macros describe hardware register state, not software-owned state.

Visible VM state includes context enable/disable status, page-table geometry, fault retry behavior, fault interrupt/default handling, per-VMID invalidate request/acknowledge bitmaps, invalidation semaphores, invalidation logical address ranges, and context page-table base/start/end addresses.

Visible shared-memory/aperture state includes MMIO windows, PCI and arbitration bits, top-of-memory boundaries, framebuffer location and offset, default system aperture address, cacheable DRAM windowing, local HBM aperture windows and locking, XGMI local frame-buffer routing/size, AGP aperture boundaries, and MX L1 TLB configuration.

Visible GCEA DRAM and I/O scheduling state includes client classification into four groups, group-to-VC routing, lazy accumulation thresholds/timeouts, CAM depth and reorder limits, read/write burst limits, priority aging rates and coefficients, queueing/fixed/urgency coefficients, urgency modes, priority quantum thresholds, combine-flush timers, and per-CID urgency mask bits.

Visible GCEA address-decode state includes address normalization validity, legacy MMIO hole handling, interleave channel/address selection, destination fabric/socket/die interleave fields, base/limit/offset ranges, DRAM hole/trichannel controls, bank/decode miscellaneous fields, address hash masks for banks/page channels/chip selects, harvest enable bits, decoder 0 and decoder 1 chip-select base/mask/configuration fields, column selectors, bank selectors, row selectors, rank-multiplier selectors, channel-bit selectors, and row-MSB inversion controls.

## Dependencies

Direct dependencies are limited to the C preprocessor and the surrounding include guard from the full header. This chunk adds no include directives and relies on no local types or helper functions.

The field macros depend on external register-offset definitions for the same GC 9.2.1 ASIC family. Consumers need those offsets to identify which hardware register to access, and they need these shift/mask macros to manipulate fields within the register value.

The macros also depend on AMDGPU register-access infrastructure outside this file for address-space selection, read/write mechanics, synchronization, indirect indexing, and read-modify-write handling. Hardware documentation or generated metadata outside this chunk is needed to know reset values, legal field values, access permissions, write-one-clear behavior, latch behavior, and required sequencing.

The generated naming contract is itself a dependency. Source files may reference exact macro names such as `VM_INVALIDATE_ENG0_REQ__PER_VMID_INVALIDATE_REQ_MASK` or `GCEA_ADDRDEC1_COL_SEL_HI_CS23__COL15_MASK`; changing names, suffixes, or numeric values would break compile-time users or silently misprogram hardware.

## Risks And Invariants

Key risks:

- Bit position or mask errors in VM context, invalidation, and page-table fields can cause incorrect page-table setup, missed TLB invalidations, stale translations, or mishandled protection faults.
- The invalidate-engine families are highly repetitive. Mechanical edits can easily shift one engine out of pattern, mix request and acknowledge fields, or assign a mask to the wrong engine number.
- Address fields are split across low/high registers and often reserve low bits. Treating the visible masks as plain 64-bit address masks without the corresponding hardware address granularity can produce off-by-alignment programming.
- GCEA address-decode fields control memory routing, interleave, hashing, chip-select, channel, row, column, bank, and rank selection. Wrong field constants can corrupt memory-address mapping or route traffic to the wrong fabric/channel.
- Scheduling/priority fields for DRAM and I/O paths affect arbitration behavior. Incorrect masks can produce starvation, performance loss, or unexpected urgency behavior.
- The chunk starts and ends mid-register family. A consumer treating this report as complete would miss earlier `VM_CONTEXT13_CNTL` shifts/masks and the rest of `GCEA_IO_WR_PRI_URGENCY_MASK`.
- The `*_MASK` suffix is sometimes part of both the register name and the generated field suffix, producing identifiers such as `GCEA_IO_RD_PRI_URGENCY_MASK__CID0_MASK_MASK`. Renaming these for aesthetics would break generated-driver compatibility.

Useful invariants visible here:

- Complete register fields generally appear as paired `__SHIFT` and `_MASK` definitions.
- `VM_CONTEXT14_CNTL` and `VM_CONTEXT15_CNTL` repeat the same field layout as the visible tail of `VM_CONTEXT13_CNTL` and likely earlier VM context control registers.
- VM invalidate engines 0-17 share identical field layouts for semaphore, request, acknowledge, and address-range registers.
- VM page-table base/start/end address registers for contexts 0-15 share identical low/high field layouts.
- GCEA read/write DRAM and I/O scheduling registers are organized in mirrored read/write pairs with repeated four-group fields.
- Client-to-group map registers use two bits per client ID, packed as `CID0`-`CID15` in map0 and `CID16`-`CID31` in map1.

## Unresolved Cross-Chunk References

- Lines before 7173 contain the start of `VM_CONTEXT13_CNTL`, including its field shifts and earlier masks. This chunk only sees masks from `VALID_PROTECTION_FAULT_ENABLE_INTERRUPT_MASK` onward.
- Earlier chunks likely define `VM_CONTEXT0_CNTL` through `VM_CONTEXT12_CNTL` and other VM control/register families needed to compare all context layouts.
- The address block containing VM context and invalidate registers begins before this range; its comment and any block-level context are not visible here.
- Line 9637 ends inside `GCEA_IO_WR_PRI_URGENCY_MASK`. The remaining write urgency-mask shifts and all corresponding masks are in the following chunk.
- Runtime users are outside this header. This chunk identifies the available field macros but does not show which AMDGPU code paths program VM invalidation, memory apertures, or GCEA address decode on GC 9.2.1.
- Legal enumerated values for fields such as page-table depth, flush type, interleave count, urgency mode, priority coefficients, and address-decode selectors are not defined in this slice.


### chunk_5ccad098c6ab_0005 lines 9638-12153

# Chunk Research: chunk_5ccad098c6ab_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`
Line range: 9638-12153

## Scope

This chunk is a middle slice of the generated AMD GC 9.2.1 shift/mask register-field header. It contains C preprocessor constants only: no functions, structs, enums, executable statements, or owned runtime data. The visible API is a set of globally visible `#define` symbols in the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` pattern used by AMDGPU register helper macros.

The range starts inside `GCEA_IO_WR_PRI_URGENCY_MASK`: shifts for `CID19_MASK` through `CID31_MASK` and the complete mask half are visible, but the register comment and earlier CID shifts are before the chunk. It then covers the tail of the `GCEA` arbitration/performance block, the `gc_tcdec` texture/cache block, the `gc_shdec` shader and compute block, and the beginning of `gc_cppdec` command-processor definitions. It ends inside `CP_RB_VMID`, after the three VMID shift macros but before the matching masks at lines 12154-12156.

Within the requested range there are 2,140 `#define` macros: 1,062 `__SHIFT` macros, 1,078 `_MASK` macros, and comments/address-block labels for grouping. The mask excess is caused by the chunk starting in the middle of `GCEA_IO_WR_PRI_URGENCY_MASK`; the final `CP_RB_VMID` group is incomplete in the other direction.

## APIs And Register Families

The exported API surface is compile-time bitfield metadata. Consumers combine these macros with register-offset headers and register access helpers such as `REG_SET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, and `SOC15_REG_OFFSET`.

Major visible families:

- `GCEA` arbitration, credits, reserve, latency, and perf counter fields. The chunk includes IO write urgency CID bits, read/write quantization thresholds, SDP arbitration limits, DRAM/IO read/write priorities, credit fields, tag/VCC/VCD reserve fields, SDP request control, GCEA miscellaneous arbitration/link-manager bits, latency sampler selectors, and two perf counter configuration groups.
- `gc_tcdec` cache/texture client fields. `TCP_INVALIDATE`, `TCP_STATUS`, `TCP_CNTL`, channel steering, address config, credit, buffer hash control, L1/L2 load/store/atomic policy registers, volatile flags, TCI status/control, TCC control/redundancy/execution-disable/DSM controls, TCC writeback/invalidate and soft reset, and TCA control/burst/DSM fields define cache behavior, steering, policy, busy state, and diagnostic controls.
- `gc_shdec` pixel/vertex/geometry/hull/local shader fields. The chunk covers `SPI_SHADER_PGM_RSRC3_PS`, PS program address/resource registers, `SPI_SHADER_USER_DATA_PS_0..31`, VS program/resource/late-allocation registers, `SPI_SHADER_USER_DATA_VS_0..31`, GS/ES/HS/LS program address/resource fields, GS/HS user-data address registers, `SPI_SHADER_USER_DATA_ES_0..31`, `SPI_SHADER_USER_DATA_LS_0..31`, and `SPI_SHADER_USER_DATA_COMMON_0..31`.
- Shader resource fields include VGPR and SGPR counts, priority, float mode, privilege, DX10 clamp, debug and IEEE mode, component counts, CU group enable/disable fields, FP16 overflow controls, scratch enable, user SGPR counts, trap and exception bits, streamout enables, LDS sizing, wave limits, CU masks, SIMD disable masks, and lock thresholds.
- Compute dispatch and program fields. `COMPUTE_DISPATCH_INITIATOR`, dimensions, start/restart coordinates, thread counts, pipeline/perfcount enables, program address, dispatch packet address, scratch base, `COMPUTE_PGM_RSRC1/2`, VMID, resource limits, static thread management per SE, temporary ring size, thread trace, dispatch/threadgroup IDs, relaunch controls, wave restore address, shader checksum, `COMPUTE_USER_DATA_0..15`, `COMPUTE_DISPATCH_END`, and `COMPUTE_NOWHERE` describe compute launch and execution state.
- `gc_cppdec` command-processor fields. The visible start of this address block includes DFY debug/control/status/address/data/command registers, EOP queue wait time, CPC MGCG sync timing, CPC interrupt metadata, CP virtualization status, GFX error reporting, CPG/CPC/CPF UTCL1 control fields, AQL SMM status, CP ring base/control/read-pointer/address/buffer-size/polling fields, CP interrupt enable/status, device ID, pipe/ring priority counters, ring priorities, fatal error controls, and the first three shifts of `CP_RB_VMID`.

## Control Flow

There is no runtime control flow in this header segment. The effective structure is declarative:

1. Comment lines name a register or address block.
2. `__SHIFT` macros define the least-significant bit position for each field.
3. `_MASK` macros define the corresponding bit range.
4. Repeated hardware instances are represented by repeated macro names such as shader user-data slots, compute coordinates, TCC/TCA controls, DFY data registers, and CP ring/pipe priority registers.

Runtime control flow appears only in external AMDGPU consumers. Those users paste register and field names into macros, use the generated mask/shift constants to pack or extract bitfields, then perform MMIO reads or writes. For example, nearby GC-family code uses CP interrupt fields with `REG_SET_FIELD(..., CP_INT_CNTL, CNTX_BUSY_INT_ENABLE, ...)` and compute/register table code references `COMPUTE_PGM_RSRC1`; this chunk supplies the field layout but not the call-site logic.

## State And Data Effects

This chunk owns no storage and mutates no state directly. Its constants define how external code interprets or changes hardware state.

Important encoded state includes:

- GCEA arbitration state: urgency masks by client ID, quantization thresholds, read/write priority groups, credit/reserve limits, request limiting, link-manager thresholds, early write-return bits, latency sampler selections, and perf counter selectors/modes.
- TC/TCC/TCA cache state: invalidation start bits, busy/status flags, address swizzle and steering, L1/L2 policy controls, volatile behavior, TCC control and DSM configuration, redundancy and execution-disable masks, writeback/invalidate/reset triggers, burst masks, and TCA DSM controls.
- Shader program state: program base low/high fields, program resource allocation fields, wave/CU/SIMD enablement, scratch/trap/exception settings, streamout and LDS controls, user SGPR counts, and full-width per-stage user data payloads.
- Compute state: dispatch dimensions, starts, restarts, thread counts, pipeline/performance enable flags, program and scratch addresses, resource limits, VMID, CU masks per shader engine, temporary ring sizes, dispatch IDs, relaunch payload/type bits, wave restore address, checksum, and user data.
- Command-processor state: debug data windows, EOP wait timing, CPC interrupt source/PASID/address reporting, virtualization status, GFX error source flags, UTCL1 page/fault/cache controls, ring-buffer base/control/read-pointer/polling fields, interrupt enable/status bits, priorities, fatal-error controls, and partial VMID mapping.

Several fields likely have side effects when written by consumers, especially invalidation, soft reset, interrupt enable/status, fatal error, GFX error, UTCL1, and ring-buffer control fields. This header does not encode access type, reset value, write-one-to-clear behavior, privilege requirements, or sequencing constraints.

## Dependencies

- The matching offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_offset.h`, is required to map these register names to addresses. This chunk provides bit positions only.
- Includes observed in this tree pair this file with `gc_9_2_1_offset.h` from `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_1.c` and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_inc.h`.
- AMDGPU register helper layers depend on exact macro names. Token-pasting helpers expect both `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT` to exist for fields they update.
- Hardware behavior depends on GC 9.2.1 generated register metadata outside this slice: reset values, valid encodings, reserved-bit policy, instance addressing, and side effects are not present here.
- The chunk is tightly coupled to adjacent chunks because both the first and last register groups are split across chunk boundaries.

## Risks And Invariants

- Numeric exactness is the primary invariant. A one-bit error in a mask or shift can compile cleanly while programming the wrong hardware bit.
- Macro spelling is an API contract. Renaming a field or normalizing repeated generated names would break token-pasting consumers even if the numeric value stayed the same.
- Shift/mask pairs must remain consistent. Single-bit masks should match `1 << SHIFT`; multi-bit masks must preserve the generated field width. The split `CP_RB_VMID` group cannot be validated from this chunk alone because its masks are immediately after line 12153.
- Full-width fields such as shader user data, compute coordinates, DFY data registers, and many address/payload registers use `0xFFFFFFFFL`, while high-address fields often expose only 8 or 16 bits. Consumers must not infer field width from naming alone.
- Many repeated blocks are similar but not interchangeable. PS, VS, GS, HS, ES, LS, common shader user data, compute user data, CP ring fields, and TCC/TCA controls have small field-name and width differences that should remain generated as-is.
- Reserved or diagnostic fields are addressable by macros in this range, but the header does not prove they are safe for arbitrary writes. `CP_GFX_ERROR`, UTCL1 control, fatal-error, interrupt, VMID, and ring-buffer fields are especially high impact because they affect fault handling, scheduling, and GPU recovery.
- Boundary-local reporting can be misleading. `GCEA_IO_WR_PRI_URGENCY_MASK` appears to have more masks than shifts in this chunk because shifts for CID0-CID18 are in the previous chunk; `CP_RB_VMID` appears to have shifts only because its masks are in the next chunk.

## Unresolved Cross-Chunk References

- Previous chunk: `GCEA_IO_WR_PRI_URGENCY_MASK` register comment and shifts for `CID0_MASK` through `CID18_MASK`.
- Previous chunks: include guard, file generation metadata, earlier GCEA read urgency fields, and earlier GC register families that establish surrounding generated-header context.
- Next chunk: `CP_RB_VMID` masks for `RB0_VMID`, `RB1_VMID`, and `RB2_VMID`, plus following CP VMID, write-pointer, doorbell, and scheduler fields.
- Other generated headers: GC 9.2.1 register offsets, base/index headers, and any enum/value definitions needed to interpret field encodings.
- Runtime users: the exact AMDGPU code paths that program most GCEA, TC/TCC/TCA, shader, compute, and CP fields are outside this chunk, so this report cannot determine which fields are actively used for a particular ASIC, firmware path, or power-management mode.


### chunk_bcd4d2769d4f_0006 lines 12154-14611

# Chunk Research: chunk_bcd4d2769d4f_0006

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`
Line range: 12154-14611

## Scope

This chunk is a generated AMD GC 9.2.1 register shift/mask header segment. It contains C preprocessor constants only: no functions, structs, runtime branches, or executable statements. The visible API is 1,357 `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros used by AMDGPU code to pack, update, and decode fields in graphics-core MMIO registers whose offsets are defined elsewhere.

The range begins in the middle of the `CP_RB_VMID` field set, continues through command processor ring, interrupt, scheduler, SPI, HQD/MQD, DIDT/CAC, and TCP field definitions, and ends after the first `TCP_GATCL1_DSM_CNTL` shift macro. Several address-block transitions are fully visible inside the chunk: `gc_cppdec2`, `gc_spipdec`, `gc_cpphqddec`, `gc_didtdec`, `gc_gccacdec`, and `gc_tcpdec`.

## APIs And Register Families

The exported API is the macro namespace in this header. Each macro follows the generated pattern `<REGISTER>__<FIELD>__SHIFT` or `<REGISTER>__<FIELD>_MASK`; consumers combine these with register offset macros and read/write helpers to form bitfield values.

The initial CP ring segment covers ME0 ring VMID selection, ring write pointers, doorbell controls and ranges, UTCL1 error halt flags, ring base/control/read-pointer addresses for rings 1 and 2, ring active bits, and per-ring interrupt enables/status bits for rings 0 through 2. Repeated interrupt fields include VM doorbell write, ECC, GPF, WRM poll timeout, compare/context busy, context empty, graphics idle, privileged instruction/register, opcode error, timestamp, reserved-bit error, and generic interrupt bits. `CP_INT_STATUS_RING0` uses the field spelling `GCNTX_BUSY_INT_STAT`, while the related enable and ring 1/2 status macros use `CNTX_*` spelling.

The following CP and CPC block defines power and memory sleep controls, ECC first-occurrence location fields, packet-queue write-pointer polling, ME1/ME2 pipe interrupt controls and statuses for four pipes each, pipe priority counters and priority selectors, program-counter and interrupt-routine start fields, context limits, IQ wait timing, RB base-high fields, VMID reset/preempt/status fields, CPC interrupt control/status/context-id, PQ doorbell status, CPC instruction-cache base/control/op fields, and MEC F32 interrupt-disable masks.

The `gc_cppdec2` block defines scheduler-facing CP fields: eight `CP_RB_DOORBELL_CONTROL_SCH_*` register layouts with doorbell offset, enable, and hit fields; `CP_RB_DOORBELL_CLEAR`; GFX MQD base/control fields; ring status; CPG/CPC/CPF UTCL1 fault/status fields; shader-dispatch control; soft-reset control; and CPC GFX control.

The `gc_spipdec` block defines shader processor input arbitration and debug fields. It includes SPI arbitration priorities and cycles, command-debug system selectors for GFX/HP3D/CS pipes, wave-control pipe percentage fields for graphics, HP3D, and compute queues, global debug wave/trap controls and trap data, compute queue reset, CU resource reservation masks and enable fields for CU groups 0 through 15, compute wavefront context save, and arbitration control.

The `gc_cpphqddec` block defines hardware queue descriptor and MQD fields. It includes HQD GFX control/status, HPD ROQ offsets/status/UTCL1 error fields, MQD base address, HQD active/VMID/persistent state, pipe and queue priority, quantum controls, PQ base/read/write pointer/report/poll/doorbell/control fields, IB base/read pointer/control, IQ timer/read pointer, dequeue and offload controls, semaphore/message/atomic preop fields, HQ scheduler/status/control registers, MQD control, EOP base/control/read/write pointers/events, context-save base/control/size/stack/workgroup-state/GDS fields, HQD error bits, EOP write-pointer memory, AQL control, and PQ write-pointer low/high fields.

The `gc_didtdec` and `gc_gccacdec` blocks define indirect-index/data and power/throttling controls. They include DIDT and CAC auto-increment index bits, CAC aggregate bounds, PCC performance counter, soft control, DIDT min/max/delta and per-block weights, EDC enable/reset/stall/throttle pattern controls, EDC threshold, DIDT/EDC droop controls, global throttle controls, and GC/SE CAC indirect index/data fields.

The visible `gc_tcpdec` portion defines four TCP watchpoint triplets (`TCP_WATCH0..3_ADDR_H`, `ADDR_L`, and `CNTL`), with address-high/address-low fields and control fields for mask, VMID, ATC, mode, and valid. It also defines `TCP_GATCL1_CNTL` invalidation, force-miss, force-in-order, FIFO-depth, and cache-size reduction fields. The chunk ends after the first `TCP_GATCL1_DSM_CNTL` shift macro, leaving the rest of that register in the next chunk.

## Control Flow

There is no runtime control flow. The effective generated-file flow is declarative:

1. Register comment markers name a register.
2. One or more `__SHIFT` macros define bit positions.
3. Corresponding `_MASK` macros define the occupied bits.
4. Address-block comments partition register families by hardware decode block.
5. Patterned instance groups repeat the same field layout across rings, pipes, schedulers, compute units, watchpoints, and queues.

The sequence itself matters for research and generated-database auditing, but C consumers do not execute it. Include order matters only insofar as these macros must be visible before use and must not conflict with another generated header.

## State

This chunk has no mutable runtime state. Its compile-time state is the set of preprocessor symbols it defines. Hardware state encoded by these symbols includes ring write pointers and active bits, doorbell offsets/enables/hit state, interrupt enable/status bits, VMID reset/preempt state, queue descriptor and MQD fields, SPI debug/trap/resource-reservation fields, power/throttle/droop controls, and TCP watchpoint/cache-control fields.

Most fields are 32-bit register slices. Some registers expose full-width fields, such as ring write pointers, base addresses, trap data, indirect data, and thresholds. Others encode narrow flags or packed small fields, such as 4-bit VMIDs, 2-bit priority selectors, 16-bit high-address portions, aligned doorbell offsets shifted by two bits, and TCP address-low fields shifted by six bits.

## Dependencies

This chunk depends on the rest of the generated ASIC register set:

- Earlier lines provide the header guard, file metadata, address-block context before this range, and the start of the `CP_RB_VMID` macro group.
- Neighboring `gc_9_2_1_offset.h` or equivalent generated offset headers are required to know the numeric MMIO addresses for these named registers.
- AMDGPU register helper macros are expected to combine `__SHIFT` and `_MASK` values when setting or extracting fields; this header only provides raw constants.
- Correct semantics depend on the GC 9.2.1 register database that generated this header, including side effects, access permissions, reset values, and whether a status bit is write-one-to-clear.
- Users of CP, SPI, HQD, DIDT/CAC, and TCP fields must also coordinate with firmware, scheduler, VM, interrupt, and power-management code outside this chunk.

## Risks And Edge Cases

- The chunk starts with `CP_RB_VMID` masks but not the matching `CP_RB_VMID__RB*_VMID__SHIFT` lines, which are immediately before the requested range. A standalone report must treat `CP_RB_VMID` as a boundary-spanning register.
- The chunk ends at `TCP_GATCL1_DSM_CNTL__SEL_DSM_TCP_GATCL1_IRRITATOR_DATA_A0__SHIFT`; the remaining shifts and masks for that register are outside the range. Any generated consistency check must merge with the next chunk before validating that register.
- Repeated CP interrupt blocks are similar but not byte-for-byte semantically identical. In particular, `CP_INT_STATUS_RING0` names bit 0x13 as `GCNTX_BUSY_INT_STAT`, while ring 1/2 status and the interrupt-enable registers use `CNTX_*` naming.
- Several fields are aligned address or doorbell fields with low bits omitted by the mask and nonzero shifts. Writing raw byte addresses without applying the generated shift/mask convention can silently drop low bits or target the wrong aperture.
- Doorbell, preemption, reset, interrupt, cache invalidation, and throttle fields can have hardware side effects. The header does not identify which fields are read-only, sticky, write-one-to-clear, self-clearing, or firmware-owned.
- Patterned instance groups such as scheduler doorbells 0-7, ME1/ME2 pipe interrupts, CU reservation registers, HQD queues, and TCP watchpoints invite arithmetic assumptions. The masks show field layouts, not proof that all instances are interchangeable in every device configuration.
- Full-width masks ending in `L` are C integer constants whose exact signedness can vary with platform type widths; normal Linux builds handle this through unsigned register operations, but ad hoc tooling should parse them as 32-bit values.

## Unresolved Cross-Chunk References

- The file-level include guard, generation banner, and earlier CP register families are outside this chunk.
- `CP_RB_VMID` is split across the previous chunk and this chunk.
- `TCP_GATCL1_DSM_CNTL` is split across this chunk and the next chunk, followed by later TCP control and UTCL1 fields.
- Register offset definitions and base-index metadata for these register names are in separate generated headers and are not visible here.
- Runtime call sites that consume these macros, including AMDGPU CP queue setup, interrupt handling, compute scheduling, debug/trap handling, power/throttle programming, and TCP watchpoint/cache code, are outside this chunk.
- Field reset values, access modes, firmware ownership rules, and hardware side effects cannot be determined from this shift/mask-only segment.


### chunk_fa1fae8f7927_0007 lines 14612-17192

# Chunk Research: chunk_fa1fae8f7927_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`
Line range: 14612-17192

## Scope

This chunk is a generated AMD GC 9.2.1 register field mask header segment. It contains only preprocessor constants, with no executable functions, types, storage definitions, or include directives. The public surface is the set of `#define` macros mapping hardware register fields to bit shifts and masks.

The chunk contains 2140 `#define` lines. Each register field normally appears as a pair:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for the field.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the field.

## APIs And Exports

The exported API is macro-only and intended for C code that programs AMD GPU registers. Consumers can combine masks and shifts with register read/modify/write helpers elsewhere in the driver.

Major register families visible in this slice:

- TCP tail definitions: `TCP_GATCL1_DSM_CNTL`, `TCP_CNTL2`, `TCP_UTCL1_CNTL1`, `TCP_UTCL1_CNTL2`, `TCP_UTCL1_STATUS`, `TCP_PERFCOUNTER_FILTER`, and `TCP_PERFCOUNTER_FILTER_EN`.
- `gc_gdspdec` GDS definitions: per-VMID GDS base/size, GWS VMID ranges, OA VMID ranges, GWS reset registers, OA reset registers, GDS enhance controls, CGPG restore, and context-switch counters for CS/GFX/VS/PS/GS paths.
- `gc_rasdec` RAS signature definitions: control, mask, and unit signatures for SX, DB, PA, VGT, SQ, SC, IA, SPI, TA, TD, CB, and BCI.
- `gc_gfxdec0` graphics state definitions: DB render/depth/stencil controls, HTILE and depth/stencil base addresses, PA scissor/window/viewport registers, CB target/shader/blend/DCC controls, CP context identifiers, TA base address fields, VGT primitive restart index, PA clip viewport scale/offset registers, user clip plane registers, and SPI pixel-shader input controls.

Repeated indexed macro groups define homogeneous register arrays:

- `GDS_VMID0_BASE` through `GDS_VMID15_SIZE`.
- `GDS_GWS_VMID0` through `GDS_GWS_VMID15`.
- `GDS_OA_VMID0` through `GDS_OA_VMID15`.
- `GDS_*_CTXSW_CNT0` through `CNT3` for multiple shader/compute stages.
- `PA_SC_VPORT_SCISSOR_0_*` through `PA_SC_VPORT_SCISSOR_15_*`.
- `PA_SC_VPORT_ZMIN_0` through `PA_SC_VPORT_ZMAX_15`.
- `PA_CL_VPORT_{XSCALE,XOFFSET,YSCALE,YOFFSET,ZSCALE,ZOFFSET}` for viewport 0 through 15.
- `PA_CL_UCP_0_*` through `PA_CL_UCP_5_*`.
- `SPI_PS_INPUT_CNTL_0` through the partial `SPI_PS_INPUT_CNTL_19` group.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative:

1. A short TCP register tail continues from the previous chunk.
2. The `gc_gdspdec` address block defines GDS VMID allocation, resource reset, reset masks, and context-switch counter field macros.
3. The `gc_rasdec` block defines RAS signature register field macros.
4. The `gc_gfxdec0` block defines graphics pipeline state fields for DB, PA, CB, CP, TA, VGT, and SPI.

The ordering matters only for human/generated organization and for merge reviewers; preprocessor consumers can reference any macro after including the whole header.

## State And Data Model

The state modeled by this chunk is hardware register state, not C process state.

- TCP fields model cache, UTCL1/GPUVM response, invalidation, snoop, fragment, status, and performance-counter filter controls.
- GDS fields model per-VMID memory windows, global wave sync and ordered-append resources, reset controls, compute wave ID limits, clock/power enhancement bits, context-switch counters, and restore metadata.
- RAS fields expose signature capture/masking fields used for reliability/error analysis across graphics units.
- DB fields model depth, stencil, HTILE, render overrides, clear values, compression/decompression behavior, and depth/stencil memory base addresses.
- PA/SC/CL fields model screen/window/clip/viewport scissors, edge rules, raster configuration, viewport depth ranges, viewport transforms, and user clip plane coefficients.
- CB fields model color target write masks, shader export masks, blend constants, and DCC compression policy controls.
- SPI pixel shader input fields model attribute offset/default/flat-shade/cylindrical-wrap/point-sprite/duplication/FP16 interpolation and validity bits.

Many macros use full-width masks such as `0xFFFFFFFFL` for payload registers that are interpreted as fixed-point, floating-point, address, or index values by hardware rather than by this header.

## Dependencies

This chunk has no direct C include dependencies. Its correctness depends on alignment with:

- The companion register offset header for GC 9.2.1, which supplies register addresses with matching names.
- Driver helper macros/functions that apply `*_MASK` and `*__SHIFT` fields when composing register values.
- ASIC register specifications used to generate this file.
- Adjacent chunks of the same header, because this chunk begins and ends inside larger register-definition sequences.

The macro naming convention is the primary dependency contract. Code elsewhere expects exact names, including indexed suffixes and double-underscore field separators.

## Risks

- Manual edits are high risk. A wrong mask or shift can silently program the wrong hardware bit and cause GPU hangs, invalid memory behavior, rendering corruption, or broken power/performance tuning.
- Boundary splits are risky for generated headers. This chunk starts in the middle of `TCP_GATCL1_DSM_CNTL` and ends in the middle of `SPI_PS_INPUT_CNTL_19`; merged research must not treat this chunk as a complete semantic file section.
- Repeated indexed groups are easy to corrupt mechanically. Off-by-one suffixes in VMID, viewport, context-switch counter, or SPI input-control groups would compile cleanly but target the wrong register field.
- Many fields are reserved, spare, or unused masks. Consumers must preserve reserved-bit behavior according to the hardware spec and should avoid assuming writable semantics from the existence of a mask macro.
- Hex literals use an `L` suffix and are intended as unsigned bit patterns in register programming contexts. Call sites must avoid sign-extension or width assumptions when composing 32-bit values.

## Unresolved Cross-Chunk References

- Lines 14612-14616 are only the tail of `TCP_GATCL1_DSM_CNTL`; the first shift macro for `SEL_DSM_TCP_GATCL1_IRRITATOR_DATA_A0` and the register comment appear in the previous chunk.
- `SPI_PS_INPUT_CNTL_19` is incomplete at the end of this chunk. Only `OFFSET`, `DEFAULT_VAL`, and `FLAT_SHADE` shifts are visible by line 17192; the remaining shifts and masks must be in the next chunk.
- Earlier chunks likely contain the start of the TCP address block and other TCP registers needed to understand the full TCP macro family.
- Later chunks likely continue the SPI pixel-shader input-control sequence and subsequent `gc_gfxdec0` register definitions.
- This chunk exposes masks only; corresponding register address macros and any semantic helper functions are outside this file or outside this line range.


### chunk_8bd7ce01ee48_0008 lines 17193-19595

# Chunk Research: chunk_8bd7ce01ee48_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`
Line range: 17193-19595

## Scope

This chunk is a generated-style AMD GC 9.2.1 shader/header register mask section. It contains only C preprocessor constants: `#define` entries for bit-field shifts and masks, separated by `//REGISTER_NAME` comments. There are no functions, structs, includes, runtime branches, or data definitions with storage.

The slice starts mid-register at `SPI_PS_INPUT_CNTL_19__CYL_WRAP__SHIFT` and ends mid-register at `CB_COLOR2_ATTRIB2__MIP0_HEIGHT_MASK`. Within the requested range there are 2,173 `#define` entries spanning 230 visible register prefixes.

## APIs And Macro Surface

The exposed API is the macro namespace consumed by AMDGPU register programming code. Each register field usually appears as a pair:

- `REGISTER__FIELD__SHIFT`: bit offset of the field.
- `REGISTER__FIELD_MASK`: bit mask for the field in the register value.

Major macro groups in this chunk:

- Pixel shader input interpolation/control: `SPI_PS_INPUT_CNTL_19` through `SPI_PS_INPUT_CNTL_31`, `SPI_PS_INPUT_ENA`, `SPI_PS_INPUT_ADDR`, `SPI_INTERP_CONTROL_0`, `SPI_PS_IN_CONTROL`, `SPI_BARYC_CNTL`, `SPI_TMPRING_SIZE`, and shader position/Z/color format registers.
- Shader export and blend optimization: `SX_PS_DOWNCONVERT`, `SX_BLEND_OPT_EPSILON`, `SX_BLEND_OPT_CONTROL`, and `SX_MRT0_BLEND_OPT` through `SX_MRT7_BLEND_OPT`.
- Color blend controls: `CB_BLEND0_CONTROL` through `CB_BLEND7_CONTROL`, plus `CB_COLOR_CONTROL`.
- Primitive assembly, clipping, setup, tessellation, geometry, streamout, and draw control: many `VGT_*`, `PA_CL_*`, `PA_SU_*`, `PA_SC_*`, `IA_ENHANCE`, and `WD_ENHANCE` masks.
- Depth/stencil/DB controls: `DB_DEPTH_CONTROL`, `DB_EQAA`, `DB_SHADER_CONTROL`, `DB_HTILE_SURFACE`, `DB_SRESULTS_COMPARE_STATE0/1`, `DB_PRELOAD_CONTROL`, and `DB_ALPHA_TO_MASK`.
- Multisample/scissor sample configuration: `PA_SC_AA_CONFIG`, centroid priority registers, `PA_SC_AA_SAMPLE_LOCS_PIXEL_*`, and AA mask registers.
- Render-target color-buffer descriptors: complete `CB_COLOR0_*` and `CB_COLOR1_*` base, view, info, attrib, DCC, CMASK, FMASK, clear word, and base extension masks; the start of `CB_COLOR2_BASE`, `CB_COLOR2_BASE_EXT`, and `CB_COLOR2_ATTRIB2`.

Representative high-width address/value fields in this chunk use full-register masks such as `0xFFFFFFFFL` for base addresses, immediate data, copy state, draw sizes, polygon offset float payloads, and clear words. Extended address registers generally expose low 8-bit extension masks such as `0x000000FFL`.

## Control Flow

There is no executable control flow in this chunk. Any effective control flow is external: driver code selects registers, combines field values with the `*_SHIFT` and `*_MASK` constants, then emits packets or MMIO writes elsewhere.

The macros do encode hardware control choices that affect later pipeline behavior:

- SPI input macros control pixel shader attribute validity, defaults, flat shading, duplication, FP16 interpolation mode, and point-sprite/cylindrical wrapping for some input slots.
- SX and CB blend macros control down-conversion, blend optimization decisions, MRT blend equations, blend factors, and logic operations.
- VGT/PA macros configure primitive topology paths, tessellation/geometry shader stages, viewport transform and clipping, line/point/rasterization modes, streamout, and draw initiators.
- DB macros configure depth/stencil tests, Z export behavior, EQAA/sample count, HTILE behavior, and alpha-to-mask.
- CB color target macros configure render-target addresses, view slices, format/type/swap, DCC/CMASK/FMASK compression metadata, and clear color words.

## State

No local state is declared. The persistent state represented here is hardware register bit layout. The macro naming convention ties each field to a register and therefore to GPU pipeline state programmed outside this header.

Important state domains visible in this range:

- SPI pixel shader input state for input slots 19-31 and aggregate input enable/address bitmaps.
- Shader output/export state including position, Z, and color formats.
- Blend and render target state for up to 8 MRT blend controls and the first two color targets.
- Rasterizer, clipper, primitive assembly, tessellation, geometry, streamout, and NGG-related state.
- Depth/stencil and sample/rasterization state.
- Color-buffer compression/addressing state: base addresses, base extensions, DCC, CMASK, FMASK, slice/mip views, format metadata, and clear values.

## Dependencies

This header chunk depends on the surrounding generated register header contract:

- Register address macros are expected to live in companion `*_offset.h` or adjacent generated headers; this chunk supplies field shifts and masks only.
- Consumers must include this header before using the macro constants and must use integer types wide enough for 32-bit masks.
- The `L` suffix on mask constants follows the generated kernel-header style; callers must avoid sign-sensitive assumptions for masks with bit 31 set, such as `0x80000000L`.
- Correct use depends on AMD GC 9.2.1 hardware semantics documented outside this source file. The names identify fields, but enumerated values for many fields are not defined in this chunk.

## Risks

- Boundary truncation: the chunk begins after the initial `SPI_PS_INPUT_CNTL_19` comment and its first fields (`OFFSET`, `DEFAULT_VAL`, `FLAT_SHADE`) and ends before the remaining `CB_COLOR2_ATTRIB2` masks and subsequent `CB_COLOR2_*` registers. A merged per-file view must include adjacent chunks for complete register definitions.
- Generated macro consistency is critical. A wrong shift or mask silently corrupts hardware programming; there are no local compile-time checks tying masks to shifts.
- Some register families are repetitive (`CB_BLEND0_CONTROL` through `CB_BLEND7_CONTROL`, AA sample location blocks, MRT blend opt blocks). Copy-generation errors could affect only one instance and be difficult to spot manually.
- Full-width masks and high-bit masks can interact poorly with signed `long` assumptions on unusual build targets, although Linux kernel targets normally handle these generated constants as intended.
- Several fields control compression, DCC, FMASK/CMASK, HTILE, and rasterization. Misprogramming them can cause rendering corruption, GPU faults, or hangs, but this chunk does not contain the code that validates field values.
- Many fields have hardware-specific enumerations implied by field width only. This chunk does not define legal enum values or cross-field constraints, so consumers must rely on other AMDGPU code or hardware docs.

## Unresolved Cross-Chunk References

- `SPI_PS_INPUT_CNTL_19` is incomplete at the start of this chunk. Lines before 17193 contain the register comment and initial shift definitions for `OFFSET`, `DEFAULT_VAL`, and `FLAT_SHADE`.
- `SPI_PS_INPUT_CNTL_18` and earlier input control slots precede this range and are needed to confirm pattern consistency across all PS input controls.
- `CB_COLOR2_ATTRIB2` is incomplete at the end of this chunk. Lines after 19595 contain at least the remaining `MIP0_WIDTH_MASK` and `MAX_MIP_MASK`, and likely the rest of the `CB_COLOR2_*` render-target family.
- Complete color target coverage likely continues with `CB_COLOR2_*` through higher MRT slots in later chunks; this chunk fully covers only `CB_COLOR0_*` and `CB_COLOR1_*`.
- Register address definitions, enum values, and call sites that use these masks are outside this chunk and are required to determine actual programming sequences and validation logic.


### chunk_6360141dc4d1_0009 lines 19596-22313

# Chunk Research: chunk_6360141dc4d1_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`
Line range: 19596-22313

## Scope

This chunk is a generated AMD GC 9.2.1 register field header fragment. It contains only C preprocessor constants: field `__SHIFT` offsets and `_MASK` bit masks for memory-mapped GPU registers. There are no functions, structs, enums, storage definitions, branches, loops, or direct register writes in this range.

The range contains 2,105 `#define` entries: 1,053 shift constants and 1,052 mask constants. It starts in the middle of `CB_COLOR2_ATTRIB2` and ends in the middle of `CPF_PERFCOUNTER1_SELECT`.

## APIs And Exports

The exported surface is a macro API consumed by AMDGPU kernel code and related generated register headers. Callers combine these constants with register addresses from companion `*_d.h` headers and helper macros from AMDGPU register access code.

Visible macro naming pattern:

- `<REGISTER>__<FIELD>__SHIFT` gives the least-significant bit index for a register field.
- `<REGISTER>__<FIELD>_MASK` gives the field mask in the raw 32-bit register value.
- One-bit and full-width fields are represented the same way as multi-bit fields.

Major register groups exported in this slice:

- Color buffer target registers for `CB_COLOR2` through `CB_COLOR7`, including base addresses, surface attributes, view/mip selection, format/blend/compression info, DCC control, CMASK/FMASK addresses, clear words, and DCC base registers.
- `gc_gfxudec` command processor and graphics user data/status registers, including EOP/fence completion addresses, primitive/pipe statistics, scratch registers, append/atomic/GDS pre-op registers, semaphore wait/signaling addresses, DMA control and command fields, coherency controls, IB/ring offsets and buffer sizes, metadata/draw/dispatch/index addresses, VGT/IA/PA/SQ/SQC/GDS/SPI controls, and thread trace controls.
- `gc_perfddec` performance counter readback registers across CPG, CPC, CPF, GRBM, WD, IA, VGT, PA_SU, PA_SC, SPI, SQ, SX, GDS, TA, TD, TCP, TCC, TCA, CB, DB, RLC, and RMI blocks.
- `gc_utcl2_atcl2pfcntrdec` ATC L2 performance counter low/high register field constants.
- `gc_utcl2_vml2prdec` MC VM L2 performance counter low/high register field constants.
- Start of `gc_perfsdec` performance counter select registers for CPG, CPC, and CPF.

## Control Flow

There is no runtime control flow in this chunk. The generated constants influence runtime control flow indirectly when included by C code that constructs register values, decodes status fields, enables counters, configures DMA, polls completion/status bits, or programs graphics pipeline state.

The file order is meaningful for human/generator traceability, not execution. It follows register block comments such as `// addressBlock: gc_gfxudec`, then emits the fields for registers in that address block.

## State Model

No C state is stored here. The constants describe hardware state layout:

- `CB_COLORn_*` fields describe render target state for color buffers 2-7. Examples include base addresses split across low/ext registers, mip dimensions, slice ranges, pixel format, numeric type, component swap, fast clear, DCC enablement, CMASK/FMASK/DCC bases, and clear values.
- `CP_*` fields describe command processor-visible memory addresses, fences, scratch storage, DMA source/destination/control words, coherency request controls, indirect buffer positions, and completion status.
- `VGT`, `IA`, `PA`, `SQ`, `SQC`, `SPI`, `GDS`, `DB`, and related prefixes describe graphics pipeline control/status fields and counters.
- `*_PERFCOUNTER*_LO/HI` fields describe 32-bit low/high halves of performance counter values; some high registers also include compare or selector fields depending on block.
- `*_PERFCOUNTER*_SELECT*` fields describe event selection, SPM mode, and counter mode packing for performance monitoring.

Every macro assumes a 32-bit register word unless it represents an address half or full-width value field. Many address fields are named `BASE_256B`, indicating the stored value is 256-byte granularity rather than a byte address.

## Dependencies

This chunk depends on consumers knowing the matching register addresses and access helpers outside this file. The masks and shifts are insufficient by themselves: they must be paired with generated register offset headers, AMDGPU `RREG32`/`WREG32`-style accessors, packet-building code, or bitfield helper macros.

Implicit dependencies include:

- Generated ASIC register naming conventions shared across AMDGPU headers.
- Hardware documentation or generated source data for GC 9.2.1 register layouts.
- Companion chunks of this same file for earlier and later register definitions that are cut by this chunk boundary.
- Driver code that treats `L`-suffixed constants as register-width masks and combines them with unsigned integer operations.

## Risks

- Boundary incompleteness: this range starts after the first three `CB_COLOR2_ATTRIB2` shift constants and the `MIP0_HEIGHT_MASK`, so a reader of only this chunk sees an incomplete register definition.
- Boundary incompleteness: this range ends before the remaining masks for `CPF_PERFCOUNTER1_SELECT`, so the select-register definition is incomplete here.
- Copy/generator drift risk is high because many `CB_COLORn` groups are repeated with only the color target index changed. A single wrong mask or shift would silently program the wrong hardware bits.
- Register address/base macros are not visible here. Consumers must not infer offsets from this header; these are field definitions only.
- Mask and shift constants do not encode valid enumerated values. Callers still need valid field value domains for formats, swizzle modes, counter events, DMA command modes, coherency actions, and thread trace settings.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` must be handled with the unsigned width expected by the existing driver helpers to avoid signedness surprises in ad hoc code.
- Several registers describe addresses split into low/high or base/ext fields. Incorrect recombination or forgetting granularity such as `BASE_256B` can create invalid GPU addresses.

## Unresolved Cross-Chunk References

- Lines before 19596 define the beginning of `CB_COLOR2_ATTRIB2`, specifically the comment, `MIP0_HEIGHT`, `MIP0_WIDTH`, `MAX_MIP` shifts, and `MIP0_HEIGHT_MASK`.
- Later chunks after 22313 define the rest of `CPF_PERFCOUNTER1_SELECT`, including `SPM_MODE_MASK`, `CNTR_MODE1_MASK`, and `CNTR_MODE0_MASK`, then continue into `CPF_PERFCOUNTER0_SELECT1` and more performance select registers.
- Earlier chunks likely define `CB_COLOR0` and `CB_COLOR1` equivalents. This chunk shows the repeated pattern for color targets 2-7 but not the full render-target series.
- Companion generated address headers, likely adjacent `gc_9_2_1_d.h` or similar files, are needed to bind these field macros to actual register offsets.
- Driver code using these macros is outside the chunk, so actual write/read ordering, lock requirements, reset sequencing, and ASIC feature guards cannot be verified from this fragment alone.


### chunk_1595fa0e44c0_0010 lines 22314-24761

# Chunk Research: chunk_1595fa0e44c0_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`
Line range: 22314-24761

## Scope

This chunk is a generated-style slice of the AMD GC 9.2.1 shift/mask header. It contains C preprocessor constants only: `__SHIFT` values and pre-positioned `_MASK` values for fields in graphics-core hardware registers. There are no functions, structs, enums, variables, branches, loops, or executable statements in this range.

The requested range contains 2,156 `#define` lines and 286 visible register/address-block comments. It starts inside the already-open `CPF_PERFCOUNTER1_SELECT` group and ends inside the `RLC_GPM_INT_FORCE_TH0` group.

Major visible areas:

- CP, CPF, CPG, CPC, GRBM, WD, IA, VGT, PA, SPI, SQ, SX, GDS, TA, TD, TCP, TCC, TCA, CB, DB, RMI, ATC L2, and MC VM L2 performance-counter selection/control fields.
- RLC SPM perfmon ring, segment, mux-select, sample-delay, memory-client, interrupt, and global control fields.
- `gc_utcl2_atcl2pfcntldec`, `gc_utcl2_vml2pldec`, and the beginning of `gc_rlcpdec` address-block comments.
- RLC control/status/safe-mode, memory sleep, SMU/RLCV communication, timers, load balancing, clock counting, power gating, clock gating, SERDES access, scratch/general-purpose, and logging fields.

## API Surface

The exported API is the macro namespace consumed by AMDGPU register-access code:

- `<REGISTER>__<FIELD>__SHIFT` gives the starting bit position for a register field.
- `<REGISTER>__<FIELD>_MASK` gives the already-shifted bit mask for that field.

Performance monitor groups dominate the first half of the chunk. Common layouts include:

- `*_PERFCOUNTER*_SELECT` fields for event selection and counter mode. Many blocks pack `PERF_SEL`/`CNTR_SEL` at bits `0x0` and `0xa`, `CNTR_MODE` or `SPM_MODE` around bit `0x14`, and `PERF_MODE*` or `CNTR_MODE*` fields at bits `0x18` and `0x1c`.
- `*_PERFCOUNTER*_SELECT1` fields that expose secondary event selectors, commonly `PERF_SEL2`, `PERF_SEL3`, `PERF_MODE3`, and `PERF_MODE2`.
- SQ counter selectors `SQ_PERFCOUNTER0_SELECT` through `SQ_PERFCOUNTER15_SELECT`, with `SQC_BANK_MASK`, `SQC_CLIENT_MASK`, `SPM_MODE`, `SIMD_MASK`, and `PERF_MODE`.
- Window, latency, and filter registers such as `CPF_TC_PERF_COUNTER_WINDOW_SELECT`, `CPG_TC_PERF_COUNTER_WINDOW_SELECT`, `CPF/CPG/CPC_LATENCY_STATS_SELECT`, `CB_PERFCOUNTER_FILTER`, and `SPI_PERFCOUNTER_BINS`.
- UTCL2 performance blocks: `ATC_L2_PERFCOUNTER0/1_CFG`, `ATC_L2_PERFCOUNTER_RSLT_CNTL`, `MC_VM_L2_PERFCOUNTER0_CFG` through `MC_VM_L2_PERFCOUNTER7_CFG`, and `MC_VM_L2_PERFCOUNTER_RSLT_CNTL`.

RLC-oriented APIs in the latter part expose:

- SPM ring programming: `RLC_SPM_PERFMON_CNTL`, ring base low/high, ring size, segment size, mux-select address/data, ring read pointer, segment threshold, sample delay maximum, and per-block sample-delay registers.
- RLC perfmon and IOV perf counter access: `RLC_PERFMON_*`, `RLC_PERFCOUNTER0/1_SELECT`, and `RLC_GPU_IOV_PERF_CNT_*`.
- Core RLC controls and status: `RLC_CNTL`, `RLC_STAT`, `RLC_SAFE_MODE`, `RLC_RLCV_SAFE_MODE`, `RLC_SMU_SAFE_MODE`, `RLC_RLCV_COMMAND`, and `SMU_RLC_RESPONSE`.
- Timers, counters, and clocks: `RLC_GPM_TIMER_INT_0` through `_3`, `RLC_GPM_TIMER_CTRL`, `RLC_GPM_TIMER_STAT`, reference timestamp registers, GPU clock count registers, `RLC_CLK_COUNT_*`, and `RLC_CAPTURE_GPU_CLOCK_COUNT`.
- Power and clock management: `RLC_MEM_SLP_CNTL`, `RLC_MGCG_CTRL`, `RLC_PG_CNTL`, `RLC_CGTT_MGCG_OVERRIDE`, `RLC_CGCG_CGLS_CTRL`, `RLC_CGCG_RAMP_CTRL`, `RLC_AUTO_PG_CTRL`, and power-gating masks/status/delay fields.
- SERDES and scratch/logging access: `RLC_SERDES_*`, `RLC_GPM_GENERAL_0` through `_7`, `RLC_GPM_SCRATCH_ADDR/DATA`, `RLC_GPM_LOG_SIZE`, `RLC_GPM_LOG_CONT`, and the boundary-started `RLC_GPM_INT_FORCE_TH0`.

These macros are field metadata, not register offsets. The matching offset/base-index definitions live in companion GC 9.2.1 register-address headers.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is the generated register-map order:

1. Finish `CPF_PERFCOUNTER1_SELECT` masks from a group started before the chunk.
2. Define a large sequence of graphics-block performance monitor field masks and shifts.
3. Enter UTCL2 ATC L2 and VM L2 performance-counter address blocks.
4. Enter `gc_rlcpdec` and define RLC control/status, perfmon, power, timer, SERDES, scratch, and log field metadata.
5. Stop after the `RLC_GPM_INT_FORCE_TH0__FORCE__SHIFT` definition, before the matching mask.

Runtime sequencing is entirely in consumers. Driver code includes this header, combines these masks/shifts with offset macros, then reads or writes MMIO registers through AMDGPU register helpers. Hardware programming sequences such as enabling perfmon collection, programming SPM rings, entering RLC safe mode, sampling clock counters, or issuing SERDES reads/writes are not encoded here.

## State Model

The header itself stores no state. It names bitfields that map to mutable GPU hardware state when used by driver code:

- CP/CPC/CPF/CPG and graphics block perfmon state: selected events, secondary event selectors, counter modes, SPM modes, sample enables, result counter selection, start/stop triggers, clear bits, and enable bits.
- GRBM busy/clean user-defined mask state for graphics sub-blocks such as DB, CB, VGT, TA, SX, SPI, SC, PA, CP, IA, GDS, RLC, TC, WD, UTCL2, EA, and RMI.
- Draw-window state: object counters, high/low draw-window bounds, window masks, and disable/mode bits.
- SPM state: ring base, ring size, segment size, shader-engine and global mux-select programming windows, per-client sample delays, segment threshold, ring read pointer, memory-client attributes, and interrupt status/control.
- UTCL2 performance state: ATC L2 and MC VM L2 counter event ranges, modes, enable/clear bits, result selection, triggers, clear-all, enable-any, and stop-on-saturate behavior.
- RLC engine state: enable/step/retry/cache-disable controls, busy/status flags, safe-mode command/message/response fields, RLC/SMU/RLCV command exchange, memory sleep delays, GPM timers, load-balance counters, thread reset/priority/enable fields, microcode flags, and firewall violation address capture.
- Power/clock state: MGCG/CGCG/CGLS controls, power-gating requests/status/delays, CU mask state, clock counter run/reset/sample bits, and valid/resync status bits.
- SERDES state: read pending, read master index, read data windows, write masks, write control/data, CU and non-CU busy masks, and SRBM override controls.

Because these values correspond to hardware registers, state changes depend on consumer reads/writes and hardware side effects. The macros alone do not indicate read-only, write-one-to-clear, latch, timeout, or synchronization semantics.

## Dependencies

Direct compile-time dependencies are minimal: this range depends only on the C preprocessor and on consumers using the exact generated macro names. Important external dependencies are:

- Companion GC 9.2.1 offset/base-index headers that define `mm<REGISTER>` addresses corresponding to these field names.
- AMDGPU register helper macros/functions that combine an offset with a `__SHIFT` and `_MASK` pair to compose or decode MMIO values.
- Perfmon/SPM implementation code that knows valid event IDs, counter modes, start/stop trigger values, ring layout, and sample sequencing for CP, graphics blocks, UTCL2, and RLC.
- RLC control and power-management code that knows the safe order for RLC safe-mode handshakes, GPM timer use, clock/power-gating controls, SERDES read/write commands, and SMU/RLC message exchange.
- The upstream hardware register database or AMD hardware documentation, which is the source of truth for whether repeated block layouts and reserved masks are correct.

No Linux kernel functions, local C symbols, standard-library APIs, or runtime helpers are invoked directly by this chunk.

## Risks And Invariants

- Boundary incompleteness: line 22314 starts after the `CPF_PERFCOUNTER1_SELECT` comment and its earlier shift/mask definitions, so this chunk only contains the final three masks for that register. Line 24761 ends before `RLC_GPM_INT_FORCE_TH0__FORCE_MASK`.
- Shift/mask pairing is the core invariant. Complete fields should have both `__SHIFT` and `_MASK` definitions with matching register and field names; boundary groups must be resolved with neighboring chunks.
- Repetition risk is high. Many performance-counter groups differ only by block name, instance number, or selector width. A copied or generated error could silently route a counter to the wrong event or corrupt a neighboring selector.
- Width variation is significant. Similar-looking `PERF_SEL` fields use different masks, including 8-bit, 9-bit, and 10-bit selections. Consumers cannot assume a single perf-counter selector width across blocks.
- High-bit and full-width masks are common, including `0x80000000L` and `0xFFFFFFFFL`. Consumers should use unsigned register-width types to avoid sign-extension or truncation surprises.
- Several macros describe side-effect-prone fields such as `CLEAR`, `ENABLE`, `CLEAR_ALL`, `STOP_ALL_ON_SATURATE`, safe-mode `CMD`, SERDES `WRITE_COMMAND`/`READ_COMMAND`, clock-counter sample/reset bits, and interrupt status/control bits. The header does not encode whether fields are self-clearing, read-only, write-one-to-clear, or require polling.
- Reserved fields are exposed as named masks in many RLC registers. Consumers should avoid writing arbitrary values into reserved bits unless existing driver code intentionally preserves or programs them.
- Global macro namespace risk: including this ASIC-specific header alongside another ASIC-family shift/mask header with overlapping register names could cause redefinition conflicts or wrong field layouts.

## Unresolved Cross-Chunk References

- The beginning of `CPF_PERFCOUNTER1_SELECT` is before line 22314; previous chunk context is required for its register comment and `CNTR_SEL0`, `CNTR_SEL1`, `SPM_MODE`, `CNTR_MODE1`, and `CNTR_MODE0` shift definitions plus the first selector masks.
- The matching `RLC_GPM_INT_FORCE_TH0__FORCE_MASK` follows line 24761, along with `RLC_GPM_INT_FORCE_TH1` and later RLC SRM/control definitions.
- Address-offset definitions are outside this `_sh_mask` file and must be correlated with the companion GC 9.2.1 offset header for real MMIO access.
- Valid perfmon event IDs and legal mode values are not visible here; they must be resolved from hardware documentation or AMDGPU perfmon/SPM consumer code.
- RLC safe-mode, SMU message, power-gating, clock-count, SERDES, and SPM-ring programming sequences are not visible in this header and must be checked in RLC/AMDGPU implementation source files.


### chunk_3e2be57d1ea5_0011 lines 24762-27140

# Chunk Research: chunk_3e2be57d1ea5_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`
Line range: 24762-27140

## Scope

This chunk is a data-only slice of the generated AMD GC 9.2.1 shader-mask header. It contains C preprocessor constants for hardware register bitfield shifts and masks. There are no functions, structs, enums, inline helpers, executable statements, or include-guard transitions visible in this range.

The range starts inside the `RLC_GPM_INT_FORCE_TH0` field group: line 24762 is only the `FORCE_MASK`, while that register's comment and `FORCE__SHIFT` macro are just before this chunk. It then covers a large set of RLC save/restore, UTCL1, interrupt, semaphore, SMU, clock-count, and power-control register field definitions. The chunk crosses into the `gc_pwrdec` address block at line 25325 and covers most of the repeated `CGTS_CU0` through `CGTS_CU15` clock/power control families. It ends in the middle of `CGTS_CU15_TCPI_CTRL_REG`: visible lines include shifts through `TCPI_LS_OVERRIDE__SHIFT`, while the remaining shift and mask macros are after the requested range.

The requested range contains 2,177 visible `#define` lines. The only visible address-block marker is `gc_pwrdec`.

## APIs And Data Defined

The public API surface is the macro namespace exported by this generated header. Consumers use names of the form:

- `<REGISTER>__<FIELD>__SHIFT` for the low bit position of a field.
- `<REGISTER>__<FIELD>_MASK` for the field mask in the register word.

These macros pair with register offsets from the matching GC 9.2.1 offset header. Driver code normally reaches them through AMDGPU field helpers and register access helpers that token-paste register and field names into these generated macro names.

Major visible macro families:

- `RLC_GPM_INT_FORCE_TH0/TH1`, `RLC_GPM_INT_STAT_TH0`, `RLC_SPARE_INT*`, `RLC_RLCV_SPARE_INT*`, and `RLC_CP_EOF_INT*`: RLC interrupt force/status/count and spare interrupt fields.
- `RLC_SRM_*`: SRM enable/control, ARAM/DRAM address and data windows, GPM/RLCV command and FIFO status fields, index-control address/data slots 0-7, busy status, and GPM abort.
- `RLC_CSIB_*`, `RLC_SMU_COMMAND`, `RLC_SMU_ARGUMENT_1` through `RLC_SMU_ARGUMENT_4`, and `RLC_SMU_CLK_REQ`: command/argument/address/length fields for RLC interactions with SMU or related command buffers.
- `RLC_CP_SCHEDULERS`, `RLC_GPM_GENERAL_8` through `RLC_GPM_GENERAL_15`, `RLC_R2I_CNTL_0` through `RLC_R2I_CNTL_3`, and `RLC_DS_CNTL`: full-width scratch/general data fields and scheduler/deep-sleep control fields.
- `RLC_GPM_UTCL1_CNTL_0` through `RLC_GPM_UTCL1_CNTL_2`, `RLC_SPM_UTCL1_CNTL`, `RLC_PREWALKER_UTCL1_CNTL`, and `RLC_PREWALKER_UTCL1_TRIG`: UTCL1 retry timer, drop/bypass/invalidate, fragment-limit, snoop, dirty-VMID, trigger, VMID, permission, and ready fields.
- `RLC_UTCL1_STATUS`, `RLC_UTCL1_STATUS_2`, `RLC_SPM_UTCL1_ERROR_*`, and `RLC_GPM_UTCL1_TH0/TH1/TH2_ERROR_*`: UTCL1 fault/retry/PRT status, UTCL1 ID, client ID, VMID, address, and retry-address fields.
- `RLC_LB_THR_CONFIG_1` through `RLC_LB_THR_CONFIG_4`, `RLC_LBPW_CU_STAT`, `RLC_UTCL2_CNTL`, `RLC_DSM_TRIG`, `RLC_CPG_STAT_INVAL`, and GPU clock-count capture pairs: threshold/config/status and clock accounting fields.
- `RLC_CGCG_CGLS_CTRL_3D` and `RLC_CGCG_RAMP_CTRL_3D`: 3D CGCG/CGLS control fields for enablement, delay, hysteresis, and ramp timing.
- `CGTS_SM_CTRL_REG`, `CGTS_RD_CTRL_REG`, `CGTS_RD_REG`, `CGTS_TCC_DISABLE`, and `CGTS_USER_TCC_DISABLE`: `gc_pwrdec` shader-module power control, debug/readback selectors, read-data, and TCC disable masks.
- `CGTS_CU0` through `CGTS_CU15` repeated per-CU control families: `SP0_CTRL_REG`, `LDS_SQ_CTRL_REG`, `TA_SQC_CTRL_REG`, `SP1_CTRL_REG`, `TD_TCP_CTRL_REG`, and `TCPI_CTRL_REG`. These expose clock/power override fields for SP, LDS, SQ, TA, SQC, TD, TCPF, and TCPI sub-blocks, including override, busy-override, light-sleep override, and SIMD-busy override bits.

## Control Flow

There is no runtime control flow in this chunk. The ordering is generated declaration order grouped by hardware register, with a transition from RLC-related registers to the `gc_pwrdec` block.

The typical consuming flow is indirect:

1. GC 9.2.1 code includes `gc_9_2_1_offset.h` and `gc_9_2_1_sh_mask.h`.
2. Driver code selects a register offset, then uses generated mask/shift names directly or through helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, or SOC15 field-write helpers.
3. The helper combines the caller's value with the field's `_MASK` and `__SHIFT` constants.
4. The resulting value is used in MMIO reads/writes or golden-register programming against GC hardware.

Because all definitions are compile-time constants, this chunk affects runtime behavior only through later code that consumes these values. A bad constant would compile normally but program or decode the wrong hardware bits.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe bit layout for mutable hardware state owned by RLC, UTCL1/UTCL2, SMU-facing RLC command paths, GPU clock-count capture logic, CGCG/CGLS controls, and `gc_pwrdec` CU power-gating/clock-gating control registers.

Visible hardware state represented by this slice includes:

- SRM memory-window state for ARAM/DRAM and indexed save/restore data.
- RLC command, status, interrupt, semaphore, spare, and scheduler-visible state.
- UTCL1 control and fault/error reporting state, including VMIDs, client IDs, retry/fault/PRT flags, and address halves.
- Prewalker trigger, address, and size state for UTCL1 prewalk behavior.
- Deep-sleep, clock-count capture, SMU command/argument, CPG invalidation, and clock-request state.
- Per-CU graphics power-decoder controls for shader and cache sub-block light sleep, busy overrides, SIMD-busy overrides, and readback/debug selectors.

The header does not encode access policy. Some fields are likely control bits, some are status/readback bits, and some may be write-one-to-clear or latched by hardware, but those semantics must come from hardware documentation and the consuming driver code.

## Dependencies

- Direct in-tree includes for this exact header are `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_inc.h` and `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_1.c`.
- The matching register-offset dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_offset.h`; this chunk supplies field layouts while the offset header supplies register addresses.
- The macro API depends on AMDGPU helper conventions such as `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32_FIELD15`, SOC15 register-offset helpers, and direct mask usage. These helpers require exact generated names and suffixes.
- Broader GC 9 code uses many same-named fields from this register-map family, for example `gfx_v9_0.c` uses `RLC_SRM_CNTL`, `RLC_SRM_ARAM_ADDR/DATA`, `RLC_SRM_INDEX_CNTL_ADDR/DATA`, and `RLC_GPM_UTCL1_CNTL_*` in SRM setup and golden-register programming.
- Hardware meaning depends on AMD GC 9.2.1 register specifications that are not present in this chunk. Reset values, legal enum values, side effects, and read/write permissions cannot be derived from these macro definitions alone.

## Risks And Invariants

- The main invariant is generated register-map fidelity. Manual edits to any shift or mask can silently corrupt hardware programming while leaving C compilation unaffected.
- Shift/mask pairs must stay consistent. For example, single-bit enables such as `SRM_ENABLE`, `AUTO_INCR_ADDR`, `VALID`, and `CAPTURE` must align with their one-bit masks, while multi-bit fields such as `SIZE`, `START_OFFSET`, `VMID`, `CLIENT_ID`, `TCPI`, and `SM_MODE` must keep their intended widths.
- Partial chunk boundaries are easy to misread. `RLC_GPM_INT_FORCE_TH0` is missing its comment and shift macro in this range, and `CGTS_CU15_TCPI_CTRL_REG` is missing its final two shift macros and all masks in this range.
- Repeated register families must remain numerically regular where hardware expects instance repetition: SRM index-control slots 0-7, RLC GPM UTCL1 controls 0-2, UTCL1 thread error groups TH0-TH2, SMU arguments 1-4, semaphores 0-3, GPU clock-count pairs 1-2, and CGTS CU0-CU15 sub-block controls.
- Several fields intentionally cover reserved bits. `RESERVED`, `RESERVED_16`, `RESERVED_30_29`, `RESERVED1`, and misspelled generated names such as `RESRVED` are part of the generated API and should not be normalized or removed during cleanup.
- Some field names already contain `MASK`, producing macro names like `RLC_DS_CNTL__GFX_CLK_DS_RLC_BUSY_MASK_MASK`. This is generated naming, not a duplicate suffix bug.
- Full-width `0xFFFFFFFFL` data fields are common in this chunk. Treating them as normal narrow fields or applying extra shifts would break command/data/address payload programming.
- Address and size halves use mixed widths: many LSB fields are full 32-bit, while MSB fields may expose only 16 bits or 2 bits. Consumers must combine these with the corresponding offset/header definitions and hardware alignment rules.
- Power/clock-gating override fields in `CGTS_*` registers can affect CU sub-block availability and busy detection. Incorrect read-modify-write usage could force light-sleep or busy override behavior unexpectedly, but the exact runtime consequences are outside this header.

## Unresolved Cross-Chunk References

- Lines before 24762 contain the start of `RLC_GPM_INT_FORCE_TH0`, including its register comment and `FORCE__SHIFT` macro.
- Lines after 27140 contain the rest of `CGTS_CU15_TCPI_CTRL_REG`, including `TCPI_SIMDBUSY_OVERRIDE__SHIFT`, `RESERVED__SHIFT`, and all visible masks for that register, followed by later `gc_pwrdec` clock-control groups.
- Earlier chunks contain preceding RLC GPM log/interrupt disable definitions that are adjacent to this range and may complete the interrupt-control story.
- Later chunks likely continue the `gc_pwrdec` block beyond CU TCPI controls, so this slice cannot describe the full power-decoder register map.
- Register offsets, base indexes, and absolute MMIO address construction are outside this file's line range and require `gc_9_2_1_offset.h` plus SOC15 base data.
- Runtime users for many `CGTS_*` power-control fields were not established from this chunk alone; a merged per-file or subsystem pass would need to trace whether they are directly consumed or present for generated register-map completeness.


### chunk_791546032f29_0012 lines 27141-29649

# Chunk Research: chunk_791546032f29_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`
Line range: 27141-29649

## Scope

This chunk is a middle slice of the generated AMD GC 9.2.1 shift/mask header. It contains C preprocessor constants that describe bit positions and bit masks for graphics-core registers. The range is data-only: no functions, structs, enums, inline helpers, or executable statements are defined here.

The chunk begins in the middle of `CGTS_CU15_TCPI_CTRL_REG`, immediately after earlier shift definitions from the previous chunk, then covers a large run of graphics clock-gating, virtualization, hypervisor, RLC/IOV, and CAC power/accounting register fields. It ends at the first shift macro for `GC_CAC_OVRD_TD`; the remaining `GC_CAC_OVRD_TD` shift/mask definitions are outside this requested range.

The visible slice contains 2,153 `#define` lines and 348 comment marker lines. It includes address-block markers for `gc_ea_pwrdec`, `gc_utcl2_vmsharedhvdec`, `gc_hypdec`, and `gccacind`.

## APIs And Data Defined

The API surface is the set of public preprocessor constants named like:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers use these constants with matching offset macros from `gc_9_2_1_offset.h` and register helper macros such as field extract/update helpers. The constants encode hardware register layout, not software behavior.

Major visible register families include:

- Tail of `CGTS_CU15_TCPI_CTRL_REG`: masks for TCPI select and override fields for compute unit 15.
- `CGTT_*`, `CGTX_*`, `*_CGTT_*`, and related clock-control registers: SPI, PC, BCI, VGT, IA, WD, PA, SC, SQ, SX, TD, TA, TCPI, TCI, GDS, DB, CB, TCC, TCA, CP, CPF, CPC, RLC, RMI, TCPF, GRBM, SE CAC, and GC CAC clock-gating controls.
- `SQ_ALU_CLK_CTRL`, `SQ_TEX_CLK_CTRL`, `SQ_LDS_CLK_CTRL`, `SQ_POWER_THROTTLE`, and `SQ_POWER_THROTTLE2`: shader queue clock and power-throttle controls.
- `gc_ea_pwrdec`: `GCEA_CGTT_CLK_CTRL` clock-gating control for the EA power decoder block.
- `gc_utcl2_vmsharedhvdec`: virtual-function framebuffer-size offsets, MARC base/relocation/length registers, IOMMU controls, PCIe ATS controls for PF/VF paths, UTCL2 clock gating, shared active function ID, and XGMI GPU IOV enable fields.
- `gc_hypdec`: hypervisor-accessible CP microcode address/data/checksum registers, GRBM save/restore select/data registers, CAM index/data registers, RLC GPU IOV enable/config/status/scheduler/interrupt/scratch/firmware registers, SDMA busy/status fields, SMU/RLC response fields, virtual reset request bits, and hypervisor semaphores.
- `gccacind`: GC CAC control, override select/value registers, per-block CAC weight registers, per-block accumulator registers, and per-block override registers through the start of `GC_CAC_OVRD_TD`.

Common field patterns are visible across the chunk:

- Clock-gating controls frequently define `ON_DELAY`, `OFF_HYSTERESIS`, `SOFT_STALL_OVERRIDE*`, per-core or per-group override bits, and a high-bit `REG_OVERRIDE`.
- CAC weight registers define 16-bit weight fields, often paired as `SIG0`/`SIG1`, `SIG2`/`SIG3`, or similar signal groups within one 32-bit register.
- CAC accumulator registers define either full-width `ACCUMULATOR_31_0` fields or split SQ counters with lower `ACCUMULATOR_31_0` and upper `ACCUMULATOR_39_32` fields.
- CAC override registers use `OVRRD_SELECT` plus `OVRRD_VALUE`, with field widths varying by block.
- Virtualization and hypervisor registers use bitmasks for VF enables, VF masks, active function IDs, busy/status flags, timer control/status, interrupt status/disable/force, and scheduler controls.

## Control Flow

There is no runtime control flow in this chunk. All definitions are compile-time constants.

The indirect consuming flow is:

1. A GC 9.2.1 consumer includes `gc_9_2_1_offset.h` and `gc_9_2_1_sh_mask.h`.
2. The consumer reads or writes a register using the offset macro, usually through AMDGPU/SOC15 register access helpers.
3. Field helpers combine a `__SHIFT` and `_MASK` pair to extract, clear, or insert a field value.
4. Hardware state changes only when those helpers are used by driver code to program the underlying MMIO register or indexed register.

This chunk can therefore affect runtime behavior only through later register accesses. Incorrect constants can make field extraction report wrong state, or make update helpers write the wrong bits while preserving the wrong neighboring bits.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe hardware state fields that may be read or updated by driver code.

Visible state domains include:

- Graphics clock-gating and fine-grain clock-gating state for shader, scan converter, primitive, geometry, cache, command processor, RLC, texture, depth, color, and memory-interface-related blocks.
- Shader queue power-throttle and clock-control state.
- UTCL2/VM shared hypervisor decode state, including VF framebuffer-size offsets, MARC address ranges, IOMMU and PCIe ATS controls, XGMI GPU IOV controls, and active function ID tracking.
- Hypervisor and RLC GPU IOV state, including microcode upload windows, CAM state, VF enable/mask/doorbell state, scheduler control, timer interrupts, virtual reset requests, firmware scratch access, and SDMA/SMU/RLC status paths.
- GC CAC accounting state, including block-specific control, weights, accumulators, and override select/value fields used for power or activity accounting.

Because masks overlap the hardware register values directly, the main state invariant is that each `__SHIFT` value must match the least significant bit of the paired `_MASK`, and each mask must remain within the actual hardware field width.

## Dependencies

- The matching offset definitions live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_offset.h`; this chunk does not define register addresses.
- Direct in-tree includes of this header appear in `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_1.c` and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_inc.h`.
- Consumers rely on AMDGPU register access and field helper macros such as `RREG32_SOC15`, `WREG32_SOC15`, `REG_GET_FIELD`, and related update macros. Those helpers require the exact register and field token names used here.
- The file is generated ASIC register data. The authoritative source for field layout is external to this chunk, likely the AMD register database or generation pipeline.
- Related generated GC headers for adjacent ASIC/IP versions may contain similar names, but this header is specific to GC 9.2.1 and should not be mechanically substituted from another version without checking the register database.

## Risks And Invariants

- Exact numeric fidelity is critical. A one-bit error in a mask or shift can corrupt unrelated hardware fields or misread status.
- Macro names are part of the API. Token-pasting helper macros and hand-written `REG_GET_FIELD` calls depend on exact `<REGISTER>__<FIELD>` spelling.
- The requested range is not a standalone complete header section. It starts after the first `CGTS_CU15_TCPI_CTRL_REG` shift macros and ends before the complete `GC_CAC_OVRD_TD` macro group.
- Repeated clock-gating register layouts are similar but not identical. For example, some blocks use `GRP*_OVERRIDE`, some use `CORE*_OVERRIDE`, and some include reserved or block-specific fields. Copy/paste repairs across these groups are risky.
- The `OVRRD` spelling in CAC override field names appears intentional in the generated macros. Renaming it to `OVRD` or `OVERRIDE` would break consumers.
- Many status and control masks cover VF or hypervisor paths. Misprogramming those fields can affect GPU virtualization behavior rather than only local PF state.
- CAC weight and accumulator fields often use repeated per-block layouts, but field widths vary. Validators should not assume all `WEIGHT_*` or `OVRRD_*` fields have the same width.
- Line-local chunk validation will see `GC_CAC_OVRD_TD` as incomplete and `CGTS_CU15_TCPI_CTRL_REG` as missing earlier shifts unless it accounts for adjacent chunks.

## Unresolved Cross-Chunk References

- Lines before 27141 contain the beginning of `CGTS_CU15_TCPI_CTRL_REG`, including the `TCPI`, `TCPI_OVERRIDE`, `TCPI_BUSY_OVERRIDE`, and `TCPI_LS_OVERRIDE` shift definitions.
- Lines after 29649 contain the rest of `GC_CAC_OVRD_TD`, including `OVRRD_VALUE__SHIFT` and the paired select/value masks, followed by additional CAC override and accumulator definitions.
- The absolute addresses for every register named here are unresolved without `gc_9_2_1_offset.h`.
- The driver paths that use most of these fields are outside the chunk. Only includes were confirmed locally; exact runtime call sites for each field require a broader source search across AMDGPU power, gfxhub, virtualization, RLC, and SOC15 register programming code.
- Hardware semantics for reserved fields, field reset values, side effects on write, and read-clear behavior are not present in this mask header and must be checked against the generated default headers, register docs, or consuming code.


### chunk_98e05e24bc67_0013 lines 29650-31186

# Chunk Research: chunk_98e05e24bc67_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`
Line range: 29650-31186

## Scope

This chunk is the closing slice of the generated GC 9.2.1 shift/mask header. It begins in the middle of the `GC_CAC_OVRD_TD` register field definitions and ends with the file's closing `#endif`.

The range is data-only C preprocessor content. It defines hardware register bitfield shifts and masks for graphics-core blocks, including GC CAC override/weight/accumulator registers, PCC stall and throttle pattern registers, the `secacind`, `sqind`, and `didtind` address blocks, SQ wave debug/interrupt word fields, and DIDT/EDC throttle, stall, event-counter, power-limit, and threshold fields.

There are no functions, structs, enums, inline helpers, or executable C statements in this chunk. The visible public surface is 1,319 `#define` constants: 659 `__SHIFT` macros and 660 `_MASK` macros. The count differs by one because line 29650 starts after the matching `GC_CAC_OVRD_TD__OVRRD_SELECT__SHIFT` macro, which is in the previous chunk.

## APIs And Data Defined

- The API consists of preprocessor constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- These constants describe bit positions and bit masks inside 32-bit GPU registers. Consumers combine a register value with the mask and shift to extract, insert, or update individual fields.
- The chunk completes `GC_CAC_OVRD_TD` and then covers additional GC CAC override, counter, and weighting definitions for VGT, WD, BCI, UTCL2 ATCL2/router/VML2/walker, and related accumulators.
- PCC definitions describe stall patterns and first-pattern throttle reincrement/decrement selectors.
- `secacind` definitions provide `SE_CAC_CNTL`, `SE_CAC_OVR_SEL`, and `SE_CAC_OVR_VAL` fields for shader-engine CAC control and override selection/value programming.
- `sqind` definitions cover SQ debug status, wave mode/status/trap status, wave hardware ID, GPR/LDS allocation, instruction-buffer status/debug fields, wave PC/instruction/TTMP/M0/EXEC fields, and SQ interrupt word fields.
- `didtind` definitions cover repeated DIDT blocks for SQ, DB, TD, and TCP. Each block has a similar register shape: `CTRL0`, `CTRL2`, `STALL_CTRL`, `TUNING_CTRL`, `STALL_AUTO_RELEASE_CTRL`, `CTRL3`, stall patterns, MPD scale factors, throttle controls/status, weights, EDC controls, EDC stall patterns, and EDC stall delays.
- The tail adds DIDT stall event counters for SQ, DB, TD, TCP, and DBR, plus `CTRL1` min/max power fields and EDC threshold fields for SQ, DB, TD, and TCP.

## Control Flow

There is no local runtime control flow. The macros affect control flow indirectly through C code that reads, writes, or updates GPU registers:

1. A consumer includes `gc_9_2_1_sh_mask.h` and the matching offset header.
2. The consumer reads a register value with an MMIO or indirect-register helper, or prepares a value for a write.
3. The consumer uses a field's `_MASK` and `__SHIFT` macro to isolate, clear, set, or test the field.
4. The resulting register write changes hardware behavior, or the extracted value influences driver decisions and diagnostic output.

For example, DIDT control masks can enable, reset, tune, or throttle dynamic power behavior; SQ wave masks can decode wave debug state; and EDC masks can configure stall policy, stall pattern width, write permission, and per-block stall delays.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- The constants describe mutable hardware state owned by GPU registers.
- CAC definitions affect power/activity accumulation and override state for graphics-core subblocks such as VGT, WD, BCI, UTCL2 router/VML2/walker, and shader-engine CAC controls.
- SQ definitions describe debug-visible wave state: mode bits, trap status, hardware identity, allocation sizes, instruction-buffer status, program counter, instructions, temporary registers, execution masks, and interrupt-word metadata.
- DIDT definitions describe dynamic indirect-delta throttle state: control enables, resets, clock overrides, high/low power thresholds, max stall limits, stall patterns, release delays, MPD scaling, block-combination controls, EDC thresholds, and event counters.
- The final `#endif` closes the include guard opened earlier in the file; this chunk is the syntactic end of the header but not the semantic start of the file.

## Dependencies

- The matching register-address header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_offset.h`; it provides the register offsets paired with this chunk's field definitions.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_1.c` includes `gc/gc_9_2_1_sh_mask.h`, so these masks can feed GC 9.2.1 memory hub setup and register programming paths.
- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_inc.h` includes `asic_reg/gc/gc_9_2_1_sh_mask.h`, making the field macros available to Vega12 power-management code.
- Power-management code in nearby generations uses the same DIDT naming pattern with `RREG32_DIDT`, `WREG32_DIDT`, and powertune tables containing register, mask, shift, and value tuples. This chunk supplies the GC 9.2.1 field contract for that style of programming.
- SQ wave field definitions are related to wave-debug consumers such as `wave_read_ind(...)` paths in `gfx_v*_*.c` and trap/CWSR assembly constants, though some assembly files carry local copies of equivalent bit positions instead of including this C header.
- Low-level access depends on AMDGPU register helpers such as `RREG32`, `WREG32`, indexed GC CAC helpers, DIDT indirect helpers, and field-update macros that understand mask/shift pairs.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A wrong shift or mask compiles cleanly but reads or writes the wrong hardware bits.
- Every field normally appears as a shift/mask pair with matching register and field names. This requested chunk starts after one member of such a pair, so line-local validation will see `GC_CAC_OVRD_TD__OVRRD_VALUE__SHIFT` without the earlier `OVRRD_SELECT` shift.
- Several fields intentionally occupy full 32-bit values, such as `ACCUMULATOR_31_0`, event counters, and EDC thresholds. Tools must not flag `0xFFFFFFFFL` masks as overbroad by default.
- Repeated DIDT SQ/DB/TD/TCP blocks use similar names with different prefixes. Copy/paste or generation drift between blocks can silently configure the wrong physical block.
- Several stall-pattern registers pack two 15-bit values into low and high halves using masks like `0x00007FFFL` and `0x7FFF0000L`; the unused top bit is intentional and should be preserved.
- Throttle pattern registers pack small fields at nibble-spaced shifts while using 3-bit masks, leaving one unused bit per nibble. A normalizer that assumes contiguous all-nibble masks would be wrong.
- The `L` suffix on mask constants is part of the generated C style. Removing or changing suffixes can alter signedness or warning behavior in macro consumers.
- The closing `#endif` is in this chunk. Any merge or regeneration that drops it breaks the whole header, not just this range.

## Unresolved Cross-Chunk References

- `GC_CAC_OVRD_TD__OVRRD_SELECT__SHIFT` and the `//GC_CAC_OVRD_TD` comment are immediately before this chunk and are needed for the complete `GC_CAC_OVRD_TD` register entry.
- Earlier chunks define the include guard, license, earlier GC register field macros, and likely the address-block sequence leading into the CAC definitions visible here.
- Field-level semantics beyond names, bit positions, and masks require the ASIC register database or programming guide; this header does not explain valid values, reset values, or side effects.
- Absolute register addresses require `gc_9_2_1_offset.h` and the corresponding MMIO/indirect access path. This chunk only defines intra-register fields.
- Runtime behavior depends on external consumers in AMDGPU graphics, power-management, wave-debug, and indirect-register access code. This chunk alone does not show which fields are programmed on GC 9.2.1 hardware.

