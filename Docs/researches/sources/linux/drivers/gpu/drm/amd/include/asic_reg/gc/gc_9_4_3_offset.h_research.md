# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_0f3256001b5e_0001: lines 1-2499
- chunk_e83888d29437_0002: lines 2500-4947
- chunk_38e81323fa3c_0003: lines 4948-7416
- chunk_4df53e3788a1_0004: lines 7417-7450

## Synthesized Findings

### chunk_0f3256001b5e_0001 lines 1-2499

# Chunk Research: chunk_0f3256001b5e_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_offset.h`
Line range: 1-2499

## Scope

This chunk is the first 2499 lines of `gc_9_4_3_offset.h`, a generated-style AMDGPU graphics-core register offset header for GC 9.4.3. It begins with the AMD permissive license and include guard `_gc_9_4_3_OFFSET_HEADER`, then declares preprocessor constants for register offsets and register base-index selectors.

The visible range contains 2394 `#define reg...` lines. Each actual register macro is normally paired with a `<register>_BASE_IDX` macro. All visible base indices are `0` except `regGCEA_ICG_CTRL_BASE_IDX`, which is `1` in the `xcd0_gc_ea_pwrdec` block.

The range ends in the middle of the `xcd0_gc_shdec` shader register block at `regSPI_SHADER_USER_DATA_LS_13`. The remaining LS user-data registers and later shader registers continue after this chunk.

## APIs And Data Defined

This header exposes compile-time register-address APIs consumed by AMDGPU code through macros such as `SOC15_REG_OFFSET`, `RREG32_SOC15`, `WREG32_SOC15`, and `SOC15_REG_ENTRY_STR`. The macros define register offsets relative to the GC hardware IP register mapping, plus a base-index selector used by the SOC15 register access layer.

Visible address blocks:

- `xcd0_gc_grbmdec`, base address `0x8000`, lines 28-119: GRBM control/status, soft reset, trap/error, scratch, fence, IOV, and RSMU-facing registers from `regGRBM_CNTL` through `regVIOLATION_DATA_ASYNC_VF_PROG`.
- `xcd0_gc_cpdec`, base address `0x8200`, lines 120-269: command processor CPC/CPF/ME/MEC status, stalls, ring read pointers, queue thresholds, debug, command-index/data, and private violation registers.
- `xcd0_gc_padec`, base address `0x8800`, lines 270-395: VGT/IA/WD/PA setup, FIFO, primitive config, UTCL1, binning, trap screen, and raster/scissor enhancement registers.
- `xcd0_gc_sqdec`, base address `0x8c00`, lines 396-749: SQ/SQC/LDS configuration, shader memory bases/config, interrupt/debug, UTCL1, shader trap/TBA/TMA, indirect-index/data, instruction category aliases, thread trace words, resource descriptor words, and EDC/error status registers.
- `xcd0_gc_shsdec`, base address `0x9000`, lines 750-913: SX/SPI shader frontend status, max wave IDs, EDC/error status, lifetime counters, load-balance counters, GDS/SX buffer sizes, trap screen, and related debug registers.
- `xcd0_gc_tpdec`, base address `0x9400`, lines 914-961: TD and TA control/status, power, scratch, DSM, and EDC registers.
- `xcd0_gc_gdsdec`, base address `0x9700`, lines 962-999: GDS config/status, protection faults, EDC, DSM, WD CSB, and CE/UE status.
- `xcd0_gc_rbdec`, base address `0x9800`, lines 1000-1173: DB/CB/GB render-backend debug, cache, depth/fifo/DFSM, backend disable/redundancy, tile modes, macrotile modes, DCC config, and GC user RB controls.
- `xcd0_gc_ea_gceadec`, base address `0xa800`, lines 1174-1309: GCEA DRAM and IO client/group/VC mapping, priority, urgency, quantization, SDP arbitration, credits/reserves, latency sampling, and perf counter config.
- `xcd0_gc_ea_gceadec2`, base address `0x9c00`, lines 1310-1363: GCEA perf result control, MAM, UE/CE status, DSM, TCC/XBR credits, probe, error, SDP backdoor credits, and enable controls.
- `xcd0_gc_ea_pwrdec`, base address `0x3c000`, lines 1364-1369: single `regGCEA_ICG_CTRL` register using base index `1`.
- `xcd0_gc_rmi_rmidec`, base address `0x9e00`, lines 1370-1429: RMI general/subblock status, xbar, demux, UTCL1, formatter, scoreboard, arbitration, clock, XNACK, and spare registers.
- `xcd0_gc_utcl2_atcl2dec`, base address `0xa000`, lines 1430-1481: ATC L2 control/status, cache data, power/clock, cache DSM, MM group RT class, and L2 CE/UE error status.
- `xcd0_gc_utcl2_vml2pfdec`, base address `0xa080`, lines 1482-1591: VM L2 control/status, dummy page fault, protection fault, XNACK, TLB routing, fault defaults, VMID, and UTCL2 error/EDC status.
- `xcd0_gc_utcl2_vml2vcdec`, base address `0xa180`, lines 1592-2001: VM context control for contexts 0-15, invalidate engine semaphore/request/ack registers for engines 0-17, invalidate address ranges, page table base/start/end registers for contexts 0-15.
- `xcd0_gc_utcl2_vmsharedpfdec`, base address `0xa500`, lines 2002-2053: shared MC VM MMIO, FB offset, AGP base/top/bot, context aperture defaults, system aperture, fault default address, and host mapping.
- `xcd0_gc_utcl2_vmsharedvcdec`, base address `0xa570`, lines 2054-2073: MC VM FB location/agp/top/bottom and L1 TLB control.
- `xcd0_gc_utcl2_l2tlbdec`, base address `0xa5b0`, lines 2074-2087: L2 TLB status and GPUVA/VMID translation assist request/response registers.
- `xcd0_gc_tcdec`, base address `0xac00`, lines 2088-2213: TCP/TCA/TCC invalidation, status, steering, latency, debug, power, DSM, address config, UTCL1, EDC, perf counter, and TCC CE/UE status.
- `xcd0_gc_shdec`, base address `0xb000`, lines 2214-2499: beginning of shader program/resource/user-data register offsets for PS, VS, GS/ES, and HS/LS. This chunk includes PS and VS user-data arrays 0-31, ES user-data 0-31, and LS user-data 0-13.

## Control Flow

There is no executable control flow in this chunk. The only preprocessor control is the include guard.

Runtime control flow is indirect: driver code includes this header, selects a register macro, and passes it to SOC15 register helpers. For example, `gfx_v9_4_3.c` includes this header and uses `SOC15_REG_ENTRY_STR(GC, 0, regGRBM_STATUS)` and similar entries to build GC diagnostic register lists. `gfxhub_v1_2.c` includes it and writes VM context page table registers using `WREG32_SOC15_OFFSET(GC, GET_INST(GC, i), regVM_CONTEXT0_PAGE_TABLE_BASE_ADDR_LO32, hub->ctx_addr_distance * vmid, ...)`.

The address-block comments provide human-readable grouping only; C code sees a flat macro namespace. Contiguous register arrays such as VM contexts, invalidate engines, tile modes, perf counters, and shader user-data registers are represented as individually named macros rather than generated loops.

## State And Data Effects

This chunk declares no storage and mutates no state by itself. The state effect appears when consumers use the constants for MMIO register reads and writes.

The offsets are hardware-facing ABI data. A wrong value can redirect a read/write to the wrong GC register, affecting GPU reset/status reporting, command processor queues, shader programming, VM page table setup, cache/TLB invalidation, error reporting, power/clock controls, render backend configuration, or performance counters.

Several visible registers are status or error reporting surfaces (`*_STATUS`, `*_BUSY_STAT`, `*_STALLED_STAT*`, `*_ERR_STATUS_*`, `*_EDC_*`, `*_PROTECTION_FAULT*`). Others are active controls (`*_CNTL`, `*_CONFIG`, `*_ENABLE`, invalidate request/semaphore/ack, page-table base/start/end, shader program/user-data). Consumers must distinguish read-only/status semantics from write/control semantics using the corresponding mask/default headers and hardware documentation; this offset header alone does not encode access permissions.

## Dependencies

- Direct consumers found in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gc_9_4_3.c`, and `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_2.c`.
- Consumers typically include the paired `gc/gc_9_4_3_sh_mask.h` header for field masks and shifts. This offset header only names register addresses; it does not define bitfields.
- Register access depends on AMDGPU/SOC15 helpers and instance selection macros, including `SOC15_REG_OFFSET`, `SOC15_REG_ENTRY_STR`, `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_SOC15_OFFSET`, `GET_INST`, and XCC/GC instance handling.
- Many names mirror related ASIC headers such as `gc_9_4_2_offset.h` and later GC headers. Cross-ASIC code relies on consistent macro names while the numeric offsets may differ.
- The authoritative source for these offsets is outside this chunk, likely AMD hardware register generation data or specifications.

## Risks And Invariants

- The header is a single global macro namespace. Duplicate names across included ASIC headers would collide, so compilation units must include the offset header matching the selected ASIC implementation.
- The macro values are offsets, not complete physical addresses. SOC15 helpers add hardware-IP, instance, and base-index information. Bypassing those helpers or treating these values as full addresses would be incorrect.
- `regGCEA_ICG_CTRL_BASE_IDX` is the only visible base index `1`; all other visible base-index macros are `0`. Code assuming all GC 9.4.3 offsets use base index 0 would mishandle this power-decoder register.
- Some macros intentionally alias the same offset: `regCP_RB0_RPTR` and `regCP_RB_RPTR` both map to `0x01c0`; 38 SQ instruction-category register names map to `0x037f`; 15 first-word SQ thread-trace names map to `0x03b0`; six second-word/thread-exec names map to `0x03b1`. These aliases look like duplicate data but likely represent alternate semantic views of the same decoded register.
- The visible VM invalidate and context tables are regular sequences. Off-by-one edits in these generated series would break VMID/context or invalidation-engine routing and can cause hangs or stale translations.
- The chunk boundary is not semantically complete: `xcd0_gc_shdec` and the LS user-data register sequence continue immediately after line 2499.
- Since this is generated-style hardware ABI data, manual refactoring is high risk. Formatting or renaming can break driver code that expects exact macro names.

## Unresolved Cross-Chunk References

- The remainder of `xcd0_gc_shdec` continues after this range, starting with `regSPI_SHADER_USER_DATA_LS_14` at line 2500 and continuing through more LS/HS and later shader-stage registers.
- The closing include guard is outside this chunk, so this range alone is not a complete standalone header.
- Many registers in this offset header require bitfield definitions from `gc_9_4_3_sh_mask.h`, which is outside this chunk.
- Runtime behavior depends on SOC15 access helpers and the GC 9.4.3 driver files that include this header; this chunk shows only the register constants, not the call-site policy for reading or writing them.
- Cross-ASIC consistency with adjacent `gc_9_4_2_offset.h` and later GC offset headers is visible but not fully resolved in this range.


### chunk_e83888d29437_0002 lines 2500-4947

# Chunk Research: chunk_e83888d29437_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_offset.h`  
Line range: 2500-4947

## Scope

This chunk is a generated AMD GPU register-offset header slice for the GC 9.4.3 graphics core. It does not contain executable C logic; its API surface is the set of preprocessor constants consumed by AMDGPU register access helpers such as `SOC15_REG_OFFSET()`, `RREG32_SOC15()`, `WREG32_SOC15()`, and `WREG32_SOC15_RLC()`.

The range begins in the middle of the `xcd0_gc_shdec` shader-programmer register list from the previous chunk, covers several complete address blocks, covers most of the `xcd0_gc_gfxdec0` graphics context block, and ends just after the start of `xcd0_gc_gfxudec`. Every register macro is paired with a `*_BASE_IDX` macro that selects the base-address table entry used by SOC15 address calculation.

## Address Blocks Covered

- Lines 2500-2715: tail of an earlier block, covering `SPI_SHADER_USER_DATA_LS_14` through `LS_31`, `SPI_SHADER_USER_DATA_COMMON_0` through `COMMON_31`, and compute dispatch/program/user-data registers `COMPUTE_*` from `COMPUTE_DISPATCH_INITIATOR` through `COMPUTE_NOWHERE`. These all use base index `0`.
- Lines 2718-3079: `addressBlock: xcd0_gc_cppdec`, base address `0xc080`, with 180 register offsets. This block covers CP debug/DFY registers, CP ring-buffer base/control/read/write pointer registers, doorbell ranges, interrupt status/control, ECC status, context control, VMID/preempt/status, and UTCL1 error/status registers. These all use base index `0`.
- Lines 3082-3141: `addressBlock: xcd0_gc_cppdec2`, base address `0xc600`, with 29 register offsets. This block covers scheduler doorbell controls, DSM controls for CPF/CPG/CPC, GFX MQD control/base/status registers, UTCL1 status registers, CP soft reset, and CPC graphics control. These all use base index `0`.
- Lines 3144-3263: `addressBlock: xcd0_gc_spipdec`, base address `0xc700`, with 59 register offsets. This block covers SPI arbitration, wave-debug/trap controls, scratch address checking, queue reset, CU reservation masks/enables, wavefront context save, and arbitration control. These all use base index `0`.
- Lines 3266-3403: `addressBlock: xcd0_gc_cpphqddec`, base address `0xc800`, with 68 register offsets. This is the hardware queue descriptor block: MQD base, HQD active/VMID/priority/quantum, PQ base/read/write/report/doorbell controls, IB controls, dequeue/offload/semaphore/message/atomic fields, HQ scheduler/status/control aliases, EOP queue state, context-save state, GDS resource state, and AQL dispatch fields. These all use base index `0`.
- Lines 3406-3453: `addressBlock: xcd0_gc_tcpdec`, base address `0xca80`, with 23 register offsets. This block exposes TCP watchpoint address/control registers, L1/UTCL1 control/status, DSM control, and perfcounter filter controls. These all use base index `0`.
- Lines 3456-3693: `addressBlock: xcd0_gc_gdspdec`, base address `0xcc00`, with 118 register offsets. This block covers GDS per-VMID base/size, GWS and OA per-VMID ownership, reset registers, compute wave ID, context-switch status/counters for compute/gfx shader stages, and GS/PS/VS context-switch counters. These all use base index `0`.
- Lines 3696-3753: `addressBlock: xcd0_gc_rasdec`, base address `0xce00`, with 28 register offsets. This block covers RAS signature control/mask and signature registers for SX, DB, PA, VGT, SQ, SC, IA, SPI, TA, TD, CB, and BCI units. These all use base index `0`.
- Lines 3756-4925: `addressBlock: xcd0_gc_gfxdec0`, base address `0x28000`, with 584 register offsets. This is a large graphics context block for DB, PA, CB, SPI, VGT, IA, CP context, scissor/viewport/clip, blend, depth/stencil, draw/init, tessellation/GS/streamout, antialiasing, NGG/binning, and CB color target registers. These all use base index `1`.
- Lines 4928-4947: start of `addressBlock: xcd0_gc_gfxudec`, base address `0x30000`, with the first 9 visible register offsets. This chunk includes EOP done address/data, last fence, stream-out address, and the low half of primitive-written counter 0. These use base index `1`; the rest of `gfxudec` continues in the next chunk.

## APIs And Macro Families

The "entry points" are macro names, not functions. The visible convention is:

- `regFOO` expands to a register offset within its address block.
- `regFOO_BASE_IDX` expands to the base table index for `FOO`.
- Names with shared numeric values are compatibility aliases. Examples in this chunk include `regCP_RB0_BASE`/`regCP_RB_BASE`, `regCP_RB0_CNTL`/`regCP_RB_CNTL`, `regCP_ME0_PIPE_PRIORITY_CNTS`/`regCP_RING_PRIORITY_CNTS`, `regCP_ME0_PIPE0_PRIORITY`/`regCP_RING0_PRIORITY`, `regCP_ECC_DMA_FIRST_OCCURRENCE`/`regCP_ECC_FIRSTOCCURRENCE`, `regCP_HQD_DMA_OFFLOAD`/`regCP_HQD_OFFLOAD`, and `regCP_PIPEID`/`regCP_RINGID`.
- Indexed families encode hardware arrays as individual macros rather than C arrays. Important visible arrays include `SPI_SHADER_USER_DATA_*`, `COMPUTE_USER_DATA_0..15`, `CP_RB*_...`, scheduler doorbell controls `SCH_0..7`, CU reservation fields, `GDS_VMID0..15`, `GDS_GWS_VMID0..15`, `GDS_OA_VMID0..15`, viewport/scissor arrays `0..15`, clip rectangles `0..3`, user clip planes `0..5`, PS input controls `0..31`, MRT blend/epitch `0..7`, streamout buffers `0..3`, AA sample-location grids, and CB color targets `0..7`.

Major families visible in this chunk:

- SPI and compute user-data/dispatch registers: shader LS/common user-data registers, compute dispatch dimensions/start/thread counts, compute program address/resource registers, scratch/wave-restore addresses, thread trace, relaunch, checksum, and compute user-data slots.
- CP/CPC/CPF/CPG registers: ring-buffer setup, queue priorities, doorbells, interrupt control/status, program counter starts, context/preempt/VMID controls, UTCL1 and ECC status, MQD controls, and soft reset.
- HQD registers: active bit, VMID, persistent state, pipe/queue priority, PQ/IB/EOP queues, doorbell/poll/report addresses, dequeue, AQL dispatch, context-save, and GDS resource state.
- TCP registers: watchpoints and cache/translation control/status.
- GDS/GWS/OA registers: per-VMID partitioning/ownership and context-switch accounting.
- RAS signature registers: per-block signature/capture points for diagnostics.
- Graphics context registers: DB depth/stencil/HTILE state, PA scissor/viewport/clip/raster state, SPI pixel shader input/interpolation state, CB blend/color/decompression state, VGT draw/tessellation/GS/streamout state, IA/WD enhancement controls, and CP context metadata.
- GFXUDEC opening: EOP completion/fence/streamout/primitive-counter state.

## Control Flow

There is no runtime control flow in this header. The effective flow is compile-time macro expansion:

1. A driver source includes `gc/gc_9_4_3_offset.h`, usually alongside corresponding `*_sh_mask.h` and other GC 9.4.3 headers.
2. Driver code passes a macro such as `regCP_HQD_ACTIVE`, plus its implicit `regCP_HQD_ACTIVE_BASE_IDX`, through SOC15 register helpers.
3. The helper combines the GC hardware IP, instance/XCC selection, base-index table entry, and register offset into an MMIO address.
4. The driver then reads or writes that register through the AMDGPU MMIO/RLC accessor path.

Representative consumers found in this repository:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_3.c` includes this header and uses `regCP_HQD_ACTIVE`, `regCP_HQD_PQ_BASE`, and `regCP_HQD_PQ_BASE_HI` in queue load/unload and active-polling paths with `GET_INST(GC, xcc_id)`.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gc_9_4_3.c` includes this header and writes `regCP_HQD_ACTIVE` for KFD queue control.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_2.c` also includes this header for GC 9.4.3 register addressing.
- Cross-generation AMDGPU files such as `gfx_v11_0.c`, `gfx_v12_0.c`, and MES implementations use same-named HQD macros from their own generation-specific offset headers, showing that this header participates in a broader ABI-like naming convention.

## State Model

This chunk defines constants for hardware state, but it does not allocate or mutate C state by itself.

The hardware state represented here includes:

- Shader input/user-data state for LS/common shader slots and compute dispatch state.
- Command processor state for rings, queues, doorbells, interrupts, VMID/preemption, and MQD/HQD queue descriptors.
- TCP debug/watchpoint and cache/translation-control state.
- GDS/GWS/OA partitioning and context-switch counter state.
- RAS diagnostic signature-capture state.
- Graphics render context state for depth/stencil buffers, scissor/viewport/clip planes, rasterization, shader interpolation, blend/color targets, tessellation/GS/streamout, AA, and draw initiation.
- EOP/fence/streamout counter state at the beginning of the user-data/decode block.

Base-index state is important:

- Base index `0` applies through the CP/SPI/TCP/GDS/RAS/HQD/compute blocks in this slice.
- Base index `1` applies to `gfxdec0` and the opening of `gfxudec`.
- Consumers depend on the `regFOO` and `regFOO_BASE_IDX` pair staying synchronized; an offset with the wrong base index points at a different register aperture even if the offset value is unchanged.

## Dependencies

Direct compile-time dependencies:

- The include guard and license/header preamble are defined in chunk 1 of the same file.
- This file is part of the AMDGPU generated ASIC register include set under `drivers/gpu/drm/amd/include/asic_reg/gc/`.
- Consumers generally require matching bitfield headers such as generation-specific `*_sh_mask.h` files to interpret values written to these offsets.

Runtime access dependencies outside this header:

- SOC15 addressing helpers, especially `SOC15_REG_OFFSET()` and access wrappers `RREG32_SOC15()`, `WREG32_SOC15()`, and `WREG32_SOC15_RLC()`.
- AMDGPU GC instance selection such as `GET_INST(GC, xcc_id)`, because GC 9.4.3 devices expose multiple XCC/GC instances and this header names `xcd0` blocks.
- KFD/MES/GFX queue management code that programs HQD and MQD registers.
- Firmware/RLC-mediated write paths where some CP/HQD registers may need indirect/RLC-safe access rather than raw MMIO writes.

Adjacent source context:

- Earlier lines contain the file preamble, include guard, earlier address blocks, and the start of the `xcd0_gc_shdec` shader-programmer register series. This chunk starts at `SPI_SHADER_USER_DATA_LS_14`, so `LS_0..13` and the active address-block comment are outside this range.
- Later lines continue `xcd0_gc_gfxudec` after `regCP_NUM_PRIM_WRITTEN_COUNT0_LO`, including the high half of primitive counter 0, additional primitive-needed/written counters, and later blocks.
- The closing include guard and any final generated-header tail are outside this chunk.

## Risks And Maintenance Notes

- Generated-header risk: hand edits are risky. Macro ordering, offsets, aliases, and base indices are normally generated from ASIC register specifications; manual changes can silently corrupt MMIO addressing.
- Base-index mismatch is a high-impact failure mode. For example, `gfxdec0` offsets are small numbers such as `0x000c` for `regPA_SC_SCREEN_SCISSOR_TL`, but their `BASE_IDX` is `1`; using base index `0` would address the wrong block.
- Cross-generation same-name risk: many macros share names with GC 9.4.2, GC 11, and GC 12 headers but have different offsets. Code must include the correct generation header for the active IP version.
- Alias risk: duplicate register names with the same numeric offset are intentional compatibility aliases. Removing one alias may break older driver paths without changing hardware behavior.
- Boundary risk at line 2500: this chunk starts mid-family and lacks the surrounding address-block comment for the LS/common/compute registers. A merged report must recover the block name/base from the previous chunk.
- Boundary risk at line 4947: `gfxudec` is incomplete here. Any analysis of CP EOP/fence/streamout counters must join with the next chunk.
- Semantic risk: this header only provides offsets. Correct programming also depends on corresponding bit masks, reset/default values, packet sequencing, privilege rules, and firmware/RLC access requirements not visible in this chunk.

## Unresolved Cross-Chunk References

- The exact address block and base-address comment that owns lines 2500-2715 is outside this chunk. Visible offsets and base indices indicate continuation from the previous shader/compute block, but the merged per-file report should name that block from chunk 1.
- `SPI_SHADER_USER_DATA_LS_0..13` precede this chunk; visible lines only cover `LS_14..31`.
- Any complete inventory of compute register defaults, masks, and field semantics requires the associated `gc_9_4_3_sh_mask.h` and default headers, not just this offset file.
- The `gfxudec` block begins at line 4928 but continues past line 4947. The next chunk must cover the high half of primitive counter 0 and the remaining CP/GFX user-decode registers.
- The file-level include guard close and any final generated metadata are beyond this chunk.


### chunk_38e81323fa3c_0003 lines 4948-7416

# Chunk Research: chunk_38e81323fa3c_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_offset.h`
Line range: 4948-7416

## Scope

This chunk is a generated AMD GC 9.4.3 register-offset header slice. It contains C preprocessor definitions only: symbolic register/indirect-index names and, for MMIO register definitions, paired `*_BASE_IDX` segment selectors. There are no functions, structs, enums, inline helpers, or executable statements.

The range starts in the middle of the preceding `xcd0_gc_*` address block whose nearest visible base address before the chunk is `0x30000`. It begins at `regCP_NUM_PRIM_WRITTEN_COUNT0_HI 0x2009`, so the matching low half and the address block header are in the previous chunk. The chunk then covers multiple complete address blocks down to the first part of the `sqind` indirect SQ index block, ending at `ixSQ_WAVE_INST_DW0 0x001a`.

## APIs And Data Defined

The public API surface is the macro set itself. Consumers include this header and refer to names such as `regCP_PIPE_STATS_CONTROL`, `regRLC_CNTL`, `regCGTS_SM_CTRL_REG`, `regMC_VM_FB_SIZE_OFFSET_VF0`, or `ixSQ_WAVE_STATUS` rather than hard-coding register offsets.

This chunk contains 2,407 `#define` lines:

- 1,210 non-`BASE_IDX` register or indirect-index macros.
- 1,197 `*_BASE_IDX` macros.
- All visible `*_BASE_IDX` values are `1`.
- The 13 final `ixSQ_*` indirect-index macros do not have `*_BASE_IDX` partners in this chunk, matching the convention for SQ indexed register names.

Major visible register groups are:

- Continuation of command processor and graphics pipeline registers, from `regCP_NUM_PRIM_WRITTEN_COUNT0_HI` through `regSPI_WAVE_LIMIT_CNTL`. This includes CP primitive/stat counters, stream-out controls, scratch registers, append/atomic/GDS preop state, semaphore and wait addresses, DMA controls, draw/dispatch counters, VGT/PA/SPI/SQ/DB/CB/TC/GDS state, and wave/resource limits.
- `xcd0_gc_gccanedec` at base address `0x33d00`: CANE error status and CE error status low/high registers.
- `xcd0_gc_perfddec` at base address `0x34000`: performance counter result registers, from `regCPG_PERFCOUNTER1_LO` through `regRMI_PERFCOUNTER3_HI`, spanning CPG/CPC/CPF/CP, GDS, RLC, PA, VGT, SQ, SPI, SX, TA, TD, TCP, TCC, TCA, DB, CB, ATC, MC, EA/GC, WD, IA, and RMI-style counter result families.
- UTC L2 counter result blocks at base addresses `0x35400`, `0x35408`, and `0x35448`: ATC L2, VM L2, and L2TLB performance counter low/high result registers.
- `xcd0_gc_perfsdec` at base address `0x36000`: performance counter select/control registers, from `regCPG_PERFCOUNTER1_SELECT` through `regRMI_PERF_COUNTER_CNTL`.
- UTC L2 performance-control blocks at base addresses `0x37500`, `0x37518`, and `0x37578`: ATC L2, VM L2, and L2TLB performance counter config/select/result-control registers.
- `xcd0_gc_gdflldec` at base address `0x3a000`: GDFLL EDC hysteresis control and status.
- `xcd0_gc_rlcpdec` at base address `0x3b000`: RLC control, status, firmware, save/restore, safe-mode, GPM, SRM, CP table, interrupt, debug, queue-manager, SMU message, and clock request registers.
- `xcd0_gc_pwrdec` at base address `0x3c000`: CGTS/CGTT/CGTX clock-gating and power-control registers across graphics, CPF/CPG/CPC, RLC, GDS, CPG, GRBM, SX, SQ, SPI, SC/PA, WD, IA, VGT, TA, TD, TCP, TCC, DB, CB, and TCPF blocks.
- `xcd0_gc_hypdec` at base address `0x3e000`: hypervisor/virtualization-facing CP microcode RAM access, GRBM and RLC VM control, IOV configuration, XCP state, VF enablement, interrupt delivery, queue manager, and SDMA busy/status registers.
- `xcd0_gc_utcl2_vmsharedhvdec` at base address `0x3ea00`: VF framebuffer size offsets, IOMMU controls, MARC base/relocation/length windows, PCIe ATS controls per VF, active function ID, and XGMI GPU IOV enablement.
- `xcd0_gc_pspdec` at base address `0x3f000`: PSP-facing CPG/CPC/CP debug/control, GRBM security/IOV/CAM aliases, and RLC firewall violation address.
- `sqind` at base address `0x0`: initial SQ indexed debug and wave-state selectors from `ixSQ_DEBUG_STS_LOCAL` through `ixSQ_WAVE_INST_DW0`.

One visible alias group maps multiple names to the same offset: `regCP_HYP_ME_UCODE_ADDR`, `regCP_ME_RAM_RADDR`, and `regCP_ME_RAM_WADDR` all use `0x5816`. The PSP block also exposes GRBM CAM aliases where `regGRBM_CAM_INDEX` and `regGRBM_HYP_CAM_INDEX` share `0x5e16`, and `regGRBM_CAM_DATA` and `regGRBM_HYP_CAM_DATA` share `0x5e17`.

## Control Flow

There is no runtime control flow in this chunk. The header contributes compile-time constants used by downstream AMDGPU code when it builds MMIO register tables or emits register accesses.

The typical consuming flow is:

1. A GC 9.4.3 source file includes this offset header and the matching shift/mask header.
2. Register-list macros paste a symbolic register token into `reg<name>` and often `reg<name>_BASE_IDX`.
3. Register access helpers combine the selected base segment with the offset constant.
4. Driver initialization, power management, performance counter, virtualization, queue, or debug code reads or writes the computed MMIO address.

The `ixSQ_*` names are a separate indirect-index API surface. They are not normal MMIO offsets with base indexes; they identify SQ indexed registers selected through SQ indirect access mechanisms defined outside this chunk.

## State And Data Effects

This chunk has no mutable state and performs no reads or writes. Its constants are compile-time data used to locate hardware state.

State affected by consumers includes CP counters and fences, scratch and semaphore state, GDS atomics, stream-out and append paths, graphics pipeline stage counters, performance monitor selection/result state, RLC firmware and save/restore state, clock-gating controls, hypervisor/VF control state, VM/IOMMU/MARC/ATS state, PSP/security-visible GRBM state, and SQ wave debug state.

The `*_BASE_IDX` value is part of the address-calculation contract. In this chunk every visible base index is `1`, so an accidental change to `0` or another segment would redirect otherwise valid register offsets into a different address aperture.

## Dependencies

- This file depends on generated register-map conventions used throughout AMDGPU: `reg*` names for GC MMIO offsets, `reg*_BASE_IDX` names for base segment lookup, and `ix*` names for indirect indexed registers.
- Field semantics are not available in this offset header. They are supplied by the matching GC 9.4.3 shift/mask header and by hardware documentation or generator inputs outside this chunk.
- Absolute addresses require the SoC/IP base-address tables and macros used by AMDGPU register helpers. This chunk exposes offsets and segment indices, not final physical MMIO addresses by itself.
- Downstream users are expected in AMDGPU GC, RLC, CP, virtualization, performance counter, power-management, PSP/security, VM/IOMMU, and debug code paths.
- Adjacent chunks are required for syntactic and semantic completeness because this slice starts after a previous address-block header and ends before the full `sqind` indexed register list is complete.

## Risks And Invariants

- Exact numeric fidelity is the central invariant. These generated constants are hardware ABI data; changing one value can silently target the wrong register.
- Offset and `*_BASE_IDX` pairs must remain synchronized. Most normal `reg*` definitions in this chunk have an immediately following `*_BASE_IDX` definition, while `ixSQ_*` definitions intentionally do not.
- The range starts mid-block and mid-counter family. Local validation must not treat the missing low half of `regCP_NUM_PRIM_WRITTEN_COUNT0_LO` or the missing block header as a defect in this chunk.
- Duplicate offsets can be intentional aliases. The visible CP/ME RAM and GRBM CAM/HYP CAM aliases should not be collapsed or flagged as errors without checking the generated register database.
- Repeated performance-counter families are regular but not interchangeable. Copying a select/control/result macro from CPG, CPC, CPF, RLC, SQ, TCC, RMI, or other blocks into the wrong family would usually compile while programming unrelated hardware.
- Virtualization and security-facing registers in `hypdec`, `vmsharedhvdec`, and `pspdec` are high-risk surfaces. Incorrect offsets could affect VF isolation, IOV status reporting, IOMMU/ATS behavior, firewall reporting, or secure/privileged debug access.
- Because this file is generated, manual edits risk diverging from the authoritative ASIC register specification and from the matching mask/shift header.

## Unresolved Cross-Chunk References

- The address-block header and earlier definitions for the opening CP/graphics section are before line 4948.
- The low half of the first visible primitive counter pair, `regCP_NUM_PRIM_WRITTEN_COUNT0_LO`, is outside this chunk.
- The rest of the `sqind` indirect SQ register list continues after line 7416, including the rest of wave instruction/debug/temporary-register indices.
- Bit masks, shifts, reset values, and field-level meanings are outside this offset chunk.
- Actual call sites that decide when these registers are read or written are outside this header, so behavioral sequencing cannot be proven from this chunk alone.


### chunk_4df53e3788a1_0004 lines 7417-7450

# Chunk Research: chunk_4df53e3788a1_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_offset.h`
Line range: 7417-7450

## Scope

This chunk is the final slice of a generated-style AMD GC 9.4.3 register offset header. It is data-only C preprocessor content: no functions, structs, enums, storage objects, executable statements, or preprocessor conditionals appear in the requested range.

The visible lines define 31 `ixSQ_*` indirect Shader Queue register address constants in the `sqind` address block and then close the file include guard with `#endif`. The chunk starts in the middle of the SQ wave indirect register list and includes the end of the file.

## APIs And Data Defined

The public API surface is a set of preprocessor macros used as SQ indirect register indices:

- `ixSQ_WAVE_INST_DW1` through `ixSQ_WAVE_FLUSH_IB`: instruction-buffer/debug-related wave registers at indices `0x001b` through `0x001e`.
- `ixSQ_WAVE_TTMP0` through `ixSQ_WAVE_TTMP15`: temporary trap register indices at `0x026c` through `0x027b`.
- `ixSQ_WAVE_M0`: wave `M0` register index `0x027c`.
- `ixSQ_WAVE_EXEC_LO` and `ixSQ_WAVE_EXEC_HI`: low/high halves of the wave EXEC mask at `0x027e` and `0x027f`.
- `ixSQ_INTERRUPT_WORD_AUTO_*`, `ixSQ_INTERRUPT_WORD_CMN_*`, and `ixSQ_INTERRUPT_WORD_WAVE_*`: multiple symbolic views of interrupt word fields, all mapped to index `0x20c0`.

These are `ix`-prefixed indirect register offsets rather than `reg` MMIO offsets. They are intended to be supplied as the `INDEX` field when accessing SQ indirect data registers, not directly passed as normal SOC15 MMIO register offsets.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated register-map order:

1. Continue the `sqind` wave register index list already opened before this range.
2. Define TTMP, M0, and EXEC wave state indices.
3. Define alias-like interrupt word indices sharing the same `0x20c0` address.
4. Close the include guard for the header.

Runtime control flow exists in consumers such as `gfx_v9_4_3.c`, where helper functions program `regSQ_IND_INDEX`, read `regSQ_IND_DATA`, and pass some of these `ixSQ_*` constants into `wave_read_ind()`.

## State And Data Effects

This chunk has no direct state effects. It does not read or write hardware, allocate memory, mutate driver objects, or take locks.

The constants indirectly control which SQ wave/debug state is selected by consumer code. For example, `gfx_v9_4_3_read_wave_data()` reads `ixSQ_WAVE_INST_DW1`, `ixSQ_WAVE_EXEC_LO`, `ixSQ_WAVE_EXEC_HI`, `ixSQ_WAVE_IB_DBG0`, and `ixSQ_WAVE_M0` through SQ indirect access to collect wave debug data. If an index here is wrong, consumers may read the wrong wave state, misreport debug snapshots, or access an unsupported SQ indirect location.

The repeated interrupt-word names all share one numeric address. That indicates different symbolic interpretations of the same underlying SQ interrupt word rather than separate storage locations.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_3.c` includes `gc/gc_9_4_3_offset.h` and uses visible macros such as `ixSQ_WAVE_INST_DW1`, `ixSQ_WAVE_IB_DBG0`, `ixSQ_WAVE_M0`, `ixSQ_WAVE_EXEC_LO`, and `ixSQ_WAVE_EXEC_HI` in wave debug readout.
- The same consumer uses `regSQ_IND_INDEX`, `regSQ_IND_DATA`, and `SQ_IND_INDEX__*` field masks/shifts from the surrounding GC 9.4.3 offset and shift/mask headers to perform indirect reads.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_2.c` and `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gc_9_4_3.c` also include the GC 9.4.3 offset and shift/mask headers, although the visible wave-index macros are most directly tied to the GFX wave-debug path.
- `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_v9.c` includes the matching `gc/gc_9_4_3_sh_mask.h`; field layout and offset definitions must remain synchronized across the generated GC 9.4.3 register headers.
- Hardware register metadata generation is an external dependency. This header records the generated contract, but the local file alone does not prove the silicon-level correctness of each index.

## Risks And Invariants

- Boundary risk: the chunk begins at `ixSQ_WAVE_INST_DW1`; related wave state indices such as `ixSQ_WAVE_STATUS`, `ixSQ_WAVE_PC_LO`, `ixSQ_WAVE_PC_HI`, and `ixSQ_WAVE_INST_DW0` are immediately before this line range.
- These constants are SQ indirect indices, not normal MMIO offsets. Passing them to direct register access helpers would target the wrong address space.
- The TTMP sequence is contiguous from `0x026c` through `0x027b`, followed by `M0` at `0x027c` and EXEC at `0x027e`/`0x027f`. Gaps or off-by-one edits in this sequence could corrupt wave debug data interpretation.
- `ixSQ_WAVE_EXEC_LO` and `ixSQ_WAVE_EXEC_HI` are a split 64-bit concept. Consumers must preserve low/high ordering when serializing wave data.
- The interrupt word macros intentionally alias to `0x20c0`. Treating `AUTO`, `CMN`, and `WAVE` variants as separate physical registers would be a consumer-side interpretation bug.
- Macro names are global after inclusion. Including incompatible ASIC-family register headers in one translation unit can produce duplicate definitions or select the wrong SQ register-map version.
- The final `#endif` closes the file guard opened at the top of the file; removing or moving it would affect all inclusions of this generated header.

## Unresolved Cross-Chunk References

- The beginning of the `sqind` address block is before this chunk, including the `// addressBlock: sqind` comment and the base-address comment.
- Earlier wave state indices needed for a complete wave debug register set are before this range, including `ixSQ_DEBUG_STS_LOCAL`, `ixSQ_DEBUG_CTRL_LOCAL`, `ixSQ_WAVE_VALID_AND_IDLE`, `ixSQ_WAVE_MODE`, `ixSQ_WAVE_STATUS`, `ixSQ_WAVE_TRAPSTS`, `ixSQ_WAVE_HW_ID`, `ixSQ_WAVE_GPR_ALLOC`, `ixSQ_WAVE_LDS_ALLOC`, `ixSQ_WAVE_IB_STS`, `ixSQ_WAVE_PC_LO`, `ixSQ_WAVE_PC_HI`, and `ixSQ_WAVE_INST_DW0`.
- The file-level license, include-guard opening, and all earlier GC register blocks are outside this chunk.
- Bit-level field definitions for `regSQ_IND_INDEX` and related direct MMIO access registers are in the matching `gc_9_4_3_sh_mask.h` and earlier portions of this offset header, not in this final slice.
- Actual sequencing for selecting wave/SIMD/XCC, issuing forced indirect reads, and serializing the result buffer lives in consumer driver code such as `gfx_v9_4_3.c`, not in this macro-only header chunk.

