# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_37dd83e0d0cc_0001: lines 1-2468
- chunk_f39e1af67bb6_0002: lines 2469-4984
- chunk_0607878bcba8_0003: lines 4985-7448
- chunk_fb7a6f8206c9_0004: lines 7449-9972
- chunk_7e086ff29a46_0005: lines 9973-12442
- chunk_e0411b7d34ba_0006: lines 12443-13625

## Synthesized Findings

### chunk_37dd83e0d0cc_0001 lines 1-2468

# Chunk Research: chunk_37dd83e0d0cc_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h`
Line range: 1-2468

## Scope

This chunk is the opening portion of a generated AMD GC 10.3.0 register offset header. It contains the license, the beginning of the include guard `_gc_10_3_0_OFFSET_HEADER`, three SQ debug offset macros before the first address-block annotation, then register-offset macro pairs for several GC register blocks. The chunk stops in the middle of the `gc_padec` block at `mmPA_SC_BINNER_EVENT_CNTL_3`; the rest of PADEC and the include guard close are outside this chunk.

Within lines 1-2468 there are 2426 `#define` directives: 1213 register offset macros, 1212 `_BASE_IDX` companion macros, and the include-guard macro. Every complete register entry in this range has a paired base-index macro with value `0`; `mmPA_SC_BINNER_EVENT_CNTL_3` is split from its companion by the chunk boundary.

## APIs And Exposed Symbols

The "API" of this chunk is preprocessor symbols consumed by AMDGPU and related GC/IP helper macros. No functions, structs, enums, or executable statements are declared here.

Primary symbol families exposed here:

- `mmSQ_DEBUG_STS_GLOBAL`, `mmSQ_DEBUG_STS_GLOBAL2`, and `mmSQ_DEBUG` at lines 25-30. These appear before an address-block comment and map to offsets `0x10A9`, `0x10B0`, and `0x10B1`.
- `mmSDMA0_*` from the `gc_sdma0_sdma0dec` block, lines 32-1071. This covers SDMA0 global/control/status registers, GFX queue registers, PAGE queue registers, and RLC0 through RLC7 queue register windows.
- `mmSDMA1_*` from the `gc_sdma1_sdma1dec` block, lines 1074-2113. This mirrors the SDMA0 structure with offsets shifted by `0x0600`.
- `mmGRBM_*` and `mmVIOLATION_DATA_ASYNC_VF_PROG` from `gc_grbmdec`, lines 2116-2199. These expose global graphics register-bus manager control/status, soft reset, trap, scratch, fence, and violation data offsets.
- `mmCP_*` and two `mmCONFIG_RESERVED_REG*` entries from `gc_cpdec`, lines 2202-2355. These cover command processor CPC/CPF/ME/MEC/PFP/CE status, busy/stall counters, instruction pointers, ring read pointers, queue thresholds, queue availability, command index/data, and privileged violation address offsets.
- `mmVGT_*`, `mmWD_*`, `mmGE_*`, `mmCC_GC_*`, `mmGC_USER_*`, `mmIA_*`, and `mmPA_*` from the beginning of `gc_padec`, lines 2358-2468. These cover primitive assembly, vertex geometry/tessellation ring sizing, WD/IA UTCL1, shader-array config, DMA primitive/control, and early PA/SC binning/event controls.

Consumers are expected to use these symbols with AMDGPU register access helpers such as `SOC15_REG_ENTRY*`, `RREG32_SOC15_IP`, `WREG32_SOC15_IP`, and SDMA-specific offset helpers. Repository references show this exact header included by `amdgpu/sdma_v5_2.c`, `amdgpu/gfxhub_v2_1.c`, `amdgpu/amdgpu_amdkfd_gfx_v10_3.c`, and `pm/swsmu/smu11/vangogh_ppt.c`.

## Control Flow

There is no runtime control flow in this chunk. Preprocessor control flow begins with:

- License comment, lines 1-20.
- Include guard open, lines 22-23.

All remaining content is declarative macro data. The guard is not closed in this chunk because the file continues beyond line 2468.

The implicit driver control flow comes from downstream register-access code: callers choose a symbol, optionally combine it with an IP instance or SDMA instance offset, then perform MMIO reads/writes through AMDGPU helpers. For SDMA queues, the repeated register layout allows code to select a queue window by symbolic base register plus engine/queue-specific offset arithmetic.

## State Model

This header itself owns no mutable state. It encodes hardware register address state as compile-time constants:

- Register offset values are 16-bit-looking hexadecimal constants relative to the GC IP register namespace used by the SOC15 register access layer.
- `_BASE_IDX` values are all `0` in this chunk, indicating the base-address table index used by SOC15-style register addressing for these symbols.
- SDMA0 and SDMA1 contain matching logical register sets. SDMA1 offsets are consistently `0x0600` higher than the corresponding SDMA0 offsets in this range, matching the `gc_sdma1_sdma1dec` block base shift.
- Queue register windows repeat across `GFX`, `PAGE`, and `RLC0` through `RLC7`, with each window exposing ring buffer control/base/read/write pointer, polling address, indirect buffer, skip/context/doorbell/status, watermark, CSA, preempt, AQL, minor pointer update, and mid-command data/control registers.

## Dependencies

Direct textual dependencies inside this chunk are minimal:

- It depends on C preprocessing and include-guard semantics only.
- It has no `#include` directives.
- Register field masks, shifts, and reset defaults are not in this offset header. They are expected from adjacent generated headers such as `gc_10_3_0_sh_mask.h` and `gc_10_3_0_default.h`.
- Correct interpretation depends on AMD GC 10.3.0 hardware register maps and the AMDGPU SOC15 GC IP addressing layer.

Observed downstream dependencies in the repository include:

- `amdgpu/sdma_v5_2.c` includes this header and uses `mmSDMA0_GFX_RB_CNTL` through `sdma_v5_2_get_reg_offset(...)` for SDMA ring setup and updates.
- `amdgpu/gfx_v10_0.c` references `mmCP_CPC_STATUS` in register-name tables.
- `amdgpu/gfxhub_v2_1.c` includes this GC 10.3.0 offset header for graphics hub programming.
- `pm/swsmu/smu11/vangogh_ppt.c` includes this header for Van Gogh SMU/GFX register interaction.

## Risks And Sharp Edges

- The chunk is generated register data. Manual edits risk desynchronizing offsets from the hardware specification and from paired `_sh_mask`/`_default` headers.
- The file-level include guard is opened here but not closed in this chunk. Tools analyzing only this range must not infer a malformed header from the missing `#endif`.
- The PADEC block is cut off at line 2468. Any summary of `gc_padec` from this chunk is incomplete.
- `mmCP_RB0_RPTR` and `mmCP_RB_RPTR` both map to `0x0f60` in lines 2296-2299. This appears intentional aliasing, but consumers must avoid treating unique macro names as proof of unique hardware offsets.
- SDMA0 and SDMA1 are almost mirror images with a fixed offset delta. A generation or copy error in either side would be easy to miss visually because of the high repetition.
- Symbol names are globally preprocessor-visible after inclusion. Including multiple ASIC offset headers with overlapping `mm*` names in the same translation unit can create macro redefinition hazards unless the existing AMDGPU include structure isolates them.
- `_BASE_IDX` is uniformly `0` here. If future ASIC variants use nonzero base indices, code that assumes `0` from this header pattern may fail when moved across generated headers.

## Unresolved Cross-Chunk References

- The remainder of `gc_padec` begins immediately after this chunk with `mmPA_SC_BINNER_EVENT_CNTL_3_BASE_IDX` and additional PA/SC registers, followed by later address blocks such as `gc_sqdec`. A complete PADEC map requires the next chunk.
- The include guard close and any trailing definitions are outside this range.
- Bit-level meanings for all registers are outside this offset header and must be resolved through the corresponding shift/mask header and AMDGPU call sites.
- Runtime semantics for writes to SDMA, GRBM, CP, VGT, GE, WD, IA, and PA registers are not visible here; they must be inferred from driver users and hardware documentation.
- The three `mmSQ_DEBUG*` entries at lines 25-30 are in the file before the first address-block annotation, while the main SQ block appears later outside this chunk. Their address-block ownership should be confirmed against later chunks or the generator source.


### chunk_f39e1af67bb6_0002 lines 2469-4984

# Chunk Research: chunk_f39e1af67bb6_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h`
Line range: 2469-4984

## Overview

This chunk is a generated AMDGPU GC 10.3.0 register-offset header fragment. It contains C preprocessor constants only: `#define` entries for `mm*` register offsets and matching `*_BASE_IDX` entries, plus `// addressBlock` comments that group registers by hardware decoder block. There are no functions, structs, enums, executable statements, or conditional branches in the requested line range.

The chunk starts in the tail of the preceding PA/SC block: line 2469 is only `mmPA_SC_BINNER_EVENT_CNTL_3_BASE_IDX`, while the paired offset macro is in the previous chunk. It then covers PA/SC binner and FIFO registers, SQ/SQC/LDS, shader SPI/SX/TD/TA/GDS/RB/GCEA/RMI/GCR/UTCL1/GCVM/GCMC/TCP/TCI/SH, CP command processor, SPI pipe arbitration/debug, and the beginning of the CP HQD block. It ends at `mmCP_HQD_DEQUEUE_REQUEST` on line 4984; that register's `_BASE_IDX` pair is on line 4985 outside this chunk.

## APIs

The exported API is the set of symbolic register-offset macros used by AMDGPU register access helpers such as `SOC15_REG_OFFSET()`, `RREG32_SOC15()`, `WREG32_SOC15()`, and RLC/KFD variants. Every visible non-boundary register macro expands to a hexadecimal register offset, and each normal entry is paired with a `*_BASE_IDX` macro expanding to `0`.

Important visible macro groups:

- Tail PA/SC/PH block, lines 2469-2511: binner timeout/perf controls, PA/SC enhancement and override registers, PH FIFO/enhance registers, sideband delays, DSM control, and tile steering override. This chunk starts with only the `_BASE_IDX` half of `mmPA_SC_BINNER_EVENT_CNTL_3`.
- `gc_sqdec`, lines 2514-2663, base address `0x8c00`: 74 SQ/SQC/LDS registers from `mmSQ_CONFIG` through SQC I-cache/D-cache UTCL0 controls/status. Families include shader memory bases/config, SQ watchdog/watchpoint registers, thread trace buffers/status/counters, indirect SQ index/data, load-balance counters, EDC/FUE counters, and UTCL0 cache controls.
- `gc_shsdec`, lines 2666-2795, base `0x9000`: 64 shader/SPI/SX registers, including SPI wave/config/EDC controls, wave lifetime limit/status registers, load-balance and WGP masks, GDS credits, export/scoreboard buffer sizes, active wave counts, and P0/P1 trap screen addresses and GPR minima.
- `gc_tpdec`, `gc_gdsdec`, and `gc_rbdec`, lines 2798-2951: texture/TA status and scratch registers, GDS config/fault/EDC/DSM registers, and DB/CB/GB render-backend controls such as stutter controls, cache controls, backend maps, redundancy, and user backend-disable registers.
- `gc_gceadec2`, `gc_spipdec2`, `gc_gceadec3`, and `gc_rmi_rmidec`, lines 2954-3061: GCEA miscellaneous/latency/DSM/GL2C/probe/error controls, SPI PQEV/export throttle controls, a GCEA RRET memory reserve register, and RMI general status, xbar, UTCL1, scoreboard, clock, spare, and redundancy registers.
- `gc_dbgu_gfx_dbgudec`, lines 3064-3065: address block marker only; no register macros are visible in this chunk for this block.
- `gc_pmmdec` and `gc_utcl1dec`, lines 3068-3095: GCR/PMM command/status/PIO controls and UTCL1 controls/status.
- `gc_gcvml2pfdec`, lines 3098-3175: 38 GCVM L2 PF registers covering L2 control/status, dummy and real protection fault reporting/default addresses, identity apertures, parity/IH logging, GCR control, walker throttling, and PTE-cache dump controls.
- `gc_gcvml2vcdec`, lines 3178-3619: 220 GCVM virtual-context registers. This is the largest VM table in the chunk and includes context 0-15 controls, invalidate engine 0-17 sem/request/ack registers, per-engine invalidate address ranges, context 0-15 page table base/start/end address pairs, and per-PFVF PTE-cache fragment-size registers.
- `gc_gcvmsharedpfdec` and `gc_gcvmsharedvcdec`, lines 3622-3693: shared VM/NB/GCMC registers for MMIO aperture limits, top-of-DRAM, FB/system aperture defaults, steering, virtualization reset requests, memory power, cacheable/local HBM ranges, XGMI LFB, FB noalloc, harvest bypass groups, FB/AGP/system aperture locations, and MX L1 TLB control.
- `gc_gceadec` and `gc_tcdec`, lines 3696-3809: DRAM and IO GCEA client/group/VC maps, priority aging/queueing/fixed/urgency/quantum controls, plus TCP invalidate/status/EDC and TCI status/control.
- `gc_shdec`, lines 3812-4335: 261 shader and compute user-SGPR/programming registers. It covers PS, VS, GS/ES, HS/LS shader program resources, checksums, program address pairs, user-data slots 0-31, request controls, user accumulators, compute dispatch dimensions/start/thread counts, compute program addresses/resources/VMID/limits, static thread management aliases, dispatch IDs, checksums, relaunch/wave restore, compute user data 0-15, and reserved SH registers.
- `gc_cppdec`, lines 4338-4835: 248 CP/CPC/CPG/CPF registers, including EOP wait, interrupt/status/PASID/error, UTCL1 controls/errors/status, ring buffer base/control/read/write pointers, ring priority aliases, process quantum, doorbell ranges/clear, ME/MEC pipe interrupt status and priorities, microcode program counter/intr routine starts, context/VMID/preemption/suspend state, GFX HPD/HQD/CE queue controls, CP DMA watch registers, JT status, fetcher/source, timestamp offsets, soft reset, and CPC GFX control.
- `gc_spipdec`, lines 4838-4921: 41 SPI arbitration, pipe percentage, debug/trap, compute queue reset, CU resource reservation/enables, context save, feature, and shader resource limit controls.
- `gc_cpphqddec`, lines 4924-4984: first 30 CP HQD/PQ/IB/IQ registers from `mmCP_HPD_MES_ROQ_OFFSETS` through `mmCP_HQD_DEQUEUE_REQUEST`. The chunk stops before the `_BASE_IDX` for the final macro and before the remainder of the HQD block.

Intentional shared offsets are visible. Examples include `mmSQ_WREXEC_EXEC_HI` and `mmSQ_WREXEC_EXEC_LO` both at `0x1151`; compute destination/static thread management aliases at `0x1bb6`, `0x1bb7`, `0x1bb9`, and `0x1bba`; CP ring aliases such as `mmCP_RB0_BASE`/`mmCP_RB_BASE`; CPC/CP DDID aliases at `0x1e6b`-`0x1e6d`; `mmCP_RB0_ACTIVE`/`mmCP_RB_ACTIVE`; `mmCPG_RCIU_CAM_DATA` phase aliases at `0x1f45`; and `mmCP_HPD_MES_ROQ_OFFSETS`/`mmCP_HPD_ROQ_OFFSETS` at `0x1fa4`.

## Control Flow

There is no runtime control flow. The only ordering is declaration order, which follows the generated GC 10.3.0 register map:

1. Finish the visible suffix of a PA/SC block.
2. Emit address-block sections in increasing register-offset order, starting with `gc_sqdec` and ending inside `gc_cpphqddec`.
3. Within repeated hardware families, emit contiguous numeric tables such as context 0-15 VM controls, invalidate engine 0-17 sem/request/ack/address ranges, shader user-data slots 0-31, and CP ring/HQD queue register groups.
4. Pair most offset macros with immediate `*_BASE_IDX` macros.

Executable behavior is in consumers that include this header and pass these constants to register access macros. This file fragment only provides compile-time numeric constants.

## State

The chunk represents hardware address state, not C storage. Each `mm*` macro names a GC hardware register offset, and each `_BASE_IDX` macro names the SOC15 base-index selector for that register. In this visible range all `_BASE_IDX` values are `0`.

Major hardware state represented by names in this chunk:

- PA/SC binner, packetizer, sideband, FIFO, enhancement, DSM, and tile steering state.
- SQ/SQC/LDS shader core configuration, memory apertures, watchpoints, thread tracing, indirect SQ access, counters, EDC, and instruction/data cache UTCL0 state.
- SPI wave scheduling, lifetime accounting, WGP masks, shader export/scoreboard buffering, trap screen registers, arbitration, compute queue reset, and CU resource reservation.
- Texture, GDS, DB/CB/RB, TCP/TCI, RMI, GCEA, GCR, PMM, and UTCL1 status/control state.
- GCVM L2 and GCMC virtual memory state for context control, page-table address windows, invalidate engines, protection fault reporting, dummy page faults, aperture defaults, FB/AGP ranges, XGMI LFB, and TLB control.
- Shader stage programming state for PS, VS, GS/ES, HS/LS, and compute: program address pairs, resource registers, user data, accumulators, dispatch dimensions, dispatch packet/scratch address, VMID, and resource limits.
- Command processor state for CP rings, doorbells, interrupts, priorities, VMID reset/preempt, suspend/resume, DDID tracking, GFX HQD/CE queue descriptors, DMA watches, timestamps, soft reset, and HQD/PQ/IB/IQ queue controls.

The repeated table structure is itself meaningful state: some consumers compute strides from neighboring register macros, for example VM context distance from `mmGCVM_CONTEXT1_CNTL - mmGCVM_CONTEXT0_CNTL`. Alias macros with the same numeric offset should be treated as intentional alternative names for the same hardware address, not as duplicate-definition bugs.

## Dependencies

This chunk depends on the rest of `gc_10_3_0_offset.h` for the include guard, license header, earlier address blocks, the beginning of the PA/SC register pair split at line 2469, and the continuation of the CP HQD block after line 4984. Lines 2469-4984 are not a standalone header.

The companion headers `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_sh_mask.h` and `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_default.h` provide field masks/shifts and default values for the same generated register map. Offset macros here identify registers; mask/default macros elsewhere interpret or initialize fields inside those registers.

Visible consumers in this tree include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v2_1.c`, which includes this offset header with the matching mask/default headers and uses `mmGCVM_CONTEXT0_CNTL`, `mmGCVM_CONTEXT1_CNTL`, and related GCVM offsets for VM context programming and saved state.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v10_0.c`, which uses macros such as `mmSQ_CONFIG` and `mmCP_HQD_DEQUEUE_REQUEST` for golden settings, queue dequeue, and GFX/compute setup paths.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v10_3.c`, which includes this header and writes `mmCP_HQD_DEQUEUE_REQUEST` for KFD queue control.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v5_2.c` and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/vangogh_ppt.c`, which include the GC 10.3.0 offset/mask headers for ASIC-specific register access.

Sibling generated headers such as `gc_10_1_0_offset.h`, `gc_9_0_offset.h`, and `gc_9_2_1_offset.h` define similar symbolic registers at different offsets for other ASIC versions. Consumers must include the header that matches the active IP version.

## Risks

- A wrong numeric offset can make low-level driver code read or write an unrelated hardware register. In this chunk, affected areas include VM translation, shader dispatch, command queues, doorbells, traps, cache invalidation, protection faults, and render/backend controls.
- Boundary splits are easy to misread. Line 2469 is an orphan `_BASE_IDX` from the previous register definition, and line 4984 is an offset macro whose `_BASE_IDX` is outside the requested range.
- Several offsets are intentionally shared by aliases. Tools that enforce one-name-per-offset would incorrectly flag valid generated aliases; tools that assume alias names are interchangeable may miss semantic differences between old/new naming or phase-specific names.
- Repeated generated families are vulnerable to copy/generator drift: context 0-15, invalidate engines 0-17, shader user-data slots 0-31, CP ring aliases, and CU reserve/enables differ only by small numeric suffixes.
- The chunk contains sparse offset ranges and address-block base comments. Consumers must use the provided symbolic constants rather than assuming contiguous MMIO coverage or deriving addresses solely from comment base addresses.
- All `_BASE_IDX` values in this range are `0`; code that hardcodes this from the visible chunk may be wrong for other GC headers or other IP blocks.
- Field interpretation is absent here. Writing a register offset with masks from the wrong `_sh_mask.h` version can compile but program invalid bits.
- Generated headers should normally be regenerated from the hardware register database. Manual edits risk divergence from mask/default headers and from firmware or register-list expectations.

## Unresolved Cross-Chunk References

- The matching offset macro for `mmPA_SC_BINNER_EVENT_CNTL_3_BASE_IDX` is before line 2469, so the complete PA/SC binner event-control sequence requires the previous chunk.
- Address-block context before the tail PA/SC definitions is outside this range; the visible PA/SC suffix has no local `addressBlock` marker in this chunk.
- `mmCP_HQD_DEQUEUE_REQUEST_BASE_IDX` is on line 4985, immediately after the requested range, and the rest of the `gc_cpphqddec` HQD block continues in the next chunk.
- Include guard, header-level comments, and earlier GC 10.3.0 blocks such as SDMA and earlier PA/SC registers are outside this range.
- Companion shift/mask/default definitions for these offsets are outside this chunk in `gc_10_3_0_sh_mask.h` and `gc_10_3_0_default.h`.
- Consumer-side control flow is outside this header. The chunk reveals register names and grouping, but not the exact sequencing used by GFX, KFD, VM hub, SDMA, or SMU code when programming these registers.


### chunk_0607878bcba8_0003 lines 4985-7448

# Chunk Research: chunk_0607878bcba8_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h`
Line range: 4985-7448

## Scope And Purpose

This chunk is part of a generated AMD GPU Graphics Core 10.3.0 register-offset header. It contributes preprocessor constants for memory-mapped register offsets and companion base-index constants used by AMDGPU/KFD code when addressing GC hardware blocks. There are no C functions, structs, enums, executable statements, or local include dependencies in this range.

The visible API surface is entirely macro based:

- `mm<REGISTER_NAME>` expands to a numeric register offset.
- `mm<REGISTER_NAME>_BASE_IDX` expands to the register base aperture selector, either `0` or `1` in this chunk.
- Address block comments group related registers and show the hardware block's base address, but the actual macro value is the offset token consumed by register-access helpers elsewhere in the driver.

## Address Block Map

The chunk starts in the middle of the previous address block:

- Lines 4985-5068: tail of `gc_cpphqddec`, base address `0xc800`, covering compute queue HQD/MQD offsets such as `mmCP_HQD_DMA_OFFLOAD`, queue semaphore/message/atomic registers, HQ scheduler/status/control aliases, EOP/context-save registers, AQL and PQ write pointers, DDID counters, and dequeue status. The address-block header is before this chunk at lines 4924-4925.
- Lines 5072-5078: `gc_didtdec`, base address `0xca00`, defining DIDT indirect index/data and auto-increment enable registers.
- Lines 5082-5130: `gc_gccacdec`, base address `0xca10`, defining GC CAC/EDC/throttle/performance and indirect CAC access registers.
- Lines 5134-5166: `gc_tcpdec`, base address `0xca80`, defining TCP watchpoint address/control registers, UTCL0 status, and TCP performance-counter filter registers.
- Lines 5170-5354: `gc_gdspdec`, base address `0xcc00`, defining GDS/GWS/OA VMID allocation, reset, context-switch, and memory-clean offsets.
- Lines 5358-6640: `gc_gfxdec0`, base address `0x28000`, defining a large context-register aperture for DB, PA, SPI, SX, CB, VGT, GE, IA, WD, and related graphics pipeline state.
- Lines 6644-7300: `gc_gfxudec`, base address `0x30000`, defining CP user-config, pipeline stats, scratch, coherency, DMA, command-buffer, indirect draw/dispatch, UMD VGT/GE/WD state, trap/debug, SQC, DB query counters, GDS access/atomic, and SPI remap offsets.
- Lines 7304-7448: start of `gc_cprs64dec`, base address `0x32000`, defining MES control/status, RISC-V-like machine register, timer/cycle, doorbell, debug pointer, and general-purpose register offsets. This block continues after the chunk.

Within lines 4985-7448 there are 1218 non-`BASE_IDX` register macros and 1218 matching `BASE_IDX` macros. The first 178 `BASE_IDX` definitions are `0`; after entry into `gc_gfxdec0`, most visible registers use base index `1`.

## API Surface

The exported names are intended to be included by low-level AMD register programming code, usually together with matching `*_sh_mask.h` headers that define bit positions and masks. The chunk does not define accessor functions; callers are expected to pass these macros to driver register read/write helpers such as `RREG32`, `WREG32`, SOC15-style register-address macros, or generated tables in other files.

Important macro families visible here:

- `CP_HQD_*` and `CP_MQD_*`: compute hardware queue descriptor, memory queue descriptor, queue pointer, EOP, AQL, context-save, GDS-resource, and dequeue state offsets.
- `DIDT_*`, `GC_CAC_*`, `GC_EDC_*`, `GC_THROTTLE_*`: power, current/activity control, error-detection/control, throttling status, and indirect power/performance register access.
- `TCP_*`: texture cache processor watchpoint and performance filtering offsets.
- `GDS_*`, `GWS_*`, `OA_*`: global data share allocations by VMID, ordered-append resources, global wave sync resources, context-switch counters, memory clean, direct read/write, burst, and atomic access offsets.
- `DB_*`, `CB_*`, `PA_*`, `SPI_*`, `SX_*`, `VGT_*`, `GE_*`, `IA_*`, `WD_*`: graphics context state for depth buffer, color buffer render targets, viewport/scissor/clip/rasterizer state, shader input interpolation, blending, tessellation/geometry/streamout, draw dispatch, and input assembler controls.
- `CP_*` in `gc_gfxudec`: command processor counters, scratch registers, append/fence registers, coherency windows, DMA command buffers, indirect draw/dispatch addresses, completion status, metadata base addresses, and sample status.
- `RLC_GPM_*`, `GRBM_GFX_INDEX`, `SQ_THREAD_TRACE_USERDATA_*`, `SQC_CACHES`: runtime, indexing, tracing, and shader cache-related user-config offsets.
- `CP_MES_*`: micro-engine scheduler program counter, interrupt vector/control, scratch/index registers, machine status/cause/address/timer/cycle CSRs, pipe priorities, process quantum, doorbells, and general-purpose registers.

Several names intentionally alias the same numeric offset, for example `mmCP_HQD_DMA_OFFLOAD` and `mmCP_HQD_OFFLOAD` at `0x1fc2`, `mmCP_HQD_HQ_SCHEDULER0` and `mmCP_HQD_HQ_STATUS0` at `0x1fc9`, `mmCP_HQD_HQ_CONTROL0` and `mmCP_HQD_HQ_SCHEDULER1` at `0x1fca`, and `mmCP_MES_INTR_ROUTINE_START` and `mmCP_MES_MTVEC_LO` at `0x2801`. These aliases appear to provide semantic names for the same hardware location depending on firmware or programming context.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative:

1. A comment names an address block and base address.
2. Each hardware register receives one offset macro.
3. The immediately following `_BASE_IDX` macro records the base-index selector for the same register.
4. Repeated indexed families, such as VMID allocations, viewport/scissor arrays, SPI input controls, color target slots, pipe counters, and MES general-purpose registers, are listed in numeric order so consumers and generated tooling can infer regular register layouts.

The chunk boundary itself interrupts two declarative sequences: the HQD sequence began before line 4985, and the MES sequence continues after line 7448.

## State And Data Model

This header does not hold mutable software state. It models hardware state by assigning stable symbolic names to MMIO/register offsets. The state represented by the macros includes:

- Compute queue/HQD state: queue activity, offload, semaphores, message types, atomic pre-ops, queue/EOP pointers, context-save areas, DDID tracking, and dequeue status.
- Power/performance state: DIDT indirect registers, GC CAC/EDC thresholds/status/overflow, throttle controls, and performance counters.
- Memory sharing state: per-VMID GDS ranges and sizes, GWS/OA VMID allocation, reset masks, context-switch counters, and GDS memory operations.
- Graphics context state: render target/depth/stencil resources, viewport/scissor arrays, shader input controls, primitive assembly, tessellation, streamout, multisampling, color target slots, compression/DCC metadata, and extended address fields.
- Command processor/user-config state: append/fence/scratch/coherency/DMA/IB command buffer and indirect draw/dispatch registers.
- MES firmware-visible state: control, interrupt, machine CSR-like registers, counters/timers, doorbells, and general-purpose registers.

The `_BASE_IDX` value is part of the addressing state model. Callers must combine the offset and the matching base index consistently; using the right offset with the wrong base index can address the wrong MMIO aperture.

## Dependencies And Integration Points

Direct dependencies in this chunk are limited to the C preprocessor and the surrounding header guard defined earlier in the file. Practical integration dependencies are external:

- AMDGPU register access helpers consume these `mm*` symbols and their `_BASE_IDX` companions.
- Matching generated shift/mask headers are needed to interpret or set individual bitfields of the registers named here.
- ASIC-specific code for GC 10.3.0 depends on these exact numeric offsets matching hardware documentation and firmware expectations.
- Any table-building scripts or generated register databases must preserve alias definitions, sparse address gaps, block comments, and the one-to-one pairing between register macros and `_BASE_IDX` macros.

## Risks

- Generated-header drift: manual edits or regeneration from a mismatched register database could silently corrupt hardware programming because these constants compile as ordinary preprocessor values.
- Alias handling: tools that assume unique offset values may incorrectly flag or collapse intentional aliases such as HQD scheduler/status/control names, append/fence low-part aliases, atomic pre-op aliases, and MES interrupt/vector aliases.
- Boundary truncation: this chunk alone is not enough to reconstruct the full `gc_cpphqddec` or `gc_cprs64dec` blocks because it starts and ends inside active register families.
- Base-index mismatch: most later definitions in this range use `_BASE_IDX 1` while earlier definitions use `0`; consumers that ignore `_BASE_IDX` can produce wrong register addresses.
- Repeated-family off-by-one risk: indexed families such as 16 viewports, 32 SPI PS input controls, 8 color targets, 4 streamout buffers, and MES GP registers are easy to miscount when generating tables or loops.
- Reserved or compatibility names: macros such as `mmDB_RESERVED_REG_*`, `mmUCONFIG_RESERVED_REG*`, and semantically duplicated aliases should not be treated as normal feature registers without hardware documentation.

## Unresolved Cross-Chunk References

- The `gc_cpphqddec` address-block header and earlier HQD/MQD register definitions are before line 4985. The immediately preceding visible sequence includes `mmCP_HQD_DEQUEUE_REQUEST` at line 4984; this chunk starts with its `_BASE_IDX` companion at line 4985.
- The complete meaning of all bitfields is unresolved in this offset header and must be read from matching GC 10.3.0 shift/mask headers and AMDGPU call sites.
- The `gc_cprs64dec` block continues after line 7448 with `mmCP_MES_GP6_LO_BASE_IDX`, `mmCP_MES_GP6_HI`, GP7-GP9 registers, DM index/data, performance count control, and pending interrupt registers.
- The next address block after this chunk is `gc_gusdec` beginning at line 7474, so any merged report should include that continuation when describing the full file's register map.


### chunk_fb7a6f8206c9_0004 lines 7449-9972

# Chunk Research: chunk_fb7a6f8206c9_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h`
Line range: 7449-9972

## Scope

This chunk is a generated AMD GC 10.3.0 register-offset header segment. It contains only preprocessor constants: `mm...` register offset macros and matching `mm..._BASE_IDX` macros, with address-block comments used as grouping metadata. There are no C functions, structs, enums, runtime branches, or local includes in this slice.

The chunk starts inside the previous `CP_MES` register block and ends inside `gc_hypdec`, so both edges require neighboring chunks for full block context.

## APIs and Definitions

The public surface is the set of macros exported to AMDGPU/DRM code that programs GC hardware registers:

- Register offset macros such as `mmGUS_IO_RD_COMBINE_FLUSH`, `mmRLC_CNTL`, `mmCGTT_CP_CLK_CTRL`, and `mmCP_HYP_PFP_UCODE_ADDR`.
- Matching base-index macros such as `mmGUS_IO_RD_COMBINE_FLUSH_BASE_IDX`; every visible base-index value in this chunk is `1`.
- Address-block comments partition the constants by hardware decode region and list a block base address, but the C-visible API remains the macro names and values.

Major visible address blocks and macro families:

- Lines 7449-7473 continue a prior block with the tail of `CP_MES`: general-purpose registers `GP6` through `GP9`, MES data-memory index/data registers, performance count control, and pending-interrupt status.
- `gc_gusdec` at base `0x33000`: `GUS` IO/DRAM priority, queueing, urgency, quantization, SDP credit/reserve/request controls, misc/error/latency status, L1 channel/SA traffic counters, and write-response FIFO control.
- `gc_gl1dec`, `gc_chdec`, and `gc_gl2dec`: GL1/CH/GL2 arbitration, burst masks, pipe steering, status, GL2 cache control, address-match, writeback/invalidate, soft reset, and lookup-buffer counter controls.
- `gc_perfddec`: low/high performance counter result registers for CP, GRBM, GE, SPI, SQ, TCP, GDS, GL2, CH, CB/DB, RLC, RMI, UTCL1, GCR, PA, GL1A, CHA, and GUS.
- VM L2 and SDMA performance result blocks: `gc_gcvml2prdec`, `gc_gcvml2perfddec`, and `gc_sdma0` through `gc_sdma3` result counters.
- `gc_perfsdec`: performance-counter select/config/mode/window/result-control registers for the same broad graphics/performance domains.
- VM L2 and SDMA performance select/config blocks: `gc_gcvml2pldec`, `gc_gcvml2perfsdec`, and `gc_sdma0` through `gc_sdma3` selector/config registers.
- `gc_grtavfsdec`: RTAVFS indirect register address/data, pattern, command/status, direct-request, temperature, and clock-control aliases under both `GRTAVFS` and `RTAVFS` names.
- `gc_rlcdec`: the largest block in this chunk, covering RLC control/status, safe-mode handshakes, timers, interrupts, microcode controls, debug/GPM state, clock counters, power-gating and clock-gating controls, save/restore memory programming, SRAM/JTAG access, SRM/DRM registers, PACE/scratch controls, reserved SMU messages, RLCV/SMU messages, SMU GRBM/GFXCLK controls, virtual function controls, doorbells, and XT doorbell data.
- `gc_rlcrdec`: RLC SPP CAM and PACE scratch address/data accessors.
- `gc_rlcsdec`: RLC secure/secondary decoder registers, including decoder boundaries, exception/general registers, CGCG and SMU GFXCLK controls, deep-sleep controls, GPM status, IOV status, GRBM reset/idle controls, power-brake controls, interrupt-handler registers, SPM/SQTT mode, bootload status/ID, KMD log controls, and `DEC_END`.
- `gc_pwrdec`: power and clock-gating controls for CGTS, CGTT clocks across SPI/PC/BCI/VGT/IA/WD/GS/PA/SC/SQ/SX/TCPI/GDS/DB/CB/GL2/CP/RLC/RMI/TCPF/GCR/UTCL1/GCEA/SE/GC/GRBM/GUS/PH domains.
- `gc_hypdec`: begins hypervisor-visible CP microcode address/data aliases for PFP, ME, and CE. The block continues after this chunk.

## Control Flow

There is no executable control flow. Consumers choose register names at compile time, and register accessor macros/functions elsewhere expand these constants into MMIO indices. The only sequencing implied by this chunk is hardware/register-layout ordering, not C execution order.

## State

The state represented here is static hardware register identity:

- Offset values are fixed numeric register indices for GC 10.3.0.
- `_BASE_IDX` values identify the register base aperture used by the AMD register-access framework; all visible entries use base index `1`.
- Several logical aliases intentionally share one offset, for example `mmGRTAVFS_RTAVFS_REG_ADDR` and `mmRTAVFS_RTAVFS_REG_ADDR`, `mmRLC_GPM_STAT` and `mmRLC_RLCS_GPM_STAT`, and the `CP_HYP_*` names that alias non-HYP CP microcode registers at the end of the chunk.

## Dependencies

This header depends on the generated AMD register naming contract used throughout the AMDGPU driver:

- Callers must include the correct ASIC-specific offset header for GC 10.3.0 before using these `mm...` names.
- Bitfield semantics are not present here; callers need sibling mask/shift headers or hardware documentation to interpret register contents safely.
- Register access helpers elsewhere must combine the offset macro and matching `_BASE_IDX` correctly. This chunk provides names and indices only, not read/write policy, reset values, or synchronization rules.

## Risks

- Manual edits are high risk because these constants mirror hardware decode tables; a one-value drift silently redirects MMIO to another register.
- The chunk starts on `mmCP_MES_GP6_LO_BASE_IDX`, while the paired `mmCP_MES_GP6_LO` definition is outside the requested range. Any per-block analysis must merge with the prior chunk.
- The chunk ends after `mmCP_CE_UCODE_DATA_BASE_IDX`; additional `gc_hypdec` microcode aliases continue in the next chunk.
- Alias pairs sharing offsets are probably intentional compatibility names. Deduplicating them mechanically would break source compatibility for callers using either spelling.
- Performance-counter families have repeated low/high, select/select1, cfg/mode, and result-control naming patterns across many blocks; copy/paste or generated-code corruption would be hard to detect without comparing against the authoritative register database.
- An orphan-looking `// base address: 0x3a000` comment appears just before `gc_grtavfsdec`; interpreting whether it belongs to the preceding SDMA3 performance-select region or a generator artifact requires adjacent generator/source context.

## Unresolved Cross-Chunk References

- Prior chunk: full `CP_MES` address-block metadata and the missing `mmCP_MES_GP6_LO` value immediately before line 7449.
- Next chunk: remainder of `gc_hypdec`, including later CP hypervisor/microcode and instruction-cache register definitions.
- External generated headers: mask/shift definitions and any register-list metadata that explain field-level meanings for the offsets in this chunk.


### chunk_7e086ff29a46_0005 lines 9973-12442

# Chunk Research: chunk_7e086ff29a46_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h`
Line range: 9973-12442

## Scope

This chunk is a generated-style AMD GC 10.3.0 register offset header slice. It contains preprocessor constants only: 2,434 visible `#define` lines, split evenly between 1,217 register-offset macros and 1,217 matching `_BASE_IDX` macros. There are no functions, structs, enums, storage objects, or executable statements in this range.

The range starts inside the preceding `gc_hypdec` address block and then defines several hypervisor, VM, PSP, and SDMA address blocks. It ends inside the `gc_sdma3_sdma3dec` block while defining `mmSDMA3_RLC5_*`, so the SDMA3 RLC channel family continues in a following chunk.

## APIs And Data Defined

The exported API is a macro namespace consumed by AMDGPU/SOC15 register access helpers. Each `mm...` macro provides a register offset, and each adjacent `..._BASE_IDX` macro selects the MMIO base aperture index used by the access layer.

Major address blocks and register families in this chunk:

- Lines 9973-10268 continue `gc_hypdec` from base address `0x3e000`, using base index `1`. The visible tail includes CP microcode access aliases, instruction/data-cache base and operation registers for PFP/ME/CE/CPC/MES, MES local aperture and bounds registers, GRBM SR/CAM controls, RLC GPU IOV scheduling/control/status registers, RLC microcode and scratch/IRAM/DRAM/ARAM windows, and RLC GPU IOV SDMA status/busy status for SDMA0 through SDMA7.
- Lines 10271-10310 define `gc_sdma0_sdma0hypdec` at base address `0x3e200`, base index `1`. The block exposes SDMA0 hypervisor-visible microcode, VM context, active function, virtual reset, VF enable, context/public register typing, VM control, and broadcast microcode address/data registers.
- Lines 10313-10348 define `gc_sdma1_sdma1hypdec` at base address `0x3e280`, base index `1`, with the same SDMA hypervisor pattern as SDMA0 except no visible broadcast microcode pair in this chunk.
- Lines 10351-10386 define `gc_sdma2_sdma2hypdec` at base address `0x3e300`, base index `1`, again covering SDMA2 hypervisor microcode, VM context, active function, reset, VF enable, context/public register typing, and VM control.
- Lines 10389-10424 define `gc_sdma3_sdma3hypdec` at base address `0x3e380`, base index `1`, with the same SDMA3 hypervisor-visible register set.
- Lines 10427-10548 define `gc_gcvmsharedhvdec` at base address `0x3ea00`, base index `1`. This block includes `GCMC_VM_FB_SIZE_OFFSET_VF0` through `VF31`, GCVM IOMMU MMIO/control/performance registers, four MARC base/reloc/length low/high windows, and `GCMC_VM_XGMI_GPUIOV_ENABLE`.
- Lines 10551-10562 define `gc_pspdec` at base address `0x3f000`, base index `1`, containing PSP-facing debug/security and firewall first-violation address registers: `CPG_PSP_DEBUG`, `CPC_PSP_DEBUG`, `GRBM_SEC_CNTL`, `RLC_FWL_FIRST_VIOL_ADDR`, and `RLC_SRM_FWL_FIRST_VIOL_ADDR`.
- Lines 10565-10598 define `gc_gcvml2pspdec` at base address `0x3f700`, base index `1`, covering GCVM L2 ID controls/status, translation bypass by VMID, GPU-host translation enable, and GPUVA/VMID translation-assist request/response low/high registers.
- Lines 10601-11639 define `gc_sdma2_sdma2dec` at base address `0x70000`, base index `2`. This is a full SDMA2 public/engine register map slice: global timestamps, power/clock/control/status, UTCL1/TLBI/translation controls, atomics, error/status/counter registers, queue reset, and repeated queue contexts for GFX, PAGE, and RLC0 through RLC7.
- Lines 11643-12442 start `gc_sdma3_sdma3dec` at base address `0x71000`, base index `2`. It mirrors SDMA2 with offsets shifted by `0x0400`, covering SDMA3 global/engine registers, GFX queue, PAGE queue, RLC0 through RLC4, and the beginning of RLC5 through `mmSDMA3_RLC5_IB_RPTR`.

Notable aliasing in the visible macros:

- CP microcode registers expose both hypervisor-prefixed and legacy/non-hypervisor names at the same offsets, such as `mmCP_HYP_MEC1_UCODE_ADDR` and `mmCP_MEC_ME1_UCODE_ADDR` at `0x581a`.
- MES instruction/data cache and memory-base names alias each other: for example `mmCP_MES_IC_BASE_LO` and `mmCP_MES_MIBASE_LO` both map to `0x5850`, while `mmCP_MES_DC_BASE_LO` and `mmCP_MES_MDBASE_LO` both map to `0x5854`.
- GRBM CAM names expose both normal and hypervisor aliases at offsets `0x5a04-0x5a06`.

## Control Flow

There is no runtime control flow in this chunk. There are also no visible preprocessor conditionals, include directives, or file-guard transitions inside the requested range.

The ordering is register-database order. Address block comments divide the constants by hardware aperture, then each block lists offsets in increasing register order with a fixed adjacent `_BASE_IDX` for each offset macro. Runtime sequencing, polling, locking, and error handling are entirely in the AMDGPU code that includes this header and uses these offsets.

## State And Data Effects

This header slice has no direct state effects. It does not read or write MMIO, allocate memory, change driver state, or synchronize with hardware.

The constants indirectly describe hardware state touched elsewhere:

- CP and RLC microcode address/data registers are used for firmware loading, inspection, or validation paths.
- RLC GPU IOV and SDMA hypervisor registers describe virtualization state: VF enablement, active function ID, VM contexts, scheduling, doorbell state, virtual reset requests, and interrupt force/clear/status controls.
- GCMC/GCVM shared HV and PSP-facing registers describe VM aperture sizing, MARC relocation/length windows, translation controls, XGMI GPU IOV enablement, firewall violation reporting, and translation-assist request/response mailboxes.
- SDMA2 and SDMA3 public blocks describe queue state and engine control for GFX, PAGE, and RLC queues: ring base/read/write pointers, write-pointer polling, indirect-buffer base/size/read pointers, doorbells, status, preemption, context save-area addresses, AQL controls, minor pointer updates, mid-command capture data, timestamps, queue reset, UTCL1/TLBI controls, atomics, and error/status counters.

The `_BASE_IDX` values are part of the state-addressing contract. The hypervisor/VM/PSP blocks in this chunk use base index `1`; full SDMA2/SDMA3 engine blocks use base index `2`. Mixing those base indexes would target a different MMIO aperture even if the numeric register offset appears valid.

## Dependencies

Visible and inferred dependencies:

- `gc_10_3_0_sh_mask.h` is the matching shift/mask companion for bit fields of many registers named here. This offset header only defines addresses and base indexes.
- AMDGPU register access macros such as `RREG32`, `WREG32`, and SOC15-family helpers depend on the `mm...` and `_BASE_IDX` naming convention to compute addresses.
- AMDGPU CP/RLC/SDMA/GCVM/PSP code consumes these constants for firmware loading, queue programming, virtualization setup, reset, interrupt, doorbell, memory-management, and diagnostic paths.
- The generated register database and ASIC documentation are external dependencies. This source file alone cannot prove that an offset matches the silicon register map.
- Adjacent chunks are required for the beginning of `gc_hypdec` and the end of `gc_sdma3_sdma3dec`.

## Risks And Invariants

- Boundary risk: line 9973 starts mid-`gc_hypdec`; earlier CP PFP/ME/CE microcode definitions and the address-block comment are before this chunk.
- Boundary risk: line 12442 ends mid-`mmSDMA3_RLC5_*`; the rest of RLC5 and later SDMA3 RLC channel definitions are in the next chunk.
- The SDMA2 and SDMA3 public blocks are highly repetitive. SDMA3 mostly mirrors SDMA2 at a `0x0400` offset delta, and each RLC channel advances in a regular `0x58`-sized pattern. A single generated offset error could be hard to spot by inspection.
- Queue register groups must preserve internal ordering: ring base, read pointer, write pointer, polling address, IB controls, doorbell, status, CSA, preempt, AQL, and mid-command registers are used together by queue-management code.
- Some register names are aliases for the same numeric offset. Consumers must not assume unique macro names imply distinct hardware registers.
- Hypervisor-visible SDMA blocks use base index `1`, while full SDMA engine blocks use base index `2`; code generation or manual edits that copy names across these families could silently address the wrong aperture.
- The register namespace is global after inclusion. Including incompatible GC version offset headers in one translation unit risks macro redefinition or accidental use of the wrong ASIC revision.
- The header has no type checking. Consumers can pass any offset macro to any access helper unless higher-level code enforces the correct block, instance, and base index.

## Unresolved Cross-Chunk References

- The start of `gc_hypdec`, including the address-block declaration and earlier CP microcode aliases, is outside this chunk.
- Bit-level meanings for most registers require the matching `gc_10_3_0_sh_mask.h` file and AMD register documentation.
- Runtime users that determine whether a given register is read-only, write-only, privileged, reset-sensitive, or requires polling are outside this header.
- The SDMA3 RLC5 channel is incomplete here; after `mmSDMA3_RLC5_IB_RPTR` at line 12442, the remaining RLC5 IB/base/status/preempt/AQL/mid-command registers must be resolved in the next chunk.
- Any per-ASIC differences between GC 10.3.0 and neighboring GC versions are not visible from this isolated range.


### chunk_e0411b7d34ba_0006 lines 12443-13625

# Chunk Research: chunk_e0411b7d34ba_0006

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h`
Line range: 12443-13625

## Scope

This chunk is the final portion of a generated AMD GPU GC 10.3.0 register-offset header. It starts in the middle of the `mmSDMA3_RLC5_*` register set, covers the remaining `SDMA3` RLC queue offsets for RLC5, all visible RLC6 and RLC7 offsets, then switches to several indirect-index address blocks: `gccacind`, `secacind`, `spmglbind`, `spmind`, an unnamed empty base-address marker, `grtavfsind`, `spiind`, `sqind`, and `didtind`. The chunk ends with the file's closing `#endif`.

## APIs And Register Definitions

The public surface in this chunk is entirely preprocessor macros. There are no functions, structs, enums, inline helpers, or executable statements.

The first section defines MMIO-style `mmSDMA3_RLC*` offsets plus matching `_BASE_IDX` macros. The visible RLC5 portion begins at `mmSDMA3_RLC5_IB_OFFSET` and continues through `mmSDMA3_RLC5_MIDCMD_CNTL`. RLC6 and RLC7 each expose the same queue/control families:

- Ring-buffer control and pointers: `RB_CNTL`, `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_RPTR_HI`, `RB_WPTR`, `RB_WPTR_HI`, `RB_WPTR_POLL_CNTL`, `RB_RPTR_ADDR_HI`, and `RB_RPTR_ADDR_LO`.
- Indirect-buffer state: `IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, `IB_SIZE`, and `IB_SUB_REMAIN`.
- Scheduling/context controls: `SKIP_CNTL`, `CONTEXT_STATUS`, `DOORBELL`, `STATUS`, `DOORBELL_LOG`, `WATERMARK`, `DOORBELL_OFFSET`, `CSA_ADDR_LO`, `CSA_ADDR_HI`, `PREEMPT`, `DUMMY_REG`, `RB_AQL_CNTL`, `MINOR_PTR_UPDATE`, and `RB_WPTR_POLL_ADDR_{HI,LO}`.
- Mid-command scratch/control registers: `MIDCMD_DATA0` through `MIDCMD_DATA10` and `MIDCMD_CNTL`.

All visible `mmSDMA3_RLC*_*_BASE_IDX` macros in this range are literal `2`, tying these offsets to the same register base-index domain used by the surrounding SDMA register tables. Offsets are mostly sequential inside each queue group with documented gaps, such as status/control registers starting after the initial IB block and `MIDCMD_*` registers starting at a later aligned offset.

The `gccacind` block defines `ix*` indirect offsets for global graphics clock/power or activity-counter controls. It includes PCC/PWRBRK stall-pattern controls, EDC stretch counters, `GC_CAC_*` ID/control/override registers, many `GC_CAC_WEIGHT_*` registers for GPU subblocks, `GC_CAC_ACC_*` accumulator registers, `GC_CAC_OVRD_*` override registers, release/stall lookup tables, fixed-pattern performance counters, and `ixHW_LUT_UPDATE_STATUS`.

The `secacind` block is a short shader-engine CAC interface with `ixSE_CAC_ID`, `ixSE_CAC_CNTL`, `ixSE_CAC_OVR_SEL`, and `ixSE_CAC_OVR_VAL`.

The `spmglbind` and `spmind` blocks define SPM sample-delay registers. `spmglbind` covers global blocks such as CPG/CPC/CPF, GDS/GCR/PH/GE/GUS/CHA/CHCG, ATCL2/VML2, SDMA0-3, GL2A, GL2C, EA, CHC, and GE2SE. `spmind` covers per-shader-engine and per-shader-array delays including SPI, SQG, CBR, DBR, PA, SA0/SA1 graphics blocks, GL1A/GL1CG/GL1C, CB/DB/SC/RMI, and WGP-local TA/TD/TCP sample-delay registers.

The `grtavfsind` block defines `ixRTAVFS_REG0` through `ixRTAVFS_REG165`, mapped contiguously from `0x0000` through `0x00a5`. The names do not expose semantics beyond RTAVFS indexed-register numbering.

The `spiind` block contains only `ixSA_WGP_BLK_ID`. The `sqind` block defines shader queue/debug wave-register indices such as `ixSQ_DEBUG_STS_LOCAL`, wave active/idle status, wave mode/status/trap/hardware-id fields, GPR/LDS allocation, PC and instruction registers, flat scratch, TTMP0-15, `M0`, `EXEC_LO`, `EXEC_HI`, and three interrupt-word aliases. `ixSQ_INTERRUPT_WORD_AUTO`, `ixSQ_INTERRUPT_WORD_ERROR`, and `ixSQ_INTERRUPT_WORD_WAVE` all map to `0x20c0`.

The `didtind` block defines deterministic throttling or dynamic power-management indexed offsets for SQ, DB, TD, and TCP units. Each unit has repeated control, stall, tuning, weight, EDC threshold/pattern/timer/status/overflow, rolling power delta, and PCC performance-counter registers. The block ends with per-unit stall event counters.

## Control Flow

There is no runtime control flow. The only compile-time flow visible in this range is the linear emission of `#define` constants followed by the final `#endif` closing the header guard that was opened earlier in the file.

Consumers select behavior indirectly by including this header and using the relevant macro names in register read/write helpers. Any actual branching over ASIC versions, queue indices, or address spaces lives in source files that include this generated table, not in this chunk.

## State

This chunk does not allocate or mutate C state. It contributes compile-time symbolic constants to the translation unit:

- `mmSDMA3_RLC*` macros resolve to MMIO register offsets.
- `mmSDMA3_RLC*_*_BASE_IDX` macros resolve to base-index selector `2`.
- `ix*` macros resolve to indirect register indices within the named address blocks, each shown with base address `0x0`.

Because macros are untyped textual substitutions, all semantic state is external: the caller must know which AMDGPU accessor expects an `mm` offset plus base index versus an `ix` indirect index.

## Dependencies

The chunk depends on the surrounding header for the include guard and for context about the preceding address block. It starts mid-`SDMA3_RLC5` sequence, so the initial RLC5 ring-buffer and IB control macros are defined in the previous chunk.

External consumers depend on AMDGPU register-access conventions, especially the split between `mm*` direct MMIO offsets with `_BASE_IDX` companions and `ix*` indirect-index offsets grouped by `addressBlock` comments. The actual base-address tables, register accessors, bitfield masks, and packet programming logic are outside this file.

The address-block comments are generated metadata rather than C declarations. They are useful to readers and code generators, but the compiler only sees independent macro definitions.

## Risks And Edge Cases

- The chunk boundary begins after `mmSDMA3_RLC5_IB_RPTR`, so a merged report must connect these RLC5 definitions with earlier RLC5 queue setup macros to avoid presenting RLC5 as starting at `IB_OFFSET`.
- Direct `mm*` offsets and indirect `ix*` offsets share the same header but are not interchangeable. Accidentally using an `ix*` value with direct MMIO helpers, or an `mm*` value with indexed-register helpers, would target the wrong register space.
- `_BASE_IDX` is uniform for the visible SDMA3 RLC macros, but it is not present for `ix*` indirect registers. Code that mechanically expects a `_BASE_IDX` companion for every register macro must distinguish these families.
- Several offset ranges contain intentional gaps, repeated structures, or aliases. Examples include gaps before status and mid-command registers, the contiguous but opaque `ixRTAVFS_REG*` series, and the three SQ interrupt-word names sharing `0x20c0`. These should not be normalized away as duplicates without checking hardware documentation.
- The unnamed `// base address: 0x0` marker at line 13255 has no adjacent `addressBlock:` comment in this chunk. Treat it as generated formatting noise or a boundary artifact unless another chunk identifies a missing block name.
- This file appears generated from ASIC register descriptions. Manual edits to offsets are high risk because consumers rely on exact hardware numeric values and consistent naming with companion mask/shift headers.

## Unresolved Cross-Chunk References

- The header guard opening, file provenance comments, and any includes or generated-file metadata are above this chunk.
- The beginning of the `SDMA3_RLC5` register family, including `RB_*`, `IB_CNTL`, and `IB_RPTR`, is in the preceding chunk.
- Earlier SDMA instances, earlier RLC queues, and the address block immediately preceding `gccacind` are outside this range.
- Bitfield definitions for these offsets are likely in companion `*_sh_mask.h` headers, not visible here.
- Register accessor call sites that reveal which driver subsystems use `SDMA3_RLC*`, CAC, SPM, RTAVFS, SPI, SQ, or DIDT offsets are outside this chunk.

