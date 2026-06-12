# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_4ed6be3ad812_0001: lines 1-2408
- chunk_ae944ab4ca5b_0002: lines 2409-4824
- chunk_ae71cc27cd84_0003: lines 4825-7196
- chunk_21586cfb3a09_0004: lines 7197-9657
- chunk_d998000c6160_0005: lines 9658-12158
- chunk_e91f45c40169_0006: lines 12159-14611
- chunk_ca00f5ed4b49_0007: lines 14612-17210
- chunk_578cc2ad10e0_0008: lines 17211-19605
- chunk_a5977ea90a26_0009: lines 19606-22329
- chunk_9b557fe0f516_0010: lines 22330-24784
- chunk_c0233a996e9b_0011: lines 24785-27142
- chunk_640d3b4c675d_0012: lines 27143-29699
- chunk_176e40f394c2_0013: lines 29700-31176

## Synthesized Findings

### chunk_4ed6be3ad812_0001 lines 1-2408

# Chunk Research: chunk_4ed6be3ad812_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h`
Line range: 1-2408

## Scope

This chunk is the opening portion of a generated AMDGPU GC 9.1 register bitfield header. It contains the license block, include guard, and preprocessor exports for register field shifts and masks. It has no functions, structs, enums, executable logic, storage definitions, or runtime initialization; its API surface is entirely the set of `#define` constants consumed by C code that reads, writes, packs, or decodes MMIO/indirect GPU registers.

The chunk covers complete definitions for these address blocks before ending in the middle of a register:

- `gc_grbmdec` lines 25-471: GRBM/global graphics register bus manager control, status, reset, traps, error, scratch, and power fields.
- `gc_cpdec` lines 474-1228: command processor CPC/CPF/CP status, stalled/busy diagnostics, firmware header/instruction pointers, queue threshold/availability/read-write pointer fields, and debug interrupt status fields.
- `gc_padec` lines 1234-1914: primitive assembler, VGT, IA, WD, PA/SC, binner, FIFO, UTCL1, shader-array, primitive config, and graphics pipeline control fields.
- `gc_sqdec` starts at line 1917 and is partial through line 2408: SQ/SQC configuration, shader memory config, UTCL1, trap base/mask addresses, DSM/error-injection controls, and the beginning of SQC EDC count fields.

## Exported API Surface

The public surface is a uniform macro naming convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a field.
- `<REGISTER>__<FIELD>_MASK` gives the bit mask for the same field, usually with an `L` suffix.
- Register grouping comments such as `//GRBM_STATUS` and `//SQ_CONFIG` are the only local metadata tying macros to hardware registers.

Important exported families in this range include:

- GRBM status/control macros for idle polling and reset sequencing: `GRBM_STATUS*`, `GRBM_STATUS2`, `GRBM_SOFT_RESET`, `GRBM_GFX_CNTL`, `GRBM_READ_ERROR*`, `GRBM_WRITE_ERROR`, `GRBM_IOV_ERROR`, `GRBM_INT_CNTL`, `GRBM_PWR_CNTL*`, and scratch registers.
- CP/CPC/CPF status and queue macros for command processor diagnostics and queue programming: `CP_CPC_STATUS`, `CP_CPC_BUSY_STAT`, `CP_CPF_STATUS`, `CP_CPF_BUSY_STAT`, `CP_STALLED_STAT*`, `CP_BUSY_STAT`, `CP_STAT`, `CP_ME_CNTL`, `CP_MEC_CNTL`, `CP_RB*_RPTR`, `CP_ROQ*`, `CP_STQ*`, `CP_MEQ*`, `CP_CMD_INDEX`, and `CP_CMD_DATA`.
- PA/VGT/WD/IA macros for front-end and raster pipeline configuration: `VGT_CACHE_INVALIDATION`, `VGT_DMA_CONTROL`, `VGT_SYS_CONFIG`, `VGT_CNTL_STATUS`, `IA_CNTL_STATUS`, `WD_CNTL_STATUS`, `WD_UTCL1_*`, `IA_UTCL1_*`, `PA_CL_ENHANCE`, `PA_SC_BINNER_EVENT_CNTL_*`, `PA_SC_ENHANCE*`, and FIFO/performance controls.
- SQ/SQC macros for shader core and shader cache setup/diagnostics: `SQ_CONFIG`, `SQC_CONFIG`, `LDS_CONFIG`, `SQ_DSM_CNTL*`, `SH_MEM_BASES`, `SH_MEM_CONFIG`, `SQ_UTCL1_*`, `SQ_SHADER_TBA_*`, `SQ_SHADER_TMA_*`, `SQC_DSM_CNTL*`, and the opening `SQC_EDC_*` definitions.

These macros are expected to be paired with address/offset macros from sibling generated headers, likely files named like `gc_9_1_offset.h` or `gc_9_1_default.h`, and used by AMDGPU register helpers such as read-modify-write code, register dumps, debug paths, GPU reset paths, power management, and VM/cache invalidation flows.

## Control Flow

There is no runtime control flow. The only compile-time control is the include guard:

- line 21 opens `_gc_9_1_SH_MASK_HEADER`;
- line 22 defines it;
- the closing `#endif` is outside this chunk because the source file continues to line 31176.

Downstream control flow is indirect: call sites use these masks and shifts to construct register values, decode hardware status, poll idle bits, enable/disable interrupts, issue resets, or configure queues. For example, a driver path polling graphics-idle state would combine `GRBM_STATUS__GUI_ACTIVE_MASK`, CP busy masks, and per-SE busy masks with values read from matching GRBM registers. A path programming command queues would combine `CP_CMD_INDEX__*`, ROQ/STQ/MEQ thresholds, and read/write pointer masks with register addresses from another header.

## State Model

This header owns no mutable state. It describes hardware state layout:

- Busy/idle state: GRBM, CP, CPC/CPF, VGT, IA, WD, PA, SQ/SQC fields expose whether subblocks are busy, pending, clean, stalled, or waiting on FIFOs/memory.
- Control state: reset, halt, step, invalidate, bypass, clock/power request, queue threshold, FIFO depth, and cache policy fields encode values written to hardware registers.
- Error/diagnostic state: read/write/IOV/RSMU errors, trap registers, UTCL1 fault/retry/PRT status, DSM/error-injection controls, EDC FUE and count fields expose faults or testing hooks.
- Address state: shader trap base/mask low/high fields and memory base/config fields define packed address or VM-related register formats.

The macro values are part of the hardware ABI for GC 9.1. Changing them changes the interpretation of MMIO values globally for every translation unit including this header.

## Dependencies

Direct dependencies are minimal:

- The file depends only on the C preprocessor and include-guard semantics.
- It includes no other headers and introduces no dependency on types or functions.
- Consumers depend on exact spelling and numeric values of the macros.

External semantic dependencies are strong:

- Register addresses are not defined in this chunk; they must come from sibling ASIC register headers.
- Field meanings are defined by AMD GC 9.1 hardware documentation or the generator that produced this header.
- Some fields mirror per-client or per-pipeline concepts used elsewhere in AMDGPU, such as ME/MEC/PFP/CE, GRBM, UTCL1/UTCL2, VMID/VFID, shader arrays, binner events, PA/SC, and SQC EDC.

## Risks

- Because this is generated hardware ABI data, manual edits are high risk. A single wrong mask or shift can corrupt register programming, break idle detection, hide hardware faults, or mis-handle reset/cache invalidation.
- Several fields are control or reset related (`GRBM_SOFT_RESET`, `CP_ME_CNTL`, `CP_MEC_CNTL`, UTCL1 invalidate/force bits). Incorrect use by consumers can wedge GPU blocks or break VM/cache coherency.
- Some mask widths imply multi-bit packed fields; callers must shift values before applying masks or use established AMDGPU helpers. Writing raw unshifted values into a masked field would silently target the wrong bits.
- Many masks use high bits such as `0x80000000L` and full-width `0xFFFFFFFFL`. On platforms where `long` width or signedness assumptions leak into expressions, consumers should use unsigned-safe register helper patterns.
- This chunk ends mid-definition for `SQC_EDC_CNT2`; any per-file synthesis must join the following chunk before claiming complete coverage of SQC EDC counters.

## Unresolved Cross-Chunk References

- The include guard opened at lines 21-22 is not closed in this chunk.
- `gc_sqdec` continues after line 2408. `SQC_EDC_CNT2` is incomplete here: this chunk includes shift definitions only through `SQC_EDC_CNT2__DATA_BANKA_TAG_RAM_SEC_COUNT__SHIFT` at line 2408, while the remaining shifts, all masks, and following `SQC_EDC_CNT3` begin in the next lines.
- Later address blocks visible outside this chunk include additional SQ/SQC instruction decode, thread trace, resource word, UTCL1 cache, SH/SPI, texture, GDS, RB/DB/CB, EA/RMI, VM/UTCL2, RLC, power, hypervisor, CAC, indexed SQ, and DIDT definitions. Whole-file consumers require those later chunks for complete GC 9.1 mask coverage.
- The source path suggests this is only the mask/shift half of a larger generated register set. Offsets, defaults, and possibly enum-style constants are cross-file dependencies not present in this chunk.


### chunk_ae944ab4ca5b_0002 lines 2409-4824

# Chunk Research: chunk_ae944ab4ca5b_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h`
Line range: 2409-4824

## Scope

This chunk is a generated-style C preprocessor register bitfield header segment for AMD GC 9.1 ASIC registers. It contains only `#define` constants for field shifts and masks, plus comment markers naming register groups and address blocks. There are no functions, types, storage objects, includes, or conditional compilation blocks in this range.

The line range begins inside the `SQC_EDC_CNT2` register definition and ends after `GB_GPU_ID`. The immediately preceding chunk owns the start of `SQC_EDC_CNT2`; the immediately following chunk continues the RB/GB section with `CC_RB_DAISY_CHAIN` and `GB_ADDR_CONFIG_READ`.

## APIs and Data Surface

The public surface exported by this chunk is macro-only. Each hardware register field generally has two constants:

- `REGISTER__FIELD__SHIFT`: bit offset of the field within a 32-bit register value.
- `REGISTER__FIELD_MASK`: bit mask for the same field, using `L`-suffixed hexadecimal constants.

Consumers combine these macros with the corresponding register address macros from sibling generated headers, usually by masking, shifting, and composing MMIO register values. This chunk does not itself define access helpers such as `REG_SET_FIELD`, nor does it define register addresses.

Major API groups visible in the chunk:

- `SQC_EDC_CNT2` tail and complete `SQC_EDC_CNT3`: SQC error count fields for instruction/data banks, including SEC/DED and FIFO SED counters.
- `SQ_*` instruction and shader queue encoding fields: `SQ_IND_INDEX`, `SQ_CMD`, time registers, instruction formats (`SQ_DS_*`, `SQ_EXP_*`, `SQ_FLAT_*`, `SQ_GLBL_*`, `SQ_MIMG_*`, `SQ_MTBUF_*`, `SQ_MUBUF_*`, `SQ_SMEM_*`, `SQ_SOP*`, `SQ_VOP*`, `SQ_VINTRP`) and operand modifier encodings.
- `SQ_LB_*`, `SQ_EDC_*`, and `SQ_THREAD_TRACE_WORD_*`: load-balancer counters, shader EDC counters/control, and thread-trace packet word layouts.
- `SQ_BUF_RSRC_WORD*`, `SQ_IMG_RSRC_WORD*`, `SQ_IMG_SAMP_WORD*`, `SQ_FLAT_SCRATCH_WORD*`, `SQ_M0_GPR_IDX_WORD`: buffer/image/sampler/scratch descriptor field layouts.
- `SQC_ICACHE_UTCL1_*` and `SQC_DCACHE_UTCL1_*`: instruction/data cache UTCL1 control and status bitfields.
- `gc_shsdec` address block marker with `SX_DEBUG_1` and many `SPI_*` shader processor interpolator/wavefront lifetime/debug/counter/trap-screen definitions.
- `gc_tpdec` address block marker with `TD_*` texture data and `TA_*` texture address/control/status/protection-style fields.
- `gc_gdsdec` address block marker with `GDS_*` configuration, protection fault, EDC, DSM, and watchdog/CSB fields.
- `gc_rbdec` address block marker with `DB_*`, `CC_RB_*`, and `GB_*` render backend/depth buffer/global backend configuration fields.

## Control Flow

There is no executable control flow. Include-time behavior is linear macro definition. The only ordering dependency is textual: later code in the same translation unit can use macros once this header has been included.

Comment markers provide logical grouping but do not affect preprocessing. The `addressBlock:` comments at lines 3672, 4023, 4192, and 4412 indicate register decode regions (`gc_shsdec`, `gc_tpdec`, `gc_gdsdec`, `gc_rbdec`) and help map the macro names to hardware blocks.

## State Model

The chunk defines symbolic views over hardware register state, not software state. The relevant mutable state is external MMIO/register contents owned by the GPU. These macros describe how callers should read or write subfields within 32-bit register values.

Important state categories:

- Shader/SQ state: wave, SIMD, thread, VMID, command, instruction encoding, descriptor, scratch, timestamp, EDC, and thread trace fields.
- SQC cache state: UTCL1 cache control bits, invalidate controls, stall behavior, status, and retry/error-related flags.
- SPI/SX state: wavefront lifetime limits/status, CU masks, GDS credits, export/scoreboard buffer sizing, active-wave counters, load-balancer counters, and trap-screen address/range values.
- TD/TA texture pipeline state: request/control toggles, DSM configuration, cache/status bits, address/data-path control, address translation behavior, and scratch/status registers.
- GDS state: aperture/base/size, VMID protection faults, read/write/atomic operation fault metadata, EDC counter sources, OA counter fields, DSM watchdog settings, and CSB fields.
- RB/DB/CC/GB state: depth buffer debug toggles, credit/watermark/fifo/cache-policy fields, DFSM flush and limit settings, RB redundancy/backend disable fields, address configuration, backend map, and GPU id.

## Dependencies

Direct dependencies inside this chunk are limited to the C preprocessor and standard integer constant syntax. There are no local symbols imported from other files in this range.

Semantic dependencies are external:

- Register address definitions must come from companion generated headers for GC 9.1.
- Access macros/functions in AMDGPU DRM code are expected to apply these masks and shifts when reading or writing registers.
- Hardware documentation or generated register database is the source of truth for field meanings and legal values; this header only exposes field positions.
- Adjacent chunks are needed for complete boundary registers: `SQC_EDC_CNT2` starts before line 2409, while `CC_RB_DAISY_CHAIN` and `GB_ADDR_CONFIG_READ` start after line 4824.

## Risks and Gotchas

- The chunk starts mid-register. Lines 2409-2433 contain only the latter part of `SQC_EDC_CNT2`; a per-register analysis must merge with lines 2403-2408 from the previous chunk.
- The chunk ends at `GB_GPU_ID`; continuing RB/GB definitions begin at line 4825. Any report for the whole file should avoid treating `GB_GPU_ID` as the end of the logical `gc_rbdec` block.
- Macro names encode the hardware contract. Renaming or changing values is ABI-like for driver code and can silently corrupt MMIO programming.
- Masks and shifts must stay paired. A wrong shift with a correct mask, or vice versa, can produce plausible-looking but incorrect field writes.
- Several fields cover all 32 bits, for example `*_DATA_MASK`, `*_TIME_MASK`, `GB_BACKEND_MAP__BACKEND_MAP_MASK`, and watchdog/timestamp values. Callers must not assume every field is narrow.
- Some fields represent counters or status bits, while others are controls. The header does not encode read-only, write-only, write-one-to-clear, reset, or side-effect semantics.
- Many similarly named families differ by small field-width changes, such as `SQ_FLAT_0__OFFSET_MASK` versus `SQ_GLBL_0__OFFSET_MASK`, and SQC instruction versus data cache controls. Copying field handling between families is error-prone.
- The `L` suffix assumes these constants are used in contexts where `long` width and signedness do not alter the intended 32-bit mask operations. Existing kernel idioms usually handle this, but custom tooling should normalize values carefully.

## Unresolved Cross-Chunk References

- `SQC_EDC_CNT2`: comment and first shift definitions are outside this chunk at lines 2403-2408; this chunk contains the remaining shifts and all masks.
- Earlier `SQC_EDC_*` definitions, including `SQC_EDC_FUE_CNTL`, are visible just before the range and provide context for the SQC error reporting cluster.
- `gc_rbdec` continues after this chunk with `CC_RB_DAISY_CHAIN` and `GB_ADDR_CONFIG_READ`; those are not covered here.
- File-level include guards, generation metadata, and register address pairings are outside this line range.


### chunk_ae71cc27cd84_0003 lines 4825-7196

# Chunk Research: chunk_ae71cc27cd84_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h`
Line range: 4825-7196

## Scope

This chunk is a middle slice of the generated AMD GC 9.1 register shift/mask header. It contains preprocessor constants only: no functions, types, local storage, branches, loops, or executable statements. The constants expose bitfield positions (`__SHIFT`) and bit masks (`_MASK`) for graphics core, render backend, color buffer, graphics client error/arbiter, RMI, debug, ATC L2, and VM L2/context registers.

The range starts cleanly at the `CC_RB_DAISY_CHAIN` register and ends inside the `VM_CONTEXT9_CNTL` register. Within the requested lines there are 2,187 `#define` entries: 1,096 shift macros and 1,091 mask macros. The five-entry imbalance is caused by the range ending before the final `VM_CONTEXT9_CNTL` masks.

## APIs and Register Interfaces

The public interface in this chunk is the macro namespace itself. Downstream AMDGPU register helpers can use names of the form `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` to compose, extract, or preserve hardware register fields in read-modify-write paths.

Major register groups visible here:

- Render backend and graphics tiling fields: `CC_RB_DAISY_CHAIN`, `GB_ADDR_CONFIG_READ`, `GB_TILE_MODE0` through `GB_TILE_MODE31`, and `GB_MACROTILE_MODE0` through `GB_MACROTILE_MODE15`. These describe RB routing, graphics address geometry, pipe/interleave/bank layout, tile array modes, pipe config, tile split, micro-tile mode, sample split, bank dimensions, macro-tile aspect, and bank counts.
- Color buffer hardware controls: `CB_HW_CONTROL`, `CB_HW_CONTROL_1`, `CB_HW_CONTROL_2`, `CB_HW_CONTROL_3`, `CB_HW_MEM_ARBITER_RD`, `CB_HW_MEM_ARBITER_WR`, `CB_DCC_CONFIG`, `GC_USER_RB_REDUNDANCY`, and `GC_USER_RB_BACKEND_DISABLE`. These fields tune cache eviction, blend/resolve/fast-clear optimizations, FIFO depths, read/write arbiter weights, DCC behavior, and user-visible RB harvesting/disable state.
- GCEA block fields under `gc_ea_gceadec2`: EDC counters/control, DSM error injection controls, TCC crossbar credits and max burst controls, probe controls/maps, error status, miscellaneous arbitration settings, SDP backdoor credit counters, and SDP enable.
- RMI block fields under `gc_rmi_rmidec`: general controls/status, subblock status, crossbar config, probe pop logic, XNACK/misc control, demux controls, UTCL1 controls/status, TCIW formatter controls, scoreboard controls/status, arbiter config, clock control, and spare registers.
- DBGU port fields under `gc_dbgu_gfx_dbgudec`: address and data low/high macros for ports A through D.
- ATC L2 fields under `gc_utcl2_atcl2dec`: ATC L2 control, cache index/data registers, cache entry attributes, virtual/physical page data, invalidation delay/ATS credits, busy/parity status, clock-gating, and memory light-sleep controls.
- VM L2 page-fault/cache fields under `gc_utcl2_vml2pfdec`: VM L2 cache controls, invalidation controls, cache bank/size/update controls, parity status, dummy-page fault controls and addresses, protection-fault controls/status/address/default-address registers, identity aperture/physical offset registers, RT class grouping, reserved client-ID bank selection, parity controls, and VM L2 clock control.
- VM context controls under `gc_utcl2_vml2vcdec`: complete `VM_CONTEXT0_CNTL` through `VM_CONTEXT8_CNTL` definitions and the beginning of `VM_CONTEXT9_CNTL`. Each context control register exposes enable, page-table depth/block size, retry behavior, and interrupt/default handling for range, dummy-page, PDE0, valid, read, write, and execute protection faults.

## Control Flow

There is no runtime control flow in this chunk. The declarative ordering follows the generated-header convention:

1. A comment names the register or address block.
2. Shift constants for that register's fields are listed.
3. Mask constants for the same fields follow.
4. Repeated register families are emitted sequentially by instance number or context number.

C preprocessing makes all definitions globally available after inclusion, so the order mainly matters for human review, generator-diff inspection, and any out-of-tree parsers that assume shifts precede masks.

## State and Data Effects

The chunk defines compile-time constants and has no mutable software state. Hardware state represented by the constants includes:

- Graphics memory layout state, including pipe count, interleave size, bank geometry, shader-engine tiling, RB-per-SE count, row size, tile modes, and macro-tile modes.
- Render backend and color buffer state, including RB daisy-chain mapping, backend disable/redundancy, color/depth compression behavior, blend/fast-clear/resolve optimizations, cache eviction points, FIFO sizing, and memory arbiter weighting.
- GCEA/RMI fabric state, including request/response credits, probe routing, crossbar muxing, arbitration, demux stall policy, XNACK timers, early write ACKs, scoreboard tracking, clock gating, and FIFO/status counters.
- Address translation and VM state, including ATC L2 cache entries, VM L2 cache enable/invalidation/bank selection, dummy-page and protection-fault capture, VM context enablement, page table geometry, and per-fault interrupt/default behavior.

Several macros intentionally cover full 32-bit fields with `0xFFFFFFFFL` masks, especially data/address/counter registers. Packed fields rely on using the matching shift and mask together; writing a field with the wrong mask can alter adjacent hardware control bits.

## Dependencies

- The companion offset register names for this GC 9.1 block live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_offset.h`. This chunk provides bit positions and masks, not MMIO offsets.
- AMDGPU helper macros such as `REG_SET_FIELD` and `REG_GET_FIELD` depend on the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention used here.
- Runtime consumers are AMDGPU graphics, GMC/MMHUB/VM, and initialization paths that include generated ASIC register headers and then program registers through `RREG32`, `WREG32`, `RREG32_SOC15`, `WREG32_SOC15`, or related wrappers. Nearby source patterns show these helpers extracting fields from `GB_ADDR_CONFIG_READ`, programming `VM_L2_CNTL*`, and configuring `VM_CONTEXT*_CNTL` registers.
- The field names encode hardware semantics but not legal values, sequencing rules, reset defaults, clear-on-write behavior, or access type. Those are defined by hardware programming guides and higher-level driver code outside this generated header.
- Similar field names exist in other GC, MMHUB, and older ASIC-family headers. Cross-generation similarity is useful for orientation but does not make those files interchangeable with this GC 9.1 contract.

## Risks and Invariants

- This is generated hardware interface data. Manual edits are high risk because a single wrong shift or mask can compile cleanly while programming an adjacent hardware bit.
- Repeated families must stay structurally consistent: `GB_TILE_MODE0` through `GB_TILE_MODE31` share the same five-field layout; `GB_MACROTILE_MODE0` through `GB_MACROTILE_MODE15` share the same four-field layout; `VM_CONTEXTn_CNTL` registers share the same fault/control layout.
- The line range ends mid-register. A chunk-local parser would see `VM_CONTEXT9_CNTL` shifts plus only the first fourteen masks; the masks for read-default, write interrupt/default, and execute interrupt/default continue after this chunk.
- Some register names include `MASK` as part of the field name, such as RMI skid FIFO error mask fields. Their generated mask macros therefore contain `MASK_MASK`; this is intentional and should not be normalized away.
- Status, error-clear, and fault-control bits appear close together in GCEA, RMI, ATC L2, and VM L2 registers. Downstream read-modify-write code must know which fields are status-only, sticky, write-one-to-clear, or control bits from sources outside this chunk.
- Full-width masks use the `L` suffix and rely on the Linux kernel build environment's integer width and helper macro behavior. Ad hoc tooling should treat them as 32-bit hardware masks rather than signed arithmetic values.

## Unresolved Cross-Chunk References

- The immediately preceding chunk contains `GB_ADDR_CONFIG`, `GB_BACKEND_MAP`, `GB_GPU_ID`, and earlier `CC_RB_BACKEND_DISABLE` definitions that provide context for the render-backend and address-configuration fields at this chunk's start.
- The `VM_CONTEXT9_CNTL` register continues after line 7196 with the remaining masks, and later chunks likely continue with `VM_CONTEXT10_CNTL` and higher VM context controls.
- Register offsets and base-instance information are unresolved in this chunk and must be read from `gc_9_1_offset.h` and SOC15/IP offset infrastructure.
- Valid programming values for tile modes, macro-tile modes, DCC settings, RMI arbitration, GCEA error injection, ATC L2 probing, VM L2 controls, and VM context fault policy are not defined here.
- Runtime sequencing, locking, reset ordering, and fault-handling policy are implemented in AMDGPU code outside this generated shift/mask header.


### chunk_21586cfb3a09_0004 lines 7197-9657

# Chunk Research: chunk_21586cfb3a09_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h`  
Line range: 7197-9657

## Scope

This chunk is a generated AMD GFX9.1 register field mask header section. It contains only C preprocessor constants, not executable functions. The visible API surface is the set of `#define` symbols for register field shifts and masks, using the naming convention:

- `<REGISTER>__<FIELD>__SHIFT` for the low bit position of a field.
- `<REGISTER>__<FIELD>_MASK` for the corresponding bit mask.

Within this line range there are 2,129 macro definitions: 1,063 shift definitions and 1,066 mask definitions. The small mismatch is expected because the chunk begins in the middle of `VM_CONTEXT9_CNTL` mask definitions and ends in the middle of `GCEA_IO_RD_PRI_FIXED`.

## APIs And Register Blocks

The chunk starts with the final protection-fault masks for `VM_CONTEXT9_CNTL`, then defines complete repeated `VM_CONTEXT10_CNTL` through `VM_CONTEXT15_CNTL` layouts. Each context control register exposes fields for context enable, page-table depth and block size, retry behavior, and interrupt/default handling for range, dummy page, PDE0, valid, read, write, and execute protection faults.

`VM_CONTEXTS_DISABLE` provides one bit per VM context, `DISABLE_CONTEXT_0` through `DISABLE_CONTEXT_15`, with matching shifts and masks.

`VM_INVALIDATE_ENG0` through `VM_INVALIDATE_ENG17` are represented as repeated invalidation-engine register groups:

- `*_SEM` exposes the semaphore field.
- `*_REQ` exposes `PER_VMID_INVALIDATE_REQ`, `FLUSH_TYPE`, `INVALIDATE_L2_PTES`, `INVALIDATE_L2_PDE0`, `INVALIDATE_L2_PDE1`, `INVALIDATE_L2_PDE2`, and `INVALIDATE_L1_PTES`.
- `*_ACK` exposes `PER_VMID_INVALIDATE_ACK` and `PAGE_INVALIDATE_SIZE`.
- `*_ADDR_RANGE_LO32` exposes `END_ADDR` and `START_ADDR`.
- `*_ADDR_RANGE_HI32` exposes the high address bits.

`VM_CONTEXT0` through `VM_CONTEXT15` page-table address registers are covered for base, start, and end addresses. Each has low and high 32-bit halves, with a single address field per register. These macros are intended to be paired with the register offset definitions from companion GC register headers.

The chunk then enters memory-controller VM shared blocks:

- `gc_utcl2_vmsharedpfdec`: `MC_VM_NB_MMIOBASE`, `MC_VM_NB_MMIOLIMIT`, PCI control/arbitration, top-of-DRAM, framebuffer offset, system aperture default address, steering, shared virtual reset, memory power light sleep, cacheable DRAM range, APT control, and local HBM range/lock controls.
- `gc_utcl2_vmsharedvcdec`: framebuffer location, AGP top/bottom/base, system aperture low/high address, and `MC_VM_MX_L1_TLB_CNTL`.

The final and largest part is `gc_ea_gceadec`, covering GCEA DRAM and IO routing/arbitration/address decode:

- DRAM and IO client-to-group maps: `GCEA_DRAM_RD_CLI2GRP_MAP0/1`, `GCEA_DRAM_WR_CLI2GRP_MAP0/1`, `GCEA_IO_RD_CLI2GRP_MAP0/1`, and `GCEA_IO_WR_CLI2GRP_MAP0/1`, mapping client IDs to 2-bit groups.
- DRAM group-to-VC maps: `GCEA_DRAM_RD_GRP2VC_MAP` and `GCEA_DRAM_WR_GRP2VC_MAP`.
- DRAM lazy and CAM controls: `GCEA_DRAM_RD_LAZY`, `GCEA_DRAM_WR_LAZY`, `GCEA_DRAM_RD_CAM_CNTL`, and `GCEA_DRAM_WR_CAM_CNTL`.
- DRAM page burst and priority controls: age, queueing, fixed, urgency, and quantized priority registers for read and write paths.
- Address normalization and decode: `GCEA_ADDRNORM_*`, `GCEA_ADDRDEC_BANK_CFG`, `GCEA_ADDRDEC_MISC_CFG`, DRAM address hash registers, harvest enable, `GCEA_ADDRDEC0_*`, and `GCEA_ADDRDEC1_*`.
- IO arbitration controls near the end: combine flush timers, group burst limits, read/write priority age and queueing, and the beginning of read fixed-priority coefficients.

## Control Flow

There is no runtime control flow in this chunk. The practical control relationship is compile-time: driver code includes this header and uses the macros to compose or decode MMIO register values. The apparent sequencing is the hardware register order emitted by AMD's generated register database.

Repeated blocks establish implicit control patterns used elsewhere:

- VM context setup code can apply the same bit layout across contexts 10-15 and the earlier/later context blocks in adjacent chunks.
- VM invalidation code can program one of 18 invalidate engines by selecting the matching `VM_INVALIDATE_ENGn_*` symbol family.
- VM address setup code can combine low/high halves for base, start, and end page-table addresses.
- Memory/GCEA setup code can tune DRAM or IO arbitration by writing client grouping, priority aging, queueing, fixed, urgency, burst, and address decode fields.

## State

The state represented here is hardware state, not software-owned variables:

- VM context state includes enablement, page table shape, fault handling, and page-table address ranges.
- VM invalidation state includes per-VMID request/acknowledge bits, flush type, L1/L2 invalidation controls, and address range bounds.
- MC VM state includes MMIO and framebuffer apertures, AGP aperture bounds, cacheable DRAM ranges, HBM/local memory aperture ranges, reset request flags, and TLB control fields.
- GCEA state includes DRAM/IO client routing, virtual channel selection, arbitration aging coefficients, queueing/fixed/urgency coefficients, quantized priority coefficients, address normalization, address decode, bank/hash selection, chip-select masks, and harvest enable fields.

All constants are untyped preprocessor integer literals, mostly with an `L` suffix. Callers must provide correct register access ordering, synchronization, and hardware-family gating.

## Dependencies

This chunk depends on the surrounding generated header contract:

- Register offset or index macros are expected in related `gc_9_1_*` headers; this file only defines field masks and shifts.
- Adjacent chunks define preceding and following parts of repeated register families, including the beginning of `VM_CONTEXT9_CNTL` before line 7197 and the rest of `GCEA_IO_RD_PRI_FIXED` and later IO priority registers after line 9657.
- Consumers usually depend on common AMDGPU register helper macros or idioms that combine shift/mask constants with values before MMIO writes.
- Hardware semantics are external to this header. The field names reveal intent, but valid value ranges, programming order, and side effects come from the GC 9.1 register specification and AMDGPU driver logic.

## Risks

Because this is a generated mask header, the main risk is silent mismatch with the actual hardware register definition. Incorrect shifts or masks can cause writes to affect adjacent fields, disable VM contexts, mishandle page faults, invalidate the wrong VMID/range, or misconfigure memory address decoding.

The repeated context and invalidation-engine families are visually easy to skim but mechanically fragile. A single off-by-one engine number, context number, or `LO32`/`HI32` pairing error in consumer code would compile cleanly while targeting the wrong hardware register field.

Address-related fields are especially sensitive: VM page-table base/start/end, MC aperture, HBM range, address-normalization, address-mask, and chip-select decode constants can affect GPU memory visibility and isolation. Any consumer code should use the paired `_MASK` and `__SHIFT` symbols consistently instead of hard-coded literals.

Some mask names include repeated words from the generator, such as `TYPE_MASK_MASK` and `QUEUE_MASK_MASK` in address decode controls. These are valid generated names but can be confused with an accidental double suffix during manual maintenance.

The chunk boundary itself creates partial data: `VM_CONTEXT9_CNTL` has only five tail mask macros here, and `GCEA_IO_RD_PRI_FIXED` has only the first two mask definitions visible. A merged per-file report must reconcile these partial blocks with adjacent chunk reports.

## Unresolved Cross-Chunk References

- Lines before 7197 contain the start of `VM_CONTEXT9_CNTL`, including its field shifts and earlier masks.
- Lines after 9657 contain the remaining `GCEA_IO_RD_PRI_FIXED` masks, the write fixed-priority block, urgency blocks, and likely additional GCEA/GC register families.
- Register address definitions for the named registers are not present in this chunk and must be researched in companion GC 9.1 register offset headers.
- Actual driver uses of these symbols are outside this header. Cross-file research is needed to identify which AMDGPU initialization, VM fault, TLB invalidation, memory-controller, and GCEA configuration paths consume each register family.


### chunk_d998000c6160_0005 lines 9658-12158

# Chunk Research: chunk_d998000c6160_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h`  
Line range: 9658-12158

## Scope

This chunk is a generated AMD GC 9.1 register shift/mask header segment. It contains preprocessor constants only: `#define` macros for register bit-field shifts and masks, grouped by register comments and `addressBlock` comments. There are no functions, structs, enums, runtime branches, loops, data objects, or direct register reads/writes in this range.

The range starts in the middle of the GCEA IO priority area, with the visible tail of `GCEA_IO_RD_PRI_FIXED` and the complete `GCEA_IO_WR_PRI_FIXED` block. It then covers GCEA urgency/quantum/SDP/perf-counter fields, the complete visible `gc_tcdec` block, a large `gc_shdec` shader and compute register block, and the start of `gc_cppdec` command processor debug/error/UTCL1 fields. The range ends in the middle of `CPF_UTCL1_CNTL`; its final `FORCE_NO_EXE_MASK` field is outside this chunk.

This chunk contains 2,144 `#define` lines: 1,072 `__SHIFT` macros and 1,072 `_MASK` macros. The equal shift/mask count is local to this slice even though the first and last register groups are boundary-split across adjacent chunks.

## Exported API Surface

The exported API is the macro naming contract consumed by AMDGPU register programming code and generated helper tables:

- `<REGISTER>__<FIELD>__SHIFT` gives a bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the already-positioned mask for that field.

There are no callable entry points. Consumers combine these constants with companion register address macros, usually through helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, or SOC15 register access wrappers.

Visible macro families:

- `GCEA_IO_*` priority macros for fixed priority, urgency coefficients/modes, CID urgency masks, and read/write quantum priority tables.
- `GCEA_SDP_*` macros for SDP DRAM/final arbitration, DRAM/IO priority, tag and credit reserves, request controls, miscellaneous arbitration behavior, latency sampling, and perf counters.
- `TCP_*`, `TC_CFG_*`, `TCI_*`, `TCC_*`, and `TCA_*` macros under `addressBlock: gc_tcdec`, covering texture cache and texture-channel control/status, cache policy tables, L2/TCC controls, EDC counters, error injection, invalidation, reset, and burst/arbitration controls.
- `SPI_SHADER_*` macros under `addressBlock: gc_shdec` for PS, VS, GS/ES, HS/LS, user data, program base addresses, resource descriptors, CU masks, wave limits, SGPR/VGPR allocation, LDS/scratch/trap/exception fields, and shader-user data payload registers.
- `COMPUTE_*` macros for compute dispatch dimensions, starts, thread counts, program addresses, dispatch packet/scratch addresses, program resource descriptors, VMID, CU/thread resource limits, restart/relaunch/wave restore, user data, and dispatch control bits.
- `CP_*` and `CPC_*` macros under `addressBlock: gc_cppdec` for command processor debug-fill controls/status/data, EOP queue wait timing, CPC MGCG sync timing, interrupt info/address/PASID, virtualization status, CP graphics error status, and CPG/CPC/CPF UTCL1 control fields.

## Register Block Inventory

Important line boundaries:

- Lines 9658-9886: tail of GCEA IO priority control, including read/write fixed priority, read/write urgency, 32-bit CID urgency masks, and three read plus three write quantum-priority registers.
- Lines 9887-10171: GCEA SDP arbitration, final arbitration, DRAM/IO priority tables, credit limits, tag/VCC/VCD reserve tables, request-control overrides, miscellaneous link/arbitration behavior, latency sampling selectors, and two perf-counter configuration/result-control blocks.
- Lines 10172-10915: `addressBlock: gc_tcdec`, starting with TCP invalidate/status/control and continuing through TCP channel steering/address/hash/credit/EDC fields, TC cache policy/volatile controls, TCI status/control, TCC control/error-injection/EDC/reset/writeback-invalidate controls, and TCA arbitration/burst/error-injection fields.
- Lines 10916-11674: `addressBlock: gc_shdec`, shader processor interface fields for graphics shader stages. This includes PS and VS program bases/resources plus 32 user-data registers each, GS/ES and HS/LS program/resource/address fields, and 32 common user-data registers.
- Lines 11675-11936: compute dispatch and program state: dispatch initiator, dimensions/start coordinates, thread counts, pipeline/perf enables, program and packet/scratch addresses, resource descriptors, VMID, resource limits, static CU masks for SE0-SE3, restart coordinates, trace/misc state, dispatch/threadgroup IDs, relaunch, wave restore address, 16 user-data registers, and `COMPUTE_NOWHERE`.
- Lines 11937-12158: `addressBlock: gc_cppdec`, command processor debug-fill and CPC/CP status/control fields through the visible part of `CPF_UTCL1_CNTL`.

## Control Flow

There is no executable control flow in the chunk. The only ordering is declarative:

1. A comment names a hardware register or address block.
2. Shift macros are emitted for the register fields.
3. Mask macros for the same fields follow.
4. Downstream code includes this header and performs runtime register access elsewhere.

The implied runtime flow is in consumers: build a register value by shifting a field value and masking it, then pass it to AMDGPU MMIO/register helpers. This header does not enforce value ranges, reset values, access permissions, write ordering, clear-on-read/write semantics, or polling requirements.

## State Represented

The chunk describes hardware-visible GPU state, not software-owned memory.

- GCEA arbitration state: DRAM/IO read/write priorities, urgency coefficients, urgency modes, CID masks, quantum priority values, SDP burst limits, read-only VC flags, error/halt behavior, read/write group priorities, tag limits, response/request credits, VC reserve allocations, request pass/chain overrides, early write return, link-manager thresholds, and latency/perf sampling controls.
- Texture/cache state: TCP invalidation and busy bits, cache hit/miss forcing, L1 size/hash/swizzle controls, channel steering, address topology, FIFO/request credits, EDC counters, TC L1/L2 load/store/atomic policies, volatile flags, TCI/TCC/TCA control bits, TCC writeback-invalidate completion, soft reset halt, burst masks, and unit-disable masks.
- Reliability/debug state in TC/TCC/TCA: EDC single/double error counters and many DSM/error-injection selector, delay, and single-write fields for cache RAMs, FIFOs, tag/data paths, return paths, dirty bits, and latency/control structures.
- Shader state: shader program low/high base addresses, per-stage resource words, VGPR/SGPR counts, priority, float mode, privilege, DX10 clamp, IEEE mode, FP16 overflow, scratch, trap, exception, LDS, stream-out, dispatch-draw, user SGPR count, CU enable, wave limit, SIMD disable, and 32-bit user-data payload registers for PS, VS, ES, LS, and common slots.
- Compute state: dispatch enable/modes, cache invalidation on dispatch, dimensions/start/restart coordinates, full/partial thread counts, program/packet/scratch addresses, compute resource descriptors, VMID, wave/threadgroup/CU resource limits, temporary ring sizing, static CU masks across shader engines, trace enable, relaunch/event/state payload, wave restore address, and 16 user-data payload registers.
- CP/CPC/CPF state: debug-fill policy/mtype/mode/enable, target address/data/command size, debug-fill status, EOP queue wait timing, MGCG sync cooldown/warmup, CPC interrupt metadata, virtualization status, CP graphics UTCL1 error reporting, and UTCL1 translation/cache control for CPG/CPC/CPF.

## Dependencies and Integration

This header segment depends on generated AMD GC 9.1 ASIC metadata. The macros are meaningful only with companion register address headers from the same ASIC family, plus AMDGPU code that knows the correct sequencing and access semantics.

Direct repository references found for visible tokens include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_0.c` uses `COMPUTE_DISPATCH_INITIATOR` via `REG_SET_FIELD(..., COMPUTE_SHADER_EN, 1)` and lists `mmCP_GFX_ERROR` in debug/register-name data.
- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/inc/polaris10_pwrvirus.h` and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/smumgr/smu7_smumgr.c` reference `mmCP_DFY_CNTL`, tying the visible `CP_DFY_CNTL__*` field definitions to power-management/debug-fill programming paths.
- `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_flat_memory.c` comments compare compute dispatch initiator fields across ASIC generations, showing that similarly named compute fields are part of KFD-visible hardware programming assumptions.
- Sibling ASIC headers define many same-named register fields for other generations, so generated token spelling and per-generation bit positions are part of a cross-family source-level ABI.

No include directives or conditional compilation are introduced in this range. The visible `addressBlock` labels are `gc_tcdec`, `gc_shdec`, and `gc_cppdec`; the preceding GCEA lines are a continuation of a GCEA block that began before this chunk.

## Risks and Edge Cases

- Incorrect shifts or masks silently misprogram hardware. There is no type checking at the macro site, and many fields are single-bit controls adjacent to unrelated high-impact fields.
- Boundary splitting matters. This chunk begins after the start of `GCEA_IO_RD_PRI_FIXED` and ends before completion of `CPF_UTCL1_CNTL`, so per-register validation requires adjacent chunks.
- Many registers expose control, status, counter, reset, invalidation, and error-injection semantics in the same generated style. A consumer cannot infer safe write behavior from the macro shape alone.
- Cache and memory-ordering fields are correctness-sensitive: TCP/TCC invalidate, volatile policy, UTCL1 bypass/drop/invalidate, force snoop, force dirty, and XNACK redo controls can affect coherency, VM fault behavior, and command processor progress.
- Shader and compute resource fields must match compiler/kernel metadata. Wrong VGPR/SGPR counts, LDS size, scratch enable, user SGPR count, exception/trap bits, or program addresses can hang waves or execute invalid code.
- Topology and scheduling fields such as CU masks, SIMD disable masks, wave limits, static thread management, and resource limits must agree with fused hardware and scheduler expectations.
- DSM/error-injection and debug-fill controls are hazardous outside diagnostics. Enabling injection, LFSR reset, debug-fill modes, or forced data paths can corrupt traffic or produce intentional errors.
- Several masks use high bits such as `0x80000000L`. Consumers should treat these as unsigned register masks; ad hoc signed arithmetic on `long` constants would be risky on non-LP64 assumptions.
- Similar names differ by path or stage, such as `GCEA_IO_RD_*` vs `GCEA_IO_WR_*`, `TC_CFG_L1_*` vs `TC_CFG_L2_*`, `SPI_SHADER_*_VS` vs `*_GS`/`*_HS`, and `CPG_UTCL1_CNTL` vs `CPC_UTCL1_CNTL` vs `CPF_UTCL1_CNTL`. Copy/paste mistakes can compile while targeting the wrong hardware block.

## Unresolved Cross-Chunk References

- Previous chunk: contains the earlier GCEA priority and likely GCEA address-block context, including the beginning of `GCEA_IO_RD_PRI_FIXED` before line 9658.
- Previous chunks: contain file header/include guard context and earlier GC 9.1 register families needed for whole-header ordering and generation provenance.
- Next chunk: completes `CPF_UTCL1_CNTL` by adding the remaining mask fields after `FORCE_SD_VMID_DIRTY_MASK`, including at least `MTYPE_NO_PTE_MODE_MASK` and `FORCE_NO_EXE_MASK`, then continues subsequent CP ring-buffer/register definitions.
- Companion `gc_9_1_offset.h` or equivalent register-address headers are outside this slice, so this report cannot map field macros to numeric MMIO addresses.
- Driver call sites are outside this chunk. Exact reset values, write-one-to-clear behavior, polling requirements, and safe sequencing for invalidation, reset, error, and interrupt fields must be resolved from consumers or hardware documentation.


### chunk_e91f45c40169_0006 lines 12159-14611

# Chunk Research: chunk_e91f45c40169_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h`
Line range: 12159-14611

## Scope

This chunk is a middle slice of the generated GC 9.1 shift/mask header. It contains C preprocessor constants for register bitfields: `*_SHIFT` macros give bit positions and `*_MASK` macros give the corresponding bit masks.

The range is data-only. It defines no functions, structs, enums, inline helpers, executable statements, or include-guard structure. There are 2,164 visible `#define` lines in this range, including 1,081 `__SHIFT` definitions and 1,120 `_MASK` definitions. The mismatch is expected in this requested slice because line 12159 starts in the middle of the previous `CPF_UTCL1_CNTL` register's mask list, and line 14611 ends at the `//GC_EDC_STATUS` comment before that register's fields.

Visible address blocks and boundaries:

- Continuation of `gc_cppdec` from an earlier chunk, starting with trailing `CPF_UTCL1_CNTL` masks and then many CP ring, interrupt, VMID, priority, program-counter, context, CPC, MEC, and power-control fields.
- Full visible `gc_cppdec2` subsection beginning at line 13456, covering scheduler doorbell controls, MQD/GFX MQD controls, ring/UTCL1 status, shader-dispatch/soft-reset controls, and CPC graphics queue selection.
- Full visible `gc_spipdec` subsection beginning at line 13632, covering SPI arbitration, work-class percentages, compute queue reset, per-CU resource reservations and enable masks, wavefront context-save controls, and export arbitration weights.
- Full visible `gc_cpphqddec` subsection beginning after `gc_spipdec`, covering HQD/HPD/MQD queue state, persistent state, packet queue/IB/EOP queues, dequeue/offload/semaphore/message controls, HQ scheduler/status/control fields, context-save, GDS resource state, errors, AQL control, and PQ write-pointer fields.
- Full visible `gc_didtdec` subsection at lines 14507-14513, defining indirect DIDT index/data fields.
- Start of `gc_gccacdec` at line 14516, covering CAC controls, aggregate counters, soft control, DIDT controls/weights, EDC control, EDC threshold, and ending just before `GC_EDC_STATUS` fields.

## APIs And Data Defined

The public API surface is the macro namespace for GC 9.1 register bitfields. Consumers use these constants with matching register-offset macros from `gc_9_1_offset.h` or related ASIC register headers.

Major macro families in this chunk include:

- CP ring-buffer setup and pointers: `CP_RB0_BASE`, `CP_RB_BASE`, `CP_RB0_CNTL`, `CP_RB_CNTL`, `CP_RB_RPTR_WR`, read-pointer address low/high registers, buffer-size masks, write-pointer polling addresses, `CP_RB0_WPTR`, `CP_RB_WPTR`, `CP_RB1_WPTR`, `CP_RB2_WPTR`, and ring active/status fields.
- CP interrupt controls and statuses: global `CP_INT_CNTL`/`CP_INT_STATUS`, per-ring `CP_INT_CNTL_RING0..2` and `CP_INT_STATUS_RING0..2`, per-ME/pipe `CP_ME1_PIPE*` and `CP_ME2_PIPE*` interrupt controls/statuses, CPC interrupt controls/statuses, and MEC F32 interrupt-disable fields.
- Doorbell and queue routing: `CP_RB_DOORBELL_CONTROL`, range lower/upper fields for RB and MEC doorbells, scheduler doorbell controls `CP_RB_DOORBELL_CONTROL_SCH_0..7`, and `CP_RB_DOORBELL_CLEAR`.
- VMID, preemption, and context state: `CP_RB_VMID`, `CP_ME0_PIPE*_VMID`, `CP_VMID_RESET`, `CP_VMID_PREEMPT`, `CP_VMID_STATUS`, `CP_CONTEXT_CNTL`, `CP_MAX_CONTEXT`, `CP_IQ_WAIT_TIME1`, and `CP_IQ_WAIT_TIME2`.
- CP power, memory sleep, ECC, and fatal error status: `CP_FATAL_ERROR`, `CP_PWR_CNTL`, `CP_MEM_SLP_CNTL`, `CP_ECC_FIRSTOCCURRENCE` and per-ring variants, `GB_EDC_MODE`, `CC_GC_EDC_CONFIG`, and UTCL1 error/status fields for CPF/CPG/CPC/HPD/HQD paths.
- CP microcode and instruction-cache controls: CE/PFP/ME/MEC program-counter and interrupt-routine start fields plus `CP_CPC_IC_BASE_*`, `CP_CPC_IC_BASE_CNTL`, and `CP_CPC_IC_OP_CNTL`.
- SPI scheduling and resource fields: `SPI_ARB_PRIORITY`, arbitration cycle registers, work-class pipe percentages for GFX/HP3D/CS0..CS7, `SPI_COMPUTE_QUEUE_RESET`, `SPI_RESOURCE_RESERVE_CU_0..15`, `SPI_RESOURCE_RESERVE_EN_CU_0..15`, `SPI_COMPUTE_WF_CTX_SAVE`, and `SPI_ARB_CNTL_0`.
- HQD/MQD queue descriptors: `CP_HQD_*`, `CP_HPD_*`, and `CP_MQD_*` fields for queue activation, VMID, persistent state, pipe/queue priority, quantum, PQ base/rptr/wptr/doorbell/control, IB base/control/read pointer, IQ timer/rptr, dequeue, DMA/offload, semaphore, message type, atomics, HQ scheduler/status/control, EOP base/control/rptr/wptr/events, context-save, GDS resource, AQL control, and queue error fields.
- CAC/DIDT/EDC power-management fields: `DIDT_IND_INDEX`, `DIDT_IND_DATA`, `GC_CAC_CTRL_*`, CAC aggregate counters, `GC_DIDT_CTRL0..2`, `GC_DIDT_WEIGHT`, `GC_EDC_CTRL`, and `GC_EDC_THRESHOLD`.

## Control Flow

There is no runtime control flow in the chunk. All behavior is indirect through preprocessor substitution in C sources that program GC registers.

The usual consuming flow is:

1. Driver code chooses a register offset macro, normally from `gc_9_1_offset.h` or another generated offset header.
2. It combines values with field macros from this shift/mask header, commonly by shifting field values with `__SHIFT`, masking/clearing with `_MASK`, or using generated register-update helpers.
3. It writes or reads the resulting MMIO register through AMDGPU, KFD, or power-management accessors.

Representative direct uses of same-named field macros elsewhere in the tree show the expected API pattern: CP ring setup uses `CP_RB0_CNTL__RB_RPTR_WR_ENA_MASK`, KFD MQD managers compose `CP_HQD_PQ_CONTROL__*` fields, and Vega10 power tuning tables use `GC_DIDT_CTRL0__*` masks/shifts. A direct search did not find an include of this exact `gc_9_1_sh_mask.h` in the AMD driver subtree in this snapshot, while `gc_9_1_offset.h` is included by `psp_v10_0.c`; the macros may be provided through generated aggregate headers, unused for this ASIC variant in this tree, or retained as part of the generated register corpus.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe bit layout for hardware state that consumers may mutate or inspect.

State affected by consumers includes:

- CP graphics/compute ring buffer base addresses, sizes, read/write pointers, doorbells, queue ownership, active bits, and polling behavior.
- CP interrupt enable/status bits for global, ring, pipe, MEC, and CPC paths, including GPF, ECC, dequeue request, SUA violation, opcode error, timestamp, and generic interrupt bits.
- VMID assignment, context limits, preemption state, MQD/HQD queue state, and instruction-cache invalidation/priming.
- SPI arbitration, compute resource reservation per CU, work-class allocation percentages, compute queue reset, and wavefront context-save status.
- HQD packet queue, indirect buffer, EOP queue, AQL, semaphore, offload, context-save, and error-reporting state used by compute queues and KFD-style dispatch.
- CAC/DIDT/EDC power and reliability controls, including power windows, soft snapshots, throttling trigger bit positions, EDC force-stall/reset/enable bits, and aggregate counter fields.

## Dependencies

- Matching offsets are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_offset.h`. This header supplies bitfield layouts only, not register addresses.
- Generated register access patterns depend on AMDGPU/KFD macros and helpers such as `RREG32`, `WREG32`, SOC15 register address construction, and table-driven register update code.
- The same macro names are shared across multiple GC/GFX generations. Files such as KFD MQD managers and AMDGPU GFX setup code use `CP_HQD_PQ_CONTROL__*` and `CP_RB0_CNTL__*` names, so include ordering and ASIC-specific header selection determine which generation's bit layout is compiled.
- Power-management code for Vega10-era hardware uses `GC_DIDT_CTRL0__*` style fields with `mmGC_DIDT_CTRL0`, making the DIDT/CAC/EDC field definitions part of the power-tuning register contract when this ASIC header is selected.
- Semantic meaning beyond field names depends on the hardware register database that generated this file and on surrounding AMDGPU, KFD, PSP, and PowerPlay code; this chunk does not contain comments explaining valid field values.

## Risks And Invariants

- Numeric fidelity is the main invariant. A single wrong shift or mask can make driver code update the wrong bitfield while still compiling cleanly.
- Shift/mask pairs must remain synchronized. For each field, the mask must correspond to the stated shift and width; generated consumers frequently assume this pairing when using macro names mechanically.
- The chunk starts and ends mid-register context. `CPF_UTCL1_CNTL` shifts and earlier masks are above line 12159, and `GC_EDC_STATUS` fields begin after line 14611. Chunk-local completeness checks must account for those boundaries.
- Repeated register families are intentionally regular. Per-ring, per-pipe, per-scheduler, and per-CU fields often have identical bit positions across instances; accidental divergence in one instance would be hard to detect by compilation alone.
- Some field names contain `MASK` both as part of the field name and as the suffix, for example `SPI_RESOURCE_RESERVE_EN_CU_*__TYPE_MASK_MASK` and `QUEUE_MASK_MASK`. These are not duplicate suffix mistakes; they represent fields named `TYPE_MASK` or `QUEUE_MASK`.
- Several fields cover high bits such as `0x80000000L`. Consumers must use unsigned-capable types or existing AMD register macros so sign extension does not corrupt intermediate expressions.
- This header is generated-style source. Manual edits risk breaking alignment with the matching offset header, adjacent GC 9.x variants, or token-pasting code that requires exact macro spelling.
- No direct include of `gc_9_1_sh_mask.h` was visible under `sources/linux/drivers/gpu/drm/amd` in this snapshot. That lowers observable local coverage for this exact file and increases the risk that drift would only be caught by broader generated-header or ASIC-specific build validation.

## Unresolved Cross-Chunk References

- The preceding chunk contains the start of `gc_cppdec` and the missing `CPF_UTCL1_CNTL` field shifts/masks that pair with the two masks at lines 12159-12160.
- The following chunk contains the `GC_EDC_STATUS` fields introduced by the comment at line 14611 and the rest of `gc_gccacdec`, plus later address blocks and the file's closing include guard.
- The matching `gc_9_1_offset.h` file is outside this chunk; absolute register addresses and base-index information cannot be verified here.
- Actual programming sequences for CP rings, KFD HQD/MQD queues, SPI arbitration, and Vega10/Raven-style power tuning are outside this header, so field value legality and ordering requirements cannot be proven from this chunk alone.
- The generator or hardware register database for GC 9.1 is not present in this range, leaving the source of truth for reserved fields, unused bits, and ASIC-specific differences external.


### chunk_ca00f5ed4b49_0007 lines 14612-17210

# Chunk Research: chunk_ca00f5ed4b49_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h`
Line range: 14612-17210

## Scope

This chunk is a middle slice of the generated GC 9.1 register shift/mask header for AMDGPU. It contains C preprocessor constants for bitfield shifts and masks only; there are no functions, structs, enums, inline helpers, or executable statements.

The requested line range begins inside the `GC_EDC_STATUS` register group, immediately after its comment at line 14611, and ends inside the `SPI_PS_INPUT_CNTL_14` register group before its final three mask macros at lines 17211-17213. Within the range, address block comments identify `gc_tcpdec`, `gc_gdspdec`, `gc_rasdec`, and `gc_gfxdec0`; the opening EDC/CAC registers before `gc_tcpdec` continue a block that started earlier.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The chunk contains 2,137 visible `#define` lines: 1,070 shift macros and 1,067 mask macros. The mismatch is caused by the chunk boundaries splitting complete register groups.
- Each register field is represented as a shift count and a raw bit mask, usually with a `L` suffix, for use by register programming helpers and manual bit packing.

Major visible register families include:

- EDC, DIDT, CAC, and SE CAC controls: `GC_EDC_STATUS`, `GC_EDC_OVERFLOW`, `GC_EDC_ROLLING_POWER_DELTA`, `GC_DIDT_DROOP_CTRL`, `GC_EDC_DROOP_CTRL`, `GC_CAC_IND_INDEX/DATA`, `SE_CAC_CGTT_CLK_CTRL`, and `SE_CAC_IND_INDEX/DATA`.
- TCP decode/cache and UTCL1 controls: watchpoint address/control registers `TCP_WATCH0..3_*`, `TCP_GATCL1_CNTL`, `TCP_ATC_EDC_GATCL1_CNT`, `TCP_GATCL1_DSM_CNTL`, `TCP_CNTL2`, `TCP_UTCL1_CNTL1`, `TCP_UTCL1_CNTL2`, `TCP_UTCL1_STATUS`, and `TCP_PERFCOUNTER_FILTER(_EN)`.
- GDS decode state: per-VMID `GDS_VMID0..15_BASE/SIZE`, `GDS_GWS_VMID0..15`, `GDS_OA_VMID0..15`, `GDS_GWS_RESET0/1`, `GDS_GWS_RESOURCE_RESET`, `GDS_COMPUTE_MAX_WAVE_ID`, OA reset/mask registers, GDS enhance/restore, and compute/graphics context-switch status/counters.
- RAS signature registers: signature control/mask and per-block signature words for SX, DB, PA, VGT, SQ, SC, IA, SPI, TA, TD, CB, and BCI.
- GFX DB/PA/CB/SPI state: DB render/depth/stencil controls, depth/stencil buffer base and clear registers, screen/window/generic/viewport scissor rectangles, viewport Z ranges, raster configuration, coherent destination bases, blend constants, DCC control, stencil reference masks, clip viewport scale/offset registers, user clip-plane coefficients, and pixel-shader input controls.

The repeated indexed families are significant API surface. Examples include 16 VMID base/size pairs, 16 GWS and OA VMID registers, 64 GWS resource reset bits split across two registers, 16 viewport scissor pairs, 16 viewport Z min/max pairs, 16 sets of clip viewport scale/offset values, six user clip planes with XYZW components, and `SPI_PS_INPUT_CNTL_0` through the visible part of `SPI_PS_INPUT_CNTL_14`.

## Control Flow

There is no direct runtime control flow. These macros affect execution only when included by AMDGPU code that reads, writes, or composes SOC15/GC registers.

The typical consuming flow is:

1. A source file includes the matching GC 9.1 offset header and, when field-level updates are needed, this shift/mask header.
2. Code chooses a register offset macro from `gc_9_1_offset.h` and a field macro pair from this file.
3. A helper or open-coded expression clears bits with `<FIELD>_MASK`, shifts a value by `<FIELD>__SHIFT`, and writes the resulting register word through MMIO helpers such as SOC15 register accessors.
4. Hardware behavior changes in the selected GC block: cache/TLB control, GDS resource partitioning/reset, RAS signature capture, depth/stencil state, scissor/viewport setup, rasterization, blending, or SPI pixel-shader input interpolation.

The visible repository includes `gc_9_1_offset.h` in `psp_v10_0.c`, while the broad GFX v9 path uses related GC 9.x register definitions and applies GC 9.1 golden settings in `gfx_v9_0.c`. Direct inclusion of this exact `gc_9_1_sh_mask.h` was not visible in the searched C files, so some consumption may be generated, conditional, or absent in this source snapshot.

## State And Data Effects

- The chunk itself has no mutable state and performs no I/O.
- The constants describe mutable hardware register state. Consumers can use them to update fault/status bits, invalidate or force cache behavior, configure performance filters, partition GDS resources by VMID, reset GWS/OA resources, select RAS signature capture, and program graphics pipeline state.
- Status-oriented fields include `GC_EDC_STATUS`, `GC_EDC_OVERFLOW`, `TCP_UTCL1_STATUS`, context-switch status/counter fields, and RAS signature words.
- Control-oriented fields include droop/throttle enables and thresholds, TCP watchpoint validity and VMID selection, UTCL1 invalidation/force-miss controls, GDS reset masks, DB render/depth/stencil overrides, scissor and raster configuration, CB target/shader masks, and SPI input interpolation/validity flags.
- Repeated instance numbering is part of the data contract. For example, `PA_SC_VPORT_SCISSOR_0_TL` through `PA_SC_VPORT_SCISSOR_15_BR` and `SPI_PS_INPUT_CNTL_0` through `SPI_PS_INPUT_CNTL_14` are separate macro names even when their field layouts are identical.

## Dependencies

- The companion offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_offset.h`; it supplies register addresses while this file supplies field positions.
- The include guard and license for `gc_9_1_sh_mask.h` are outside this chunk, earlier in the file.
- AMDGPU register access depends on SOC15/GFX infrastructure outside this chunk, including register offset macros, hardware IP instance selection, and MMIO helpers/macros such as `WREG32_SOC15`, `RREG32_SOC15`, and register-update helpers.
- Closely related generated headers for GC/GFX generations, such as `gc_9_0_sh_mask.h` and older `gca/gfx_*_sh_mask.h`, define similar field names. Those can be useful for comparison but are not substitutes for the GC 9.1 contract.
- The register semantic source of truth is external to this generated header, likely AMD's register database or generator inputs; only the emitted bit positions and masks are visible here.

## Risks And Invariants

- Exact numeric fidelity is the main invariant. A changed shift or mask can silently update the wrong hardware bits while still compiling.
- Each field's shift and mask must remain consistent. For example, a mask should cover the bit range implied by its shift and field width; this chunk does not provide types or runtime checks to enforce that.
- Macro names are part of the API. Token-pasting users and register table initializers can break if a register prefix, field name, instance number, or suffix spelling changes.
- Repeated register families must stay aligned across instances. Copy/paste or generator errors in one VMID, viewport, clip plane, GWS resource, or SPI input control instance would be hard to detect by local syntax checks.
- Some adjacent chunks are required for complete register groups. This range starts after the `//GC_EDC_STATUS` comment and ends before the final `SPI_PS_INPUT_CNTL_14` masks, so standalone validation of comment-to-field grouping or shift/mask pairing will produce false positives unless cross-chunk context is included.
- Values are 32-bit register masks with `L` suffixes. Porting or formatting tools must preserve unsigned bit patterns such as high-bit masks (`0x80000000L`) and full-register masks (`0xFFFFFFFFL`).
- Because the file is generated, manual edits are risky unless regenerated from the same source database and checked against the matching offset/default headers.

## Unresolved Cross-Chunk References

- Lines before 14612 contain the file license, include guard, earlier GC 9.1 field definitions, and the `//GC_EDC_STATUS` group comment that labels the first four macros in this chunk.
- Lines after 17210 contain the remaining `SPI_PS_INPUT_CNTL_14` masks, `SPI_PS_INPUT_CNTL_15`, later GC 9.1 register field definitions, and the closing include guard.
- The matching offsets, reset defaults, and any register-address base calculations are outside this chunk; field masks alone cannot identify absolute MMIO addresses.
- The code paths that program these fields are outside this line range, including AMDGPU GFX, PSP, RAS, performance counter, and command submission paths.
- Hardware-level semantics for reserved bits, write-one-to-clear fields, status latching, and legal field values are not encoded in this header and must be verified against the ASIC register specification or consuming driver code.


### chunk_578cc2ad10e0_0008 lines 17211-19605

# Chunk Research: chunk_578cc2ad10e0_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h`
Line range: 17211-19605

## Scope

This chunk is a middle slice of the generated GFX9.1 graphics-core shift/mask header. It contains C preprocessor register-field constants for the `gc_grbmdec` ASIC register block: each register section is introduced by a `//REGISTER_NAME` comment followed by `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros.

The range is data-only header content. It has no functions, structs, enums, executable statements, or include directives. The visible slice starts with the final three mask macros for `SPI_PS_INPUT_CNTL_14`, then covers complete groups for shader interpolation/input, color blending, depth/stencil and clip/raster state, VGT geometry/tessellation/streamout controls, sample-location state, conservative rasterization, and the beginning of color buffer render-target state. It ends inside `CB_COLOR1_INFO`, after `CB_COLOR1_INFO__COMP_SWAP_MASK`.

Within the requested range there are 2,175 `#define` lines spanning 221 visible register prefixes. The register families by prefix are mainly `SPI` pixel-shader input/output state, `SX` shader export/blend optimization state, `CB` color buffer state, `DB` depth buffer state, `PA` primitive assembly/scan converter state, and `VGT` vertex geometry/tessellation state, with small `IA` and `WD` enhancement sections.

## APIs And Data Defined

- Public API surface is preprocessor macros named `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- `__SHIFT` constants define the bit offset for a field within a 32-bit register word.
- `_MASK` constants define the corresponding bit mask, usually with an `L` suffix and a full-width hexadecimal literal.
- The macros are consumed by AMDGPU register-programming helpers and packet-building code through token-pasting conventions. The chunk supplies field layout only; register offsets live in the matching `gc_9_1_*_offset.h` headers.

Major visible register groups include:

- `SPI_PS_INPUT_CNTL_15` through `SPI_PS_INPUT_CNTL_31`, plus the tail of `SPI_PS_INPUT_CNTL_14`. Inputs 15-19 include `CYL_WRAP` and point-sprite texture fields; inputs 20-31 omit those fields and retain offset/default/flat-shade/duplicate/FP16/default-attr/valid fields.
- `SPI_VS_OUT_CONFIG`, `SPI_PS_INPUT_ENA`, `SPI_PS_INPUT_ADDR`, `SPI_INTERP_CONTROL_0`, `SPI_PS_IN_CONTROL`, `SPI_BARYC_CNTL`, `SPI_TMPRING_SIZE`, and shader export format registers for position, Z, and color outputs.
- `SX_PS_DOWNCONVERT`, `SX_BLEND_OPT_EPSILON`, `SX_BLEND_OPT_CONTROL`, and `SX_MRT0_BLEND_OPT` through `SX_MRT7_BLEND_OPT`, defining per-render-target blend/downconvert optimization fields.
- `CB_BLEND0_CONTROL` through `CB_BLEND7_CONTROL`, `CB_MRT0_EPITCH` through `CB_MRT7_EPITCH`, `CB_COLOR_CONTROL`, and render-target metadata beginning with `CB_COLOR0_*` and `CB_COLOR1_*`.
- `DB_DEPTH_CONTROL`, `DB_EQAA`, `DB_SHADER_CONTROL`, `DB_HTILE_SURFACE`, stencil-results compare registers, preload control, and `DB_ALPHA_TO_MASK`.
- `PA_CL_*`, `PA_SU_*`, and `PA_SC_*` groups for clip control, viewport transform, VS output use flags, NaN/Inf handling, line stipple, primitive filtering, point/line size, scan-converter modes, centroid priority, AA config, sample locations, binning, NGG scan-converter mode, and conservative rasterization.
- `VGT_*` groups for DMA draw setup, events, tessellation, grouped primitive/vector configuration, GS mode/on-chip parameters, streamout, shader-stage enablement, LS/HS/GS/TF parameters, primitive ID/reset, instance stepping, vertex reuse, and output deallocation.

## Control Flow

There is no runtime control flow in this chunk. The macros affect later control flow indirectly by determining which bits are set or extracted when driver code programs GPU registers.

Typical consuming flow is:

1. GFX9.1 code includes this generated shift/mask header and a matching offset header.
2. Driver helpers build a 32-bit register value with field values shifted by `REGISTER__FIELD__SHIFT` and bounded or cleared with `REGISTER__FIELD_MASK`.
3. The value is written to a graphics register through MMIO or command-stream packet emission.
4. Hardware pipeline behavior changes according to the programmed fields, such as pixel interpolation, blend equation selection, depth test policy, primitive filtering, tessellation routing, streamout, sample locations, or color target compression.

Because the content is macro-only, there are no branches, loops, calls, locks, allocation paths, or error paths to inspect in the chunk itself.

## State And Data Effects

- The chunk has no mutable software state. All definitions are compile-time constants.
- The constants describe mutable hardware state in the GFX pipeline. Consumers may use them to program shader input interpolation, barycentric calculation, shader export formats, render-target blending, depth/stencil behavior, clip/rasterizer modes, tessellation/geometry shader operation, streamout buffers, MSAA sample positions, binning, conservative rasterization, and color buffer layout/compression state.
- Repeated per-target and per-stream sections encode regular hardware arrays: 8 blend targets, 8 MRT epitch registers, 4 streamout buffers, 16 centroid/sample-distance nibbles, 16 MSAA sample coordinate pairs per 2x2 pixel pattern, and render-target slots beginning with color target 0 and color target 1.
- Some fields are single-bit enables or disables, while others are packed multi-bit enums or numeric fields. For example, `CB_BLENDn_CONTROL` has 5-bit blend factor fields and 3-bit combine-function fields; `PA_SC_AA_SAMPLE_LOCS_*` packs eight 4-bit coordinates in one word; `VGT_SHADER_STAGES_EN` packs stage modes and NGG/primgen controls.
- Numeric correctness is the only behavior in this file. A wrong mask or shift compiles cleanly but can corrupt unrelated fields in the same register word.

## Dependencies

- This header depends on C preprocessor macro inclusion. It is guarded earlier in the file by `_gc_9_1_SH_MASK_HEADER`; the guard opening and closing are outside this chunk.
- Register offsets and base addresses are not present here. Consumers must pair these field constants with matching GFX9.1 offset definitions, typically from nearby generated `gc_9_1_*_offset.h` files.
- Consumer code depends on exact generated names. AMDGPU helpers commonly form field names through macro/token-paste patterns, so the spelling of register, field, `__SHIFT`, and `_MASK` suffixes is part of the API.
- The field meanings correspond to GFX9.1 hardware blocks: SPI, SX, CB, DB, PA, VGT, IA, and WD. This header does not validate field values; legal enum ranges and sequencing constraints live in hardware documentation and consuming driver logic.
- Similar generated headers for other ASIC generations contain homologous macro names. They are useful for comparison but are not interchangeable because generation-specific fields and reserved bits can differ.

## Risks And Invariants

- The central invariant is exact generated-register-map fidelity. Manual edits to any literal can silently program the wrong bitfield.
- Every complete field should normally appear as a matched `__SHIFT` and `_MASK` macro. Chunk-local validation must account for the fact that the range starts and ends in the middle of register sections.
- Boundary risk at the start: lines 17211-17213 are only the tail masks for `SPI_PS_INPUT_CNTL_14`; its corresponding shifts and earlier masks are in the previous chunk.
- Boundary risk at the end: `CB_COLOR1_INFO` is incomplete in this chunk. The remaining masks after `COMP_SWAP_MASK`, including fast-clear/compression/blend/DCC-related masks, continue in the next chunk.
- Many register sections are generated repetitions with small differences. For example, `SPI_PS_INPUT_CNTL_15`-`19` include cylindrical wrap and point-sprite fields while `20`-`31` do not; blindly normalizing those sections would be wrong.
- Fields named with `_MASK` as part of the hardware field can produce macro names such as `VGT_STRMOUT_CONFIG__RAST_STREAM_MASK_MASK` and `PA_SC_MODE_CNTL_1__KILL_PIX_POST_DETAIL_MASK_MASK`. These doubled `MASK` suffixes are intentional naming consequences, not duplicate definitions.
- Several masks occupy high bits, including `0x80000000L` and `0xF0000000L`; consumers should use unsigned-width-safe operations when combining values to avoid signed overflow or sign-extension surprises.
- Reserved fields in `VGT_GS_MODE` are explicitly exposed as masks and shifts. Driver code should preserve hardware-required values and avoid treating reserved fields as free software state.
- Render-target register groups are slot-indexed. Copying `CB_COLOR0_*` field constants to later targets is only safe when the generated headers show identical layout for that ASIC.

## Unresolved Cross-Chunk References

- The full `SPI_PS_INPUT_CNTL_14` definition begins before line 17211 and must be read from the previous chunk for complete field coverage.
- The rest of `CB_COLOR1_INFO`, plus later `CB_COLOR1_*` registers and subsequent color targets, continue after line 19605.
- The matching offset header is needed to know actual MMIO/register addresses for every register named here.
- Consuming AMDGPU source files are outside this chunk; this report cannot identify every runtime path that programs these fields without following includes and register table macros in the wider driver.
- Hardware enum values for fields such as blend factors, compare functions, shader-stage modes, primitive types, swizzle modes, DCC controls, and sample-count encodings are not defined in this slice.
- The generator/source database that produced `gc_9_1_sh_mask.h` is not visible, so intentional generation differences between GFX9.1 and adjacent ASIC versions must be verified outside the chunk.


### chunk_a5977ea90a26_0009 lines 19606-22329

# Chunk Research: chunk_a5977ea90a26_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h`
Line range: 19606-22329

## Scope

This chunk is a middle slice of the generated AMD GC 9.1 register shift/mask header. It contains preprocessor constants only: register comments introduce macro groups, and the macros define `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` values for use by register composition helpers.

The range starts inside `CB_COLOR1_INFO`, so the first visible lines are mask definitions whose matching shifts are in the previous chunk. It then completes the tail of color render target 1, defines the repeated color-buffer layout for render targets 2 through 7, enters `// addressBlock: gc_gfxudec` for command processor, graphics pipeline, trace, GDS, and SPI configuration fields, enters `// addressBlock: gc_perfddec` for hardware performance counter data registers, covers ATC L2 and MC VM L2 performance counter readback blocks, and ends in the beginning of `// addressBlock: gc_perfsdec` after the first two `CPG_PERFCOUNTER*_SELECT*` selector fields.

The chunk has 2,104 visible `#define` lines and 610 comment/register marker lines. It defines no functions, structs, enums, typedefs, or executable C statements.

## APIs And Data Defined

- Public API surface is the macro namespace consumed by AMD register helpers. `REGISTER__FIELD__SHIFT` gives the low bit of a hardware field, while `REGISTER__FIELD_MASK` gives the already-positioned 32-bit mask.
- `CB_COLOR1_*` continues from a prior chunk. This chunk completes its `INFO` masks and defines `ATTRIB`, `DCC_CONTROL`, CMASK/FMASK base registers, clear words, and DCC base extension fields.
- `CB_COLOR2_*` through `CB_COLOR7_*` define six full color render target slots. Each target has the same layout: base and base extension, `ATTRIB2`, `VIEW`, `INFO`, `ATTRIB`, `DCC_CONTROL`, CMASK/FMASK base and extension, clear words, and DCC base and extension. Key fields cover surface dimensions, mip/slice selection, format and number type, component swap, fast clear, compression, blend controls, DCC enable, swizzle modes, sample/fragment counts, resource type, RB/pipe alignment, DCC block sizing, color transform, lossy precision, and 256-byte-aligned metadata addresses.
- `gc_gfxudec` starts with command processor writeback, streamout, and query/statistics state: EOP done address/data/fence registers, streamout address registers, primitive written/needed counters, pipeline statistics addresses, IA/VGT/PA/SC invocation counters, and streamout/pipeline statistics controls.
- The same address block includes CP scratch and append/atomic state, PFP/ME/GDS atomic preop values, append buffer addresses and fence data, ME memory read/write addresses/data, semaphore wait/signal address fields, wait timeouts, CP DMA controls and source/destination/command registers, coherency control/base/size/status fields, and PFP indirect-buffer/load controls.
- CP command buffer and queue state includes ring/IB offsets, preamble ranges, CE and PFP/ST base/buffer-size registers, EOP done event/data/context controls, completion status, predicate visibility, metadata base addresses, indirect draw/dispatch addresses, index base/type, GDS backup address, and sample status bits.
- Graphics pipeline state in `gc_gfxudec` includes `GRBM_GFX_INDEX`, VGT primitive/index/draw/tessellation registers, WD position/control/index buffer bases, `IA_MULTI_VGT_PARAM`, line stipple and screen extent/trap registers, SQ thread trace base/size/mask/token/perf/control/mode/status/userdata, SQC cache/writeback controls, texture address constants, DB occlusion/Z-pass count registers, and GDS read/write/atomic/GWS/OA resources.
- `SPI_CONFIG_CNTL`, `SPI_CONFIG_CNTL_1`, and `SPI_CONFIG_CNTL_2` expose shader processor input/output and wave-launch configuration fields such as GPR write priority, exp priority, interpolation and PS scheduling controls, reuse disable, and CU load balancing.
- `gc_perfddec` defines performance counter readback registers for CPG/CPC/CPF, GRBM and per-shader-engine GRBM, WD, IA, VGT, PA_SU, PA_SC, SPI, SQ, SX, GDS, TA, TD, TCP, TCC, TCA, CB, DB, RLC, and RMI. Most are low/high halves with `PERFCOUNTER_LO` or `PERFCOUNTER_HI` masks.
- `gc_utcl2_atcl2pfcntrdec` and `gc_utcl2_vml2prdec` each define a 32-bit low counter and a high register that packs a 16-bit counter high half with a 16-bit compare value.
- `gc_perfsdec` begins performance counter selector programming for CPG. `CPG_PERFCOUNTER1_SELECT` packs two 10-bit event selector fields plus SPM and counter-mode fields, and `CPG_PERFCOUNTER0_SELECT1` begins with `CNTR_SEL2` and `CNTR_SEL3` shifts only before the chunk ends.

## Control Flow

There is no runtime control flow in this chunk. Its effect is indirect: C code includes this header and uses the macros in token-pasting helper APIs to encode or decode hardware register fields.

The typical consuming flow is:

1. GC 9.1 driver code includes `gc_9_1_offset.h` for register addresses and this header for field positions.
2. Code calls helper macros such as `REG_SET_FIELD(value, REGISTER, FIELD, field_value)` or `REG_GET_FIELD(value, REGISTER, FIELD)`.
3. Those helpers paste names such as `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` from this header into bit operations.
4. The resulting value is written to an MMIO register or decoded from an MMIO read.

Because this range covers render target programming, command processor state, DMA/coherency controls, pipeline counters, thread tracing, GDS operations, and performance counters, incorrect constants can change hardware behavior without any visible C control-flow change.

## State And Data Effects

- The chunk itself is compile-time data and has no direct side effects.
- Consuming code uses these constants to program GPU-visible state: render target addresses and compression metadata, CP writeback/fence/semaphore state, streamout and pipeline statistics, scratch and append state, DMA copy addresses and command flags, cache/coherency actions, command buffer pointers, draw/dispatch/index indirect addresses, geometry and tessellation setup, raster screen/trap state, SQ trace buffers, shader processor configuration, GDS atomics/resources, and performance counter readback/selection.
- The color-buffer section encodes eight-slot render target state, but this chunk only sees the tail of slot 1 and full slots 2 through 7. The repeated layout implies an invariant that all `CB_COLORn_*` field positions stay aligned across target indexes.
- Many address fields encode alignment through masked low bits: EOP done addresses start at bit 2, semaphore low addresses start at bit 3 and also pack swap bits, CE init base starts at bit 5, IB/ST base low registers start at bit 2, and 256-byte base fields expose low and extension halves separately.
- Several 64-bit quantities are split into `_LO` and `_HI` register definitions. Examples include counters, addresses, fences, streamout bases, CP DMA source/destination addresses, metadata bases, indirect draw/dispatch addresses, and GDS backup addresses.
- Performance counter registers are mostly full-width low and high halves, but there are exceptions: PA_SU high halves are masked to 16 bits, and ATC/VM L2 high registers split counter high and compare value fields.
- Some names are hardware/API spelling contracts, including apparent typos such as `CP_SAMPLE_STATUS__Z_PASS_ACITVE_*`. Consumers may paste these exact tokens, so spelling cannot be corrected locally without breaking builds.

## Dependencies

- The matching address header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_offset.h`; it supplies `mm...` register offsets corresponding to the field macros in this file.
- Field composition depends on AMD helper macros such as `REG_SET_FIELD` and `REG_GET_FIELD`, which assume the exact generated naming convention: `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`.
- Runtime users are expected in the AMDGPU and KFD GC 9 paths that include GC 9.1 register headers, especially graphics setup, command processor, GDS, perf counter, and debug/trace code.
- Semantic values for fields like `FORMAT`, `NUMBER_TYPE`, `COMP_SWAP`, `COLOR_SW_MODE`, `FMASK_SW_MODE`, `RESOURCE_TYPE`, `DST_SELECT`, `SRC_SELECT`, `CACHE_POLICY`, `WBINV_TC_OP`, `INDEX_TYPE`, `PRIM_TYPE`, `COMMAND`, `SEM_SELECT`, and `CNTR_SEL*` are not defined here. They depend on external packet/register documentation, enum tables, or driver constants.
- The header is generated from an external register database. That generator/database is not visible in this chunk, so reserved gaps, obsolete-looking names, and repeated block structure must be treated as authoritative generated output rather than hand-authored design.
- Neighboring ASIC headers such as other `gc_*_sh_mask.h` files provide useful comparisons but are not interchangeable. GC 9.1 field masks must match GC 9.1 hardware even where names resemble GC 9.0, 9.2, or 10.x definitions.

## Risks And Invariants

- The primary invariant is exact hardware bitfield fidelity. Any shift or mask typo can compile cleanly while programming the wrong bits in GPU registers.
- Shift/mask pairs must remain mathematically consistent. For contiguous fields, the mask should match the field width at the specified shift, while full-register fields use `0xFFFFFFFFL` with shift `0x0` and some high-half fields intentionally use narrower masks.
- Macro names are ABI-like source contracts for token-pasting helpers. Renaming, spelling cleanup, or changing `__SHIFT`/`_MASK` style would break consumers even if the numeric value is unchanged.
- The chunk begins mid-register. The `CB_COLOR1_INFO__FAST_CLEAR_MASK` through `CB_COLOR1_INFO__CMASK_ADDR_TYPE_MASK` definitions do not have visible matching shifts in this range, but those shifts are expected in the previous chunk.
- The chunk ends mid-register. `CPG_PERFCOUNTER0_SELECT1__CNTR_SEL2__SHIFT` and `CNTR_SEL3__SHIFT` are visible, but their masks and the rest of the selector/control registers are expected in the next chunk.
- Repeated `CB_COLORn_*` definitions are copy-pattern sensitive. A single target index mismatch or mask difference could affect only one render target slot and be hard to find through normal compilation.
- Address masks encode alignment and high-bit split assumptions. Widening or narrowing them can produce invalid CP DMA, semaphore, EOP, metadata, IB, ST, or color metadata addresses.
- Counter pairs must be read/programmed according to hardware ordering rules outside this header. The macros expose the fields but do not protect consumers from torn 64-bit counter reads or stale high/low pairs.
- Cache/coherency and DMA fields are high-risk because they can affect ordering, writeback, invalidation, and memory visibility. Numeric correctness is necessary but not sufficient; consumers also need correct sequencing around register writes and waits.

## Unresolved Cross-Chunk References

- Previous chunk context is required for the beginning of `CB_COLOR1_INFO`, including the register comment and shift definitions for the mask-only lines at 19606-19617.
- Earlier chunks are needed for full `CB_COLOR0` and the earlier `CB_COLOR1` base/view/format setup. This chunk alone cannot describe all render target slots from 0 through 7.
- Next chunk context is required for the completion of `CPG_PERFCOUNTER0_SELECT1` and the rest of the `gc_perfsdec` performance counter selector/control register definitions.
- Offset/base-address data is outside this file slice in `gc_9_1_offset.h` and generated SoC address-base headers.
- Hardware meanings for enumerated field values and valid programming sequences for CP DMA, coherency actions, semaphores, GDS atomics, SQ thread trace, and performance counters are outside this generated mask header.


### chunk_9b557fe0f516_0010 lines 22330-24784

# Chunk Research: chunk_9b557fe0f516_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h`
Line range: 22330-24784

## Scope

This chunk is a middle slice of the generated AMD GC 9.1 register shift/mask header. It contains 2,154 preprocessor `#define` constants: 1,076 `__SHIFT` macros and 1,078 `_MASK` macros. There are no C functions, structs, enums, branches, or executable statements in this range.

The range starts inside `CPG_PERFCOUNTER0_SELECT1`; the `CNTR_SEL2` and `CNTR_SEL3` shift definitions for that register are before line 22330, while their masks are visible here. The range ends after `RLC_SRM_INDEX_CNTL_ADDR_2`; later `RLC_SRM_INDEX_CNTL_ADDR_*` and data registers continue after this chunk.

## APIs And Data Defined

- The public interface is generated preprocessor constants named `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- `__SHIFT` constants give the least-significant bit position for a hardware register field; `_MASK` constants give the positioned bit mask for that field.
- These macros are field metadata only. Register addresses live in the matching GC 9.1 offset header, not in this file.
- Lines 22330-23870 cover the rest of the `gc_perfsdec` area: CP/CPF/CPC/CPG perf-counter selectors, CP perfmon control, TC perf-counter windows, latency-stat selectors, draw-window/object controls, GRBM perf-counter selectors, graphics pipeline perf-counter selectors for WD, IA, VGT, PA, SPI, SQ, SX, GDS, TA, TD, TCP, TCC, TCA, CB, DB, plus RLC SPM perfmon controls and RMI perf counters.
- Lines 23871-23908 define `gc_utcl2_atcl2pfcntldec` ATC L2 performance counter configuration and result-control fields.
- Lines 23909-24012 define `gc_utcl2_vml2pldec` MC VM L2 performance counter configuration for counters 0-7 and result-control fields.
- Lines 24013-24784 define the beginning and middle of `gc_rlcpdec`: RLC control/status, safe-mode handshakes, memory sleep controls, timers, SERDES masks/busy/read/write controls, interrupts, load-balancing and power-gating controls, clock-count registers, GPM thread controls/status/scratch/general registers, SPM memory-controller and interrupt controls, SMU messaging, and SRM command/address/data controls.

## Control Flow

There is no runtime control flow in this chunk. The effective control path is external:

1. AMDGPU code includes the generated GC 9.1 register headers.
2. Call sites pair register-address macros with the shift/mask macros in this file.
3. MMIO helper code composes register values, extracts fields, or tests status bits by applying these constants.
4. Hardware behavior changes only when consuming code writes the corresponding registers.

The repeated perf-counter selector shapes imply a common external programming sequence: select events and counter modes, enable sampling or windows, read counter result registers from adjacent generated-header chunks, and clear or reset counters as needed.

## State And Data Effects

- The header itself has no mutable software state and performs no hardware access.
- The represented state is GPU hardware register state for performance monitoring, command processor drawing controls, graphics-block busy masks, RLC firmware control, RLC power management, and RLC memory/register access windows.
- Perf-counter selector fields typically encode event selectors, secondary selectors, counter modes, SPM mode, window selection, enable bits, and clear bits.
- GRBM selector fields expose user-defined busy/clean masks for major blocks such as DB, CB, VGT, TA, SX, SPI, SC, PA, CP, IA, GDS, RLC, TC, WD, UTCL2, EA, and RMI.
- RLC fields model control and observation state: enable/step/retry, busy status, safe-mode command/message/response, memory light/deep sleep timing, timer enables/status, interrupt pending IDs, load-balancing counters and CU masks, CGCG/CGLS and MGCG override controls, dynamic/static CU power-gating masks, SERDES master masks and busy bits, GPM thread state, scratch/general registers, SPM interrupt state, SMU command messaging, and SRM transfer commands.
- Several fields are full-width `0xFFFFFFFFL` data or mask fields. These are intentional for counters, timestamps, CU masks, GPM scratch/general data, SERDES data, and command payload registers.

## Dependencies

- This chunk depends on the outer include guard and generated-file context from the top of `gc_9_1_sh_mask.h`, outside the requested range.
- It is normally paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_offset.h`, which supplies register offsets for the same register names.
- Repository search shows `gc/gc_9_1_offset.h` included from `sources/linux/drivers/gpu/drm/amd/amdgpu/psp_v10_0.c`; this chunk supplies field metadata that would be used with the same GC 9.1 register naming contract.
- Runtime dependencies are AMDGPU register access helpers and any code that uses token-pasted `__SHIFT`/`_MASK` names to build packed MMIO values.
- Semantic dependencies such as legal event selector values, write-one-to-clear behavior, reset values, and sequencing rules are not encoded in this header; they come from ASIC register documentation or higher-level driver code.

## Risks And Invariants

- Numeric fidelity is the key invariant. A wrong shift or mask can compile successfully while programming or reading the wrong hardware field.
- The chunk boundary splits `CPG_PERFCOUNTER0_SELECT1`, so chunk-local validation should not report that register as missing masks or shifts without checking the previous chunk.
- Repeated perf-counter blocks are vulnerable to generation or copy/paste drift. Many blocks share layouts but differ in field width, for example CPF/CPC use smaller index masks than CPG in TC window and latency-stat selectors.
- Fields named `RESERVED`, `SPARE`, clock-gating, power-gating, reset, safe-mode, or SERDES command fields should not be written casually by consumers. The macros do not encode access permissions or hardware sequencing requirements.
- `0x80000000L` and other high-bit masks use an `L` suffix. Existing kernel register helpers should preserve the intended 32-bit register semantics and avoid signedness-sensitive local rewrites.
- Status, enable, clear, force, busy, and command fields all use the same macro style. Correct behavior depends on call sites knowing whether a field is read-only, write-one-to-clear, sticky, or command-triggering.
- Full-width masks are common and should not be treated as suspicious by automated checks unless cross-checked against the generated offset/header source.

## Unresolved Cross-Chunk References

- Lines before 22330 contain the beginning of `CPG_PERFCOUNTER0_SELECT1`, including `CNTR_SEL2` and `CNTR_SEL3` shift definitions, plus earlier GC performance/result-counter definitions.
- Lines after 24784 continue the `RLC_SRM_INDEX_CNTL_ADDR_*` series and likely define matching `RLC_SRM_INDEX_CNTL_DATA_*` registers and later RLC/SRM fields.
- The matching offset definitions are outside this chunk in `gc_9_1_offset.h`; this report cannot verify that every visible field macro has a corresponding register address macro.
- Counter event selector meanings, RLC safe-mode command encodings, SRM operation encodings, and SERDES master IDs are not explained in this generated mask slice.
- Driver call sites that determine runtime sequencing and side effects are outside the requested range.


### chunk_c0233a996e9b_0011 lines 24785-27142

# Chunk Research: chunk_c0233a996e9b_0011

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h`
Line range: 24785-27142

## Scope

This chunk is a generated AMDGPU GC 9.1 register bitfield header segment. It exports C preprocessor macros only: each visible register field is represented by a `__SHIFT` constant and a matching `_MASK` constant. There are no functions, structs, runtime branches, or direct MMIO operations in this range.

The chunk starts inside the RLC/SRM index-control group at `RLC_SRM_INDEX_CNTL_ADDR_3` and ends in the middle of `CGTT_IA_CLK_CTRL`, after only its first four shift definitions.

## API Surface

The public API is the macro namespace consumed by GC 9.1 AMDGPU code and companion generated register-offset headers. Important macro families in this slice are:

- `RLC_SRM_INDEX_CNTL_ADDR_3` through `_7`: 16-bit `ADDRESS` fields with upper bits marked reserved.
- `RLC_SRM_INDEX_CNTL_DATA_0` through `_7`: full-width 32-bit `DATA` fields.
- RLC SRM/CSIB/SMU interface fields: `RLC_SRM_STAT`, `RLC_SRM_GPM_ABORT`, `RLC_CSIB_ADDR_LO`, `RLC_CSIB_ADDR_HI`, `RLC_CSIB_LENGTH`, `RLC_SMU_COMMAND`, `RLC_SMU_ARGUMENT_1`, and `RLC_SMU_ARGUMENT_2`.
- RLC command-processor scheduling and scratch/general data fields: `RLC_CP_SCHEDULERS`, `RLC_GPM_GENERAL_8` through `_12`, `RLC_R2I_CNTL_0` through `_3`, and `RLC_LB_THR_CONFIG_1` through `_4`.
- UTCL1 control, status, trigger, and error fields: `RLC_GPM_UTCL1_CNTL_0` through `_2`, `RLC_SPM_UTCL1_CNTL`, `RLC_PREWALKER_UTCL1_CNTL`, `RLC_PREWALKER_UTCL1_TRIG`, address/size LSB/MSB registers, `RLC_UTCL1_STATUS`, `RLC_UTCL1_STATUS_2`, `RLC_SPM_UTCL1_ERROR_*`, and `RLC_GPM_UTCL1_TH{0,1,2}_ERROR_*`.
- RLC clock/deep-sleep control and interrupt/semaphore fields: `RLC_CGCG_CGLS_CTRL_3D`, `RLC_CGCG_RAMP_CTRL_3D`, `RLC_SEMAPHORE_0`, `RLC_SEMAPHORE_1`, `RLC_CP_EOF_INT`, `RLC_CP_EOF_INT_CNT`, `RLC_SPARE_INT`, `RLC_UTCL2_CNTL`, `RLC_LBPW_CU_STAT`, `RLC_DS_CNTL`, and `RLC_RLCV_SPARE_INT`.
- `gc_pwrdec` clock/power gating fields: `CGTS_SM_CTRL_REG`, `CGTS_RD_CTRL_REG`, `CGTS_RD_REG`, `CGTS_TCC_DISABLE`, `CGTS_USER_TCC_DISABLE`, per-CU `CGTS_CU{0..15}_*` control registers, per-CU `CGTS_CU{0..15}_TCPI_CTRL_REG`, and top-level `CGTT_SPI_CLK_CTRL`, `CGTT_PC_CLK_CTRL`, `CGTT_BCI_CLK_CTRL`, `CGTT_VGT_CLK_CTRL`, plus the beginning of `CGTT_IA_CLK_CTRL`.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is indirect: driver code includes these macros when composing, masking, shifting, or decoding 32-bit register values. Any sequencing requirements, polling loops, or register write ordering are implemented elsewhere.

Visible register semantics imply likely external flows:

- SRM access code can select an index address with `RLC_SRM_INDEX_CNTL_ADDR_*`, exchange data through `RLC_SRM_INDEX_CNTL_DATA_*`, poll `RLC_SRM_STAT__SRM_BUSY_MASK`, or force an abort with `RLC_SRM_GPM_ABORT__ABORT_MASK`.
- SMU command paths can place command IDs and two arguments into `RLC_SMU_COMMAND` and `RLC_SMU_ARGUMENT_*`.
- UTCL1/prewalker flows can configure timer/drop/bypass/invalidate/snoop behavior, program address and size ranges, set VMID and permissions in `RLC_PREWALKER_UTCL1_TRIG`, and observe busy/fault/retry/PRT/error state through status/error registers.
- Clock-gating code can use `RLC_CGCG_*`, `CGTS_*`, and `CGTT_*` masks to enable, override, or tune gating behavior for shader, texture, geometry, primitive, PC, BCI, SPI, and related blocks.

## State Represented

The RLC part of the chunk models several state classes:

- SRM indexed access state: address slots, data slots, busy/busy-delay status, and GPM abort request.
- CSIB and SMU command state: low/high address, length, command word, arguments, and CP scheduler byte lanes.
- UTCL1 control state: XNACK redo timers, drop mode, bypass, invalidate, fragment-limit mode, snoop forcing, dirty VMID forcing, and reserved bits for GPM threads, SPM, and the prewalker.
- UTCL1 status and fault state: busy and stall-on-transaction indicators for GPM threads, SPM, and prewalker; fault/retry/PRT detection; UTCL1 IDs; translated request error type, VMID, and split address fields.
- RLC power management state: CGCG/CGLS enable bits, idle thresholds, sleep mode, ramp units, deep-sleep busy masks, live CU counts, semaphores, EOF/spare interrupt latches, and full-width scratch/config payloads.

The `gc_pwrdec` part models clock/power-gating state:

- Global shader-module gating configuration through `CGTS_SM_CTRL_REG`, including on/off sequencing, MGCG enable, mode selection, overrides, light-sleep override, and monitor address fields.
- Readback and disable controls through `CGTS_RD_CTRL_REG`, `CGTS_RD_REG`, `CGTS_TCC_DISABLE`, and `CGTS_USER_TCC_DISABLE`.
- Per-CU power gating/clock gating controls for CU0-CU15. Most CU control registers follow repeated low-half/high-half field groups for paired units such as SP00/SP01, LDS/SQ, TA/SQC, SP10/SP11, and TD/TCP. Fields include 7-bit state/control values, override bits, 2-bit busy override fields, light-sleep override bits, and SIMD-busy override bits.
- Per-CU TCPI controls with the same 7-bit value plus override, busy override, light-sleep override, SIMD-busy override, and reserved upper bits.
- Top-level `CGTT_*_CLK_CTRL` timing and override state: on delay, off hysteresis, group/core/block overrides, register override bits, soft-stall overrides, and selected block-specific fields such as PC read/write clock enable override and VGT perf/core-stage overrides.

## Dependencies

This header segment depends on consumers knowing the corresponding register offsets and access mechanisms. Those are not defined in this `*_sh_mask.h` chunk and normally come from matching `gc_9_1_*_offset.h`/register headers or AMDGPU helper macros.

The macros are coupled to:

- The GC 9.1 ASIC register specification from which this file was generated.
- AMDGPU register access helpers that combine `*_MASK` and `__SHIFT` values with MMIO or indirect register offsets.
- Adjacent chunks in the same file for complete register definitions split by line range.
- Other architecture-generation headers with similar names, which may look structurally similar but must not be substituted without confirming the target ASIC family.

## Risks

- These macros expose hardware contracts, so an incorrect mask or shift silently corrupts register programming. The file appears generated; hand edits would be high risk unless regenerated from the authoritative register database.
- Many field names are repeated across CU indices and sub-blocks. Copy/paste use in driver code can easily select the wrong CU, SP half, or paired block field while still compiling.
- Reserved masks are explicitly published. Consumers should preserve reserved bits during read-modify-write unless a register contract says otherwise.
- Several full-width `DATA`, `ARG`, `CMD`, and `READ_DATA`-style fields do not describe semantic ranges. Higher-level code must validate command encodings, address alignment, VMID, and permission semantics externally.
- The `CGTS_CU{0..15}_TA_SQC_CTRL_REG` pattern is not present for every CU in this chunk with identical line counts: some CU TA/SQC blocks expose paired TA/SQC fields, while others in this line range have only a 10-definition block. Consumers should trust the exact generated macro set for each register rather than assuming uniform paired-field availability.
- `RLC_DSM_TRIG` appears only as a comment marker in this range with no visible field macros before `RLC_UTCL1_STATUS`; any consumer needing DSM trigger fields must resolve them outside this chunk.
- The line range ends before `CGTT_IA_CLK_CTRL` is complete. A merged analysis must combine this chunk with the following chunk before describing or validating that register.

## Unresolved Cross-Chunk References

- The first visible SRM address register is `RLC_SRM_INDEX_CNTL_ADDR_3`; `_0` through `_2` likely appear in an earlier chunk and are needed for the complete SRM index-control set.
- The chunk includes `RLC_DSM_TRIG` as a bare register comment but no field definitions in the requested range. Its actual fields may be in an adjacent line range or may intentionally have no generated masks.
- `CGTT_IA_CLK_CTRL` starts at line 27138 and continues beyond line 27142. Only `ON_DELAY`, `OFF_HYSTERESIS`, `SOFT_STALL_OVERRIDE7`, and `SOFT_STALL_OVERRIDE6` shifts are visible here; masks and remaining fields are cross-chunk.
- Register offsets, reset values, and default programming sequences are outside this `sh_mask` chunk and must be gathered from companion generated headers and driver implementation files.


### chunk_640d3b4c675d_0012 lines 27143-29699

# Chunk Research: chunk_640d3b4c675d_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h`
Line range: 27143-29699

## Scope

This chunk is a middle slice of the generated GC 9.1 shader/register mask header. It contains C preprocessor definitions only: no functions, structs, enums, include directives, executable statements, or include-guard boundaries are visible in this range.

The chunk exports 2,154 `#define` entries across 388 register-name prefixes. The convention is the AMD generated-register-header convention: `REGISTER__FIELD__SHIFT` gives the field low-bit position and `REGISTER__FIELD_MASK` gives the packed mask. Consumers pair these field macros with matching register address macros, mainly from `gc_9_1_offset.h`, and with AMDGPU/SOC15 register helpers.

The requested range starts mid-register at `CGTT_IA_CLK_CTRL` and ends mid-register at `SQ_WAVE_HW_ID`, so chunk-local completeness checks must account for fields immediately outside the range.

## APIs And Data Defined

The visible macro API falls into several large groups.

Clock gating and power-control fields:

- The chunk begins inside `CGTT_IA_CLK_CTRL`, then defines complete clock-gating control layouts for `CGTT_WD_CLK_CTRL`, `CGTT_PA_CLK_CTRL`, `CGTT_SC_CLK_CTRL0`, `CGTT_SC_CLK_CTRL1`, `CGTT_SQ_CLK_CTRL`, `CGTT_SQG_CLK_CTRL`, `SQ_ALU_CLK_CTRL`, `SQ_TEX_CLK_CTRL`, `SQ_LDS_CLK_CTRL`, `SQ_POWER_THROTTLE`, `SQ_POWER_THROTTLE2`, `CGTT_SX_CLK_CTRL0` through `CGTT_SX_CLK_CTRL4`, `TD_CGTT_CTRL`, `TA_CGTT_CTRL`, `CGTT_TCPI_CLK_CTRL`, `CGTT_TCI_CLK_CTRL`, `CGTT_GDS_CLK_CTRL`, `DB_CGTT_CLK_CTRL_0`, `CB_CGTT_SCLK_CTRL`, `TCC_CGTT_SCLK_CTRL`, `TCA_CGTT_SCLK_CTRL`, `CGTT_CP_CLK_CTRL`, `CGTT_CPF_CLK_CTRL`, `CGTT_CPC_CLK_CTRL`, `RLC_PWR_CTRL`, `CGTT_RLC_CLK_CTRL`, `RLC_GFX_RM_CNTL`, `RMI_CGTT_SCLK_CTRL`, `CGTT_TCPF_CLK_CTRL`, `GCEA_CGTT_CLK_CTRL`, and `UTCL2_CGTT_CLK_CTRL`.
- These layouts are mostly `ON_DELAY`, `OFF_HYSTERESIS`, `SOFT_STALL_OVERRIDE*`, `SOFT_OVERRIDE*`, `PERF_ENABLE`, and block-specific override bits such as `REG_OVERRIDE`, `CORE_OVERRIDE`, `TESS_OVERRIDE`, `PRIMGEN_OVERRIDE`, `PBB_*`, `PFF_ZFF_MEM_*`, `RBIU_INPUT_OVERRIDE`, `RLC_CGCG_OVERRIDE`, and `RLC_SRAM_CGCG_OVERRIDE`.

Virtualization, VM, and hypervisor-related fields:

- In `addressBlock: gc_utcl2_vmsharedhvdec`, the chunk defines `MC_VM_FB_SIZE_OFFSET_VF0` through `MC_VM_FB_SIZE_OFFSET_VF15`, IOMMU and PCIe ATS controls, MARC base/relocation/length low/high registers, and per-VF ATS controls `VM_PCIE_ATS_CNTL_VF_0` through `VM_PCIE_ATS_CNTL_VF_15`.
- In `addressBlock: gc_hypdec`, the chunk defines CP/RLC microcode indirect address/data fields for PFP, ME, CE, MEC1, MEC2, and GPM, plus GRBM save/restore select/data and CAM fields.
- The RLC IOV block includes `RLC_GPU_IOV_VF_ENABLE`, `RLC_GFX_RM_CNTL_ADJ`, `RLC_GPU_IOV_CFG_REG1/2/6/8`, VM busy status, scheduler block and scheduler data registers, active function ID, scratch and ucode address/data, timer interrupt/control/status, VF doorbell status/set/clear, VF mask, hypervisor semaphores, RLC clock control, F32 control/reset, SDMA0/SDMA1 status and busy status, SMU/RLC response registers, virtual reset request, interrupt disable, and interrupt force.

Clock activity counter and power-estimation fields:

- `addressBlock: gccacind` begins with `GC_CAC_CNTL`, `GC_CAC_OVR_SEL`, and `GC_CAC_OVR_VAL`.
- The chunk defines many `GC_CAC_WEIGHT_*` two-signal weight registers, including BCI, CB, CP, DB, GDS, IA, LDS, PA, PC, SC, SPI, SQ, SX, SXRB, TA, TCC, TCP, TD, VGT, WD, CU, PG, UTCL2_ATCL2, UTCL2_ROUTER, UTCL2_VML2, UTCL2_WALKER, EA, and RMI groups.
- It defines many `GC_CAC_ACC_*` accumulator registers. Most are full 32-bit `ACCUMULATOR_31_0` fields; SQ accumulator registers are split into lower 32-bit and upper 8-bit pieces.
- It defines `GC_CAC_OVRD_*` override-select/value registers for the same broad set of functional blocks.
- `addressBlock: secacind` provides the smaller shader-engine CAC set: `SE_CAC_CNTL`, `SE_CAC_OVR_SEL`, and `SE_CAC_OVR_VAL`.

SQ debug and wave-state fields:

- `addressBlock: sqind` starts near the end of this chunk. It defines `SQ_DEBUG_STS_GLOBAL`, `SQ_DEBUG_STS_GLOBAL2`, `SQ_DEBUG_STS_GLOBAL3`, and `SQ_DEBUG_STS_LOCAL` FIFO, busy, interrupt, and wave-level fields.
- `SQ_WAVE_MODE` exposes wave floating-point mode, denorm/rounding, DX10 clamp, IEEE, LOD clamp, exception enable, FP16 overflow, POPS packer, performance-disable, GPR index enable, VSKIP, and CSP fields.
- `SQ_WAVE_STATUS` exposes wave condition/status flags such as `SCC`, priorities, privilege/trap/ttrace state, export readiness, `EXECZ`, `VCCZ`, thread-group/barrier/halt/trap flags, validity, ECC error, skip/must-export, performance enable, replay, and fatal halt.
- `SQ_WAVE_TRAPSTS` exposes exception, save-context, illegal-instruction, high exception bits, exception-cycle, XNACK error, and DP-rate fields.
- The chunk ends after the first three `SQ_WAVE_HW_ID` mask definitions, so the complete hardware-ID field layout continues outside the requested range.

## Control Flow

There is no runtime control flow in this chunk. The file contributes compile-time constants that affect control flow indirectly when consumer code builds register values, decodes hardware state, or selects fields with token-pasting helper macros.

Typical usage is:

1. A GC 9.1 consumer includes the matching offset header for `mm...` or `ix...` register identifiers and this mask header for field metadata.
2. Driver code uses AMDGPU helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32_SOC15`, `RREG32_SOC15`, or related indirect-register helpers.
3. The helper expands the selected `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` names to pack or unpack bitfields.

Within this chunk, the described runtime flows are hardware-control flows rather than C control flow: enabling or forcing clock-gating behavior, programming virtualization and VM/ATS/IOMMU fields, addressing CP/RLC microcode windows, reading or controlling RLC IOV scheduler/doorbell/reset state, selecting CAC counters, and decoding SQ wave/debug status.

## State And Data Effects

The chunk itself is immutable preprocessor data and has no local memory or persistent state. The state represented by the constants is GPU hardware state:

- CGTT and SQ power throttle registers affect graphics block clock gating, stall overrides, clock-on/off timing, and performance-related clock behavior.
- VM/IOV and hypervisor registers affect virtual-function memory aperture layout, ATS/IOMMU behavior, RLC scheduling metadata, doorbell state, interrupt forcing/disabling, virtual reset requests, and microcode/scratch indirect windows.
- CAC registers affect selection, weighting, overriding, and reading of graphics activity counters used for power or activity estimation.
- SQ debug and wave registers expose live shader queue state, wave mode, wave status, trap status, and hardware wave identity.

Incorrect values in this header would not corrupt memory in this file, but they can cause consumers to write or interpret the wrong hardware bits. That can lead to power-management faults, broken SR-IOV or virtualization behavior, invalid microcode access, incorrect performance/power accounting, or misleading wave-debug dumps.

## Dependencies

- The field macros depend on matching register-address definitions from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_offset.h`; for example, that file supplies offsets for `mmCGTT_IA_CLK_CTRL`, `mmRLC_GPU_IOV_CFG_REG1`, `ixGC_CAC_CNTL`, `ixSQ_WAVE_STATUS`, and `ixSQ_WAVE_HW_ID`.
- Consumers depend on common AMDGPU register helper macros and naming conventions. The exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` spellings are part of the API because helpers commonly construct these macro names from register and field tokens.
- A repository search in this subset found a direct include of `gc/gc_9_1_offset.h` in `sources/linux/drivers/gpu/drm/amd/amdgpu/psp_v10_0.c`, but no direct include of `gc/gc_9_1_sh_mask.h` in the searched C/H files. The mask header may still be part of the generated ASIC register API consumed by build variants, external generated code, or paths outside the limited direct-reference set.
- These constants are ASIC-specific. Similar families appear in other generated GC headers, but GC 9.1 values must not be inferred from GC 9.2, 9.4, 10.x, 11.x, or 12.x headers without checking the generated source data.

## Risks And Invariants

- Numeric fidelity is the core invariant. A one-bit shift or mask error silently targets a different hardware field.
- Macro names are ABI-like source API. Renaming a register or field macro can break token-pasting helpers even when the numeric value is unchanged.
- Repeated instance blocks must remain aligned. VF ranges, MARC instances, ATS VF controls, CAC weight/accumulator arrays, and SQ accumulator lower/upper pairs rely on exact suffix numbering.
- Reserved, spare, and unused masks are still significant. Consumers may use them to preserve fields in read-modify-write sequences or to document bits that must not be changed.
- Many fields are full 32-bit payloads (`DATA`, `ADDR`, `ACCUMULATOR_31_0`, `STATUS`, response, interrupt force/disable, scheduler data). Consumers must not assume all macros describe narrow packed fields.
- Clock-gating fields often follow repeated bit positions, but not all registers expose the same override count or labels. Copying a layout between CGTT registers can compile while targeting nonexistent or block-specific bits.
- SQ wave state fields describe debug/status semantics. Treating status bits as writable control bits, or using GC 9.1 wave masks for another generation with split HW-ID registers, risks invalid debug output or register access errors.
- The source is generated-style hardware contract data. Manual edits risk diverging from the authoritative register database and from the matching offset header.

## Unresolved Cross-Chunk References

- Lines 27138-27142, immediately before this chunk, contain the `CGTT_IA_CLK_CTRL` heading and the first shift definitions: `ON_DELAY`, `OFF_HYSTERESIS`, `SOFT_STALL_OVERRIDE7`, and `SOFT_STALL_OVERRIDE6`. This chunk starts at `SOFT_STALL_OVERRIDE5__SHIFT`, so the full `CGTT_IA_CLK_CTRL` layout is split across chunks.
- Lines 29700-29707, immediately after this chunk, complete `SQ_WAVE_HW_ID` with masks for `CU_ID`, `SH_ID`, `SE_ID`, `TG_ID`, `VM_ID`, `QUEUE_ID`, `STATE_ID`, and `ME_ID`. This chunk includes all HW-ID shifts but only the first three masks.
- The full header prologue, include guard, earlier register families, later SQ wave allocation/debug families, and closing `#endif` are outside this range.
- Absolute register addresses and base-index values are not in this chunk; they must be resolved through `gc_9_1_offset.h`.
- Runtime programming paths for clock gating, virtualization, CAC setup, and SQ wave debug dumps are outside this chunk. The visible definitions only describe field layouts, not when or why the driver accesses those registers.


### chunk_176e40f394c2_0013 lines 29700-31176

# Chunk Research: chunk_176e40f394c2_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h`  
Line range: 29700-31176

## Scope

This chunk is the tail of the generated AMD GC 9.1 shift/mask header. It exports C preprocessor constants only: `REGISTER__FIELD__SHIFT` bit offsets and `REGISTER__FIELD_MASK` bit masks for graphics-core MMIO/indirect register fields. There are no functions, structs, branches, loops, allocations, locking operations, or direct hardware accesses in this line range.

The range starts mid-register with the remaining `SQ_WAVE_HW_ID` masks, covers shader wavefront debug/state registers and SQ interrupt-word layouts, then covers the complete `addressBlock: didtind` DIDT register field definitions for SQ, DB, TD, TCP, and DBR blocks. It ends with full-width DIDT stall event counter masks and the file-level `#endif`.

## Exported APIs and Macro Families

- The API surface is entirely macro-based. Callers use token-pasting helpers such as `REG_SET_FIELD(value, REG, FIELD, field_val)` and `REG_GET_FIELD(value, REG, FIELD)` to combine these field masks and shifts with register values.
- `SQ_WAVE_HW_ID` tail masks expose hardware identity fields for a selected wave: CU, shader-array/shader-engine, thread-group, VM, queue, state, and micro-engine IDs. The corresponding shifts and lower masks are defined immediately before this chunk.
- `SQ_WAVE_GPR_ALLOC`, `SQ_WAVE_LDS_ALLOC`, `SQ_WAVE_IB_STS`, `SQ_WAVE_PC_LO/HI`, `SQ_WAVE_INST_DW0/DW1`, `SQ_WAVE_IB_DBG0/DBG1`, `SQ_WAVE_FLUSH_IB`, `SQ_WAVE_TTMP0` through `SQ_WAVE_TTMP15`, `SQ_WAVE_M0`, and `SQ_WAVE_EXEC_LO/HI` define the bit layout for selected wavefront debug and save-state registers.
- `SQ_INTERRUPT_WORD_AUTO_CTXID`, `SQ_INTERRUPT_WORD_AUTO_HI`, `SQ_INTERRUPT_WORD_AUTO_LO`, `SQ_INTERRUPT_WORD_CMN_CTXID`, `SQ_INTERRUPT_WORD_CMN_HI`, `SQ_INTERRUPT_WORD_WAVE_CTXID`, `SQ_INTERRUPT_WORD_WAVE_HI`, and `SQ_INTERRUPT_WORD_WAVE_LO` define packed SQ interrupt payload fields. They cover thread-trace events, WLT, buffer-full, timestamp and overflow flags, UTC error status, SE/SH/SIMD/CU/wave IDs, privilege and auto-restore flags, encoding fields, and interrupt data payload fragments.
- The `addressBlock: didtind` block defines DIDT field layouts for five repeated graphics sub-block families: `DIDT_SQ_*`, `DIDT_DB_*`, `DIDT_TD_*`, `DIDT_TCP_*`, and `DIDT_DBR_*`.
- Each DIDT family includes `CTRL0`, `CTRL1`, `CTRL2`, `STALL_CTRL`, `TUNING_CTRL`, `STALL_AUTO_RELEASE_CTRL`, `CTRL3`, stall pattern registers, weight registers, EDC control/threshold/stall-pattern/status/delay/overflow/rolling-power-delta registers, and a full-width stall event counter.
- DIDT control fields include enable, reset, clock override, stall/tuning/auto-release enables, high-power thresholds, auto MPD, stall event enable/clear, RLC force-stall controls, maximum stall allowance, minimum power, safe power, power accumulator shift, stall pattern selection, force stall, stall delay, and GC/SE level-combine enable fields.
- DIDT EDC fields include `EDC_EN`, `EDC_SW_RST`, clock override, force stall, trigger throttle low bit, stall pattern bit count, allow-write power-delta, GC/SE EDC enables, stall policy, EDC thresholds, throttle level/status, overflow flags/counters, and rolling power-delta values.

## Control Flow and Programming Model

This header chunk has no executable control flow. The implied programming model is register read/modify/write and field extraction in other AMDGPU, KFD, and PowerPlay code:

- Wave debug readers select a wave through SQ indirect access and read registers such as `ixSQ_WAVE_PC_LO`, `ixSQ_WAVE_EXEC_LO`, `ixSQ_WAVE_HW_ID`, `ixSQ_WAVE_GPR_ALLOC`, `ixSQ_WAVE_LDS_ALLOC`, `ixSQ_WAVE_IB_STS`, and `ixSQ_WAVE_IB_DBG0`. These masks describe how consumers can decode those raw words into wave identity, program counter, instruction, resource allocation, barrier/counter, TTMP, M0, and EXEC state.
- SQ interrupt processing reads packed context words from interrupt-ring entries and uses the `SQ_INTERRUPT_WORD_*` masks to distinguish auto, instruction, and wave encodings, then extract source identity and event bits.
- DIDT programming follows a hardware-control sequence external to this header: read a DIDT register, clear the target mask, shift and mask the new field value, write the result back through direct or indirect DIDT access, and in some paths notify the SMC about the enabled DIDT block mask.
- DIDT EDC control flows can enable or disable EDC and assert/deassert software reset by updating paired fields such as `EDC_EN` and `EDC_SW_RST`; the header supplies only bit placement, not sequencing rules.
- DIDT status and event counter fields imply polling or sampling flows for throttle state, overflow state, rolling power delta, and stall event counts. Counter-clear semantics are represented only by control field names, not by comments or helper code in this chunk.

## State Represented

The macros describe hardware state layout, not software-owned state.

- Wave state includes selected wave hardware identity, VGPR/SGPR allocation base and size, LDS allocation base and size, instruction-buffer counters, PC words, instruction words, instruction-buffer debug FSM/state bits, TTMP scratch registers, M0, and EXEC lane masks.
- SQ interrupt state includes event bits for thread trace, WLT, thread-trace buffer full, register and command timestamps, host/immediate overflow conditions, UTC errors, interrupt payload data, privilege state, wave/CU/SIMD/SE/SH identity, and payload encoding.
- DIDT SQ/DB/TD/TCP/DBR control state includes block enable/reset/clock state, power threshold and accumulator parameters, stall/tuning policy, stall auto-release timing, stall pattern selection, forced-stall state, level-combine state, and per-level weights.
- DIDT EDC state includes enable/reset/clock state, trigger and stall-pattern parameters, threshold values, FSM state, throttle level, overflow indications, overflow counters, rolling power delta, and block-specific stall delay bits.
- DIDT event counters expose full 32-bit stall-event counts for SQ, DB, TD, TCP, and DBR.

## Dependencies and Consumers

This header depends only on C preprocessor inclusion and the AMD generated register-header naming convention. It must be paired with `gc_9_1_offset.h` or equivalent generated offset headers that define `mm*` and `ix*` register addresses for the same symbolic register names.

Important visible consumers and helper patterns include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu.h` defines `REG_FIELD_SHIFT`, `REG_FIELD_MASK`, `REG_SET_FIELD`, and `REG_GET_FIELD`, which token-paste directly against the macro names defined here.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_0.c` reads many `SQ_WAVE_*` registers while capturing wave data for GC 9.x debug paths.
- `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_int_process_v9.c` uses compatible `SQ_INTERRUPT_WORD_*` field names to decode KFD SQ interrupt payloads.
- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_powertune.c` uses DIDT register masks and shifts to program Vega10 DIDT configuration and EDC control registers through direct and indirect register access helpers.
- Other GC generation headers define similarly named fields with different widths or additional fields, so consumers must include the correct ASIC-generation header set for the running device.

## Risks

- The chunk starts in the middle of `SQ_WAVE_HW_ID`: line 29700 contains `CU_ID_MASK`, while the register comment, shifts, and lower masks are in the previous chunk. A merged analysis needs the earlier lines to describe the complete register.
- The chunk includes the file-level `#endif`; any source generator or merger must preserve the guard boundary and should not treat following blank lines as another register block.
- These constants directly determine MMIO bit placement. Wrong masks, shifts, or ASIC-version pairing can corrupt adjacent fields, misdecode wave debug dumps, misclassify SQ interrupts, or alter GPU power/throttling behavior.
- DIDT macros mix configuration, status, event-counter, reset, clear, overflow, and unused/reserved fields in adjacent bits. Callers must preserve unrelated bits and follow hardware-specific semantics not documented in this generated header.
- Full-width and high-bit masks use `L`-suffixed constants such as `0xFFFFFFFFL`, `0x80000000L`, and `0xFF800000L`. Downstream code should handle these as unsigned register bitfields and avoid signed-width assumptions.
- Repeated DIDT families are structurally similar but not perfectly identical. For example, EDC stall-delay coverage differs by block family in this slice, so table-driven code should not assume every SQ/DB/TD/TCP/DBR register family has the same delay registers.
- Some fields named `UNUSED` or `UNUSED_0` still have masks. They should normally be preserved or written according to hardware initialization tables rather than freely repurposed by driver code.
- Valid enumerated values, reset defaults, units for thresholds/timers, overflow clear behavior, and clock/power prerequisites are absent from this chunk and must be resolved from hardware documentation or active driver programming tables.

## Unresolved Cross-Chunk References

- Lines before 29700 are needed for the full `SQ_WAVE_HW_ID` definition and for preceding `SQ_WAVE_STATUS`/`SQ_WAVE_TRAPSTS` context used by the same wave debug readout path.
- Offset/base headers outside this chunk are required to bind these masks and shifts to actual direct or indirect register addresses such as `ixSQ_WAVE_GPR_ALLOC`, `ixDIDT_SQ_CTRL0`, and `ixDIDT_DBR_EDC_CTRL`.
- Driver code outside this header is required to resolve DIDT legal values, initialization tables, ASIC feature gating, SMC interaction, and whether particular fields are write-one-to-clear, sticky, read-only, or reserved.
- KFD interrupt decoding code must be checked alongside this generated layout because some KFD files define local SQ interrupt-word masks rather than including this exact header.
- Adjacent GC generation headers are needed before assuming compatible layouts across GC 9.1, 9.2.x, 9.4.x, 10.x, 11.x, or 12.x. Similar macro names can have different field widths and additional fields.

