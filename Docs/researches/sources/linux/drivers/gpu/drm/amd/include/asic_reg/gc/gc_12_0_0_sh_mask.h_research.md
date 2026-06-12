# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_46f1e11e772d_0001: lines 1-2559
- chunk_bef6606d3076_0002: lines 2560-5108
- chunk_b72cb1d27dfd_0003: lines 5109-7584
- chunk_9b4cd21c0ede_0004: lines 7585-10048
- chunk_1cff8b1d8e03_0005: lines 10049-12533
- chunk_b4ba3ae5c090_0006: lines 12534-15152
- chunk_b9e14cd1b641_0007: lines 15153-17785
- chunk_379a7f44bbce_0008: lines 17786-20336
- chunk_0a5edd87d67a_0009: lines 20337-22801
- chunk_d455a918d9cc_0010: lines 22802-25211
- chunk_45aea4e4eaea_0011: lines 25212-27690
- chunk_881b69fd5c99_0012: lines 27691-30189
- chunk_b5046452eb27_0013: lines 30190-32573
- chunk_f12032838cc5_0014: lines 32574-35101
- chunk_279aa576dbb0_0015: lines 35102-37555
- chunk_066fc06e99cb_0016: lines 37556-40059
- chunk_eef78f13ede0_0017: lines 40060-40550

## Synthesized Findings

### chunk_46f1e11e772d_0001 lines 1-2559

# Chunk Research: chunk_46f1e11e772d_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`  
Line range: 1-2559

## Scope

This chunk is the opening slice of an AMDGPU generated register field header for GC 12.0.0. It contains the copyright/license block, include guard `_gc_12_0_0_SH_MASK_HEADER`, and `#define` constants for SDMA0 register field shifts and masks under the `gc_gfx_cpwd_sdma0_sdmadec` address block. The range is entirely preprocessor data: there are no C functions, structs, enums, inline helpers, or runtime statements.

The covered register groups include SDMA0 engine-level control/status, cache/clock/power/error/logging controls, UTCL1 page/invalidation/XNACK fields, relaxed ordering and queue/global scheduling fields, and per-queue register layouts. Full per-queue blocks are visible for queues 0 through 6. Queue 7 starts in this chunk but is cut off at `SDMA0_QUEUE7_IB_OFFSET__OFFSET__SHIFT` on line 2559.

## APIs And Entry Points

- Public API surface is a macro namespace consumed by AMDGPU C code and generated register helpers. Each register field normally has a pair:
  - `<REGISTER>__<FIELD>__SHIFT` gives the bit offset.
  - `<REGISTER>__<FIELD>_MASK` gives the unshifted 32-bit field mask as a hex literal with `L` suffix.
- The header is guarded by `_gc_12_0_0_SH_MASK_HEADER`, so inclusion is idempotent and has no runtime initialization cost.
- The macros are designed to pair with register address definitions from neighboring GC 12.0.0 ASIC headers and with driver helpers that compose or extract fields by masking and shifting.
- The slice declares roughly balanced shift/mask data for 32-bit MMIO registers. Within lines 1-2559 there are 2,116 `#define` lines: 1,058 shift constants and 1,057 mask constants, with the one-macro imbalance caused by the chunk ending before the queue 7 IB offset mask on line 2560.

## Control Flow

There is no executable control flow. The only compile-time flow is the include guard:

1. The preprocessor tests `_gc_12_0_0_SH_MASK_HEADER`.
2. If unset, it defines the guard and exposes the register field macros.
3. Consumers include the file and use these macros in their own register programming paths.

Logical hardware programming flow implied by the macro groups is:

- Engine setup uses global SDMA0 controls such as `SDMA0_CNTL`, `SDMA0_POWER_CNTL`, `SDMA0_CNTL1`, `SDMA0_CACHE_CNTL`, `SDMA0_CHICKEN_BITS`, `SDMA0_CHICKEN_BITS_2`, `SDMA0_DCC_CNTL`, and clock-gating controls.
- Firmware/version/status inspection uses `SDMA0_UCODE_REV`, timestamp registers, `SDMA0_STATUS_REG`, `SDMA0_STATUS1_REG`, `SDMA0_STATUS2_REG`, `SDMA0_STATUS3_REG`, `SDMA0_STATUS4_REG`, `SDMA0_STATUS5_REG`, `SDMA0_STATUS6_REG`, `SDMA0_STATUS7_REG`, and `SDMA0_STATUS8_REG`.
- Virtual memory and fault paths use UTCL1 controls, page setup, invalidation registers, XNACK fault capture registers, invalid address registers, GPU IOV violation logs, and TLBI/GCR controls.
- Queue setup uses repeated queue register layouts for ring buffer base/read/write pointers, IB controls, doorbells, CSA/MQD addresses, scheduling, AQL, preemption, context switch status, mid-command save/restore data, dequeue requests, and context status.

## State And Data

- This file defines no storage. All state represented here is hardware state encoded as bit fields in SDMA0 MMIO registers.
- Engine-wide state includes traps and interrupts, byte swapping, mid-command preemption, page fault/retry/null interrupts, performance counter enable, frozen/preempt state, process/global scheduling quanta, watchdog timers, queue status summaries, EDC/ECC enable/status, atomic controls, DCC policy, and clock-gating status.
- UTCL1 state covers redo/page wait delays, response mode, invalidation forcing, execute-permission controls, L2 request credits, FIFO watermarks, XNACK timeout, faulting addresses and VMIDs, and invalidation metadata such as fragment size, VMID range, tags, and invalidation type.
- Status and error reporting state covers command idle/full flags, CE FIFO empty/full flags, MCU stack overflow, previous VM command, exception/TLBI/GCR/invreq idle flags, SR-IOV command execution status, XNACK fault/null/timeout flags, GPU IOV violation address/VF/VFID fields, invalid address source, ECC source flags, and queue reset requests.
- Repeated per-queue state for queues 0-6 includes:
  - `RB_CNTL`, base, read pointer, write pointer, and writeback address fields.
  - `IB_CNTL`, IB read pointer, offset, base, and size fields.
  - Doorbell enable/capture/log/offset fields.
  - CSA address, schedule control, IB remaining size, preempt trigger, dummy register, WPTR poll address, AQL control, minor pointer update, context switch status, mid-command control/data, wait threshold, MQD base/control, dequeue request, and context status.
- Queue 7 state visible here includes `RB_CNTL`, RB base/RPTR/WPTR/RPTR writeback address fields, `IB_CNTL`, `IB_RPTR`, and the shift half of `IB_OFFSET`.

## Dependencies

- Depends on the C preprocessor and conventional AMDGPU register macro usage. No Linux kernel headers are directly included in this slice.
- Semantically depends on companion GC 12.0.0 register address headers, especially files that define the corresponding register offsets for the `SDMA0_*` names.
- Consumers depend on consistent naming between register address macros and these field macros. A typical use is read-modify-write construction using `FIELD_MASK` and `FIELD__SHIFT`.
- The values depend on AMD GC 12.0.0 hardware specifications or generated ASIC register database output. The header itself provides no validation that fields are writable, read-only, write-one-to-clear, privileged, or queue-specific.

## Risks And Edge Cases

- This is generated hardware contract data. Manual edits risk desynchronizing masks from hardware specs, generated address headers, or firmware expectations.
- Some field names include reserved regions. Consumers should avoid setting reserved bits even when masks are present unless the relevant hardware programming guide requires it.
- All masks are 32-bit-looking literals with an `L` suffix. On Linux-supported C ABIs this is expected, but consumers should still treat them as register-width constants and avoid sign-sensitive arithmetic with high-bit masks such as `0x80000000L`.
- Field extraction requires both mask and shift. Using only the mask, or shifting before masking incorrectly, can silently program adjacent fields.
- Several fields represent addresses with low alignment bits omitted, for example fields with shift `0x2` and masks ending in `...FFFCL`. Callers must supply aligned addresses in the expected register encoding.
- Queue blocks are highly repetitive. Copy/paste or table-driven code can accidentally mix queue N register addresses with queue M masks if names are assembled incorrectly.
- Status fields describe asynchronous hardware state. Polling code using these masks must account for concurrent queue activity, firmware execution, interrupts, page faults, and SR-IOV interactions.
- Fault and XNACK capture registers split address/state across low/high registers. Reading only one half can produce incomplete or stale diagnostics if hardware updates between reads.
- The chunk boundary splits a macro pair: `SDMA0_QUEUE7_IB_OFFSET__OFFSET__SHIFT` is present at line 2559, while its `_MASK` partner starts at line 2560 outside this chunk.

## Unresolved Cross-Chunk References

- The `SDMA0_QUEUE7_IB_OFFSET__OFFSET_MASK` definition is immediately outside the requested line range on line 2560.
- The rest of the queue 7 block continues after this chunk, including queue 7 IB base/size, doorbell, CSA, schedule, AQL, context switch, mid-command, MQD, dequeue, and context status fields.
- Later chunks likely continue with additional SDMA0 queue or engine registers and eventually close the include guard; this chunk does not show the final `#endif`.
- Companion address headers and driver call sites are needed to determine which fields are actively programmed, which are read-only diagnostics, and which masks are used only by generated tooling.


### chunk_bef6606d3076_0002 lines 2560-5108

# Chunk Research: chunk_bef6606d3076_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`  
Line range: 2560-5108

## Scope

This chunk is part of a generated AMD GPU register bitfield mask header for GC 12.0.0. It contains C preprocessor constants only: no functions, types, storage definitions, conditionals, or executable statements are introduced in this line range.

The visible API surface is a dense set of `#define` macros naming register fields as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Driver code can use these constants to compose, extract, or test bitfields for SDMA registers. The range begins inside the `SDMA0_QUEUE7_IB_OFFSET` definition and ends inside the `SDMA1_QUEUE5_MIDCMD_DATA0` definition.

## API Surface

The chunk defines 2,127 macros in the visible range. The constants describe shifts and masks for SDMA0 queue 7 tail fields, SDMA0 virtualization/performance/power control blocks, SDMA1 global/control/status blocks, and SDMA1 queue blocks through queue 5 startup.

Major API groups visible here:

- `SDMA0_QUEUE7_*`: queue 7 indirect buffer, doorbell, context-save-area, scheduling, AQL, preemption, context switch, mid-command, MQD, dequeue, and context status fields.
- `SDMA0_VM_*`, `SDMA0_ACTIVE_FCN_ID`, `SDMA0_VIRT_RESET_REQ`: SDMA0 VM context address/control and virtual function reset/function-id masks.
- `SDMA0_MCU_*`, `SDMA0_IC_*`: SDMA0 microcontroller control and instruction cache base/control/operation fields.
- `SDMA0_PERFCNT_*`, `SDMA0_PERFCOUNTER*`: SDMA0 performance counter configuration, selection, result control, and counter-value fields.
- `GFX_ICG_SDMA0_CTRL`: power/clock-gating control masks for SDMA0-related graphics idle clock gating.
- `SDMA1_*`: SDMA1 decoder/global register fields, including microcode revision, timestamps, power/control, cache, program/status, HBM page config, freeze/process quantum/watchdog, queue status/reset, EDC, version/id, atomic control/preop, DCC, UTCL1 controls/status/invalidation/XNACK, relaxed ordering LUT, chicken bits, error logs, AQL status, TLB invalidation/GCR, interrupt status, invalid address logging, clock gating, scratch RAM, timestamp control, CE, and FED status.
- `SDMA1_QUEUE0_*` through `SDMA1_QUEUE4_*`: complete visible queue register mask families for ring buffer control/base/read/write pointers, indirect buffer control/state, doorbells, CSA address, scheduling, sub-remain, preempt, AQL, context-switch status, mid-command data, MQD, dequeue, and context status.
- `SDMA1_QUEUE5_*`: begins queue 5 with ring buffer, IB, doorbell, CSA, scheduling, AQL, context-switch, and `MIDCMD_DATA0` fields. Queue 5 is incomplete in this chunk.

Most register groups follow the paired macro pattern:

- `__SHIFT` stores the bit offset as a hexadecimal integer literal.
- `_MASK` stores the bit mask as a hexadecimal integer literal with `L` suffix.

Examples of repeated field idioms in this chunk:

- 32-bit address/offset fields often use mask `0xFFFFFFFFL`.
- Low address fields that require alignment use shift `0x2` and mask `0xFFFFFFFCL`.
- Queue doorbell enable/captured fields use masks `0x10000000L` and `0x40000000L`.
- Queue AQL control fields expose enable, packet size, packet step, mid-command preemption, data restore, and overlap bits.
- Queue context status fields expose selected/use-IB/idle/expired/exception/context-switch/VF/privilege/preempt/RPTR/WPTR status fields.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is textual:

1. Completion of the `SDMA0_QUEUE7` queue register mask sequence.
2. SDMA0 address blocks for HYP decode, PSP decode, performance select/data decode, and power decode.
3. Entry into the `gc_gfx_cpwd_sdma0_sdmadec:1` address block, which introduces SDMA1 masks.
4. SDMA1 global/control/status register masks.
5. SDMA1 queue register mask families for queues 0 through 4 and the start of queue 5.

Consumers impose control flow elsewhere by reading/writing hardware registers using these shift and mask constants. This header slice itself does not validate values, sequence register access, or enforce dependencies among fields.

## State Model

The state represented here is hardware register state, not C program state.

- Queue state includes ring buffer enable/size, read/write pointers, pointer writeback, polling addresses, IB base/offset/size, doorbell state, CSA address, scheduling identifiers, AQL behavior, preemption, mid-command data, MQD base/control, dequeue request, and context status.
- SDMA1 engine state includes global control, power, cache behavior, microcode/program state, status/error reporting, UTCL1 translation/cache status, XNACK/invalidation state, relaxed ordering, DCC, atomic controls, queue resets, scratch RAM, and clock-gating/FED/CE status.
- Error and fault-related observable state appears in masks such as queue context-switch exceptions, `SDMA1_ERROR_LOG`, IOV violation logs, invalid address source/address, UTCL1 page/status fields, and doorbell log fields.
- Virtualization-related state is visible through `SDMA0_ACTIVE_FCN_ID`, `SDMA0_VIRT_RESET_REQ`, `SDMA1_GPU_IOV_VIOLATION_LOG*`, queue `VF_STATUS`, and VMID fields.

Because these are raw bit definitions, higher-level invariants such as "write base address before enabling a ring" or "clear reset before scheduling" are not encoded in this file.

## Dependencies

This chunk depends on the surrounding generated register header contract:

- It assumes all macros are consumed through inclusion of `gc_12_0_0_sh_mask.h` by AMDGPU DRM source files or companion generated headers.
- Register address macros are likely defined in sibling `*_offset.h` headers; this chunk only provides field masks/shifts, not register addresses.
- The macro names encode hardware block names and register field names from AMD register databases. Correctness depends on the generation source staying synchronized with GC 12.0.0 hardware.
- The queue families depend on repeated naming consistency across SDMA instances and queue numbers. Driver code can derive parallel behavior by substituting queue or engine prefixes only if those parallel definitions remain identical where expected.

No local include directives or external symbols are visible in this chunk.

## Risks

- Boundary risk: line 2560 is a mask for `SDMA0_QUEUE7_IB_OFFSET`, but its comment and matching shift macro appear just before this chunk. A report or merger that treats the chunk as self-contained could miss that this first line belongs to a split register field pair.
- Boundary risk: line 5108 ends after `SDMA1_QUEUE5_MIDCMD_DATA0__DATA0_MASK`; the rest of the queue 5 mid-command data, wait threshold, MQD, dequeue, and context status definitions continue in the next chunk.
- Generated-header risk: hand-editing individual masks is dangerous because macros are mechanically patterned and consumed by low-level hardware programming paths.
- Silent compile risk: a wrong shift/mask value can compile cleanly while corrupting hardware register programming at runtime.
- Name-collision risk: macros are global preprocessor names. Any duplicate or inconsistent generated macro elsewhere would not have namespace protection.
- Type-width risk: masks use `L`-suffixed constants. Consumers must avoid unintended sign/width conversions when combining with narrower or wider integer types.
- Repetition risk: queue blocks are highly repetitive. Copy-generation mistakes are easy to miss in review, especially for queue number prefixes, address alignment masks, and exception/status masks.

## Unresolved Cross-Chunk References

- Previous chunk: the opening `SDMA0_QUEUE7_IB_OFFSET` register is split; its comment and `__SHIFT` macro precede line 2560.
- Previous chunk: earlier `SDMA0_QUEUE7` ring buffer base/read/write pointer and IB control definitions precede this chunk and are needed for a full queue 7 summary.
- Next chunk: `SDMA1_QUEUE5` is incomplete here. Definitions after `MIDCMD_DATA0` continue with the rest of queue 5 mid-command data and likely the remaining queue 5 control/status fields.
- Later chunks likely continue SDMA1 queue families for additional queues and other GC register blocks; this chunk alone should not be used to infer the complete SDMA1 queue count.
- Whole-file context is needed to map these mask macros to corresponding offset macros and to determine whether include guards, generation metadata, or naming aliases exist outside this chunk.


### chunk_b72cb1d27dfd_0003 lines 5109-7584

# Chunk Research: chunk_b72cb1d27dfd_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`
Line range: 5109-7584

## Scope

This chunk is a generated AMD GC 12.0.0 shader-mask header segment. It contains preprocessor constants only: each hardware register field is represented by a `__SHIFT` macro and a corresponding `_MASK` macro. There are no functions, structs, enums, storage definitions, runtime branches, or local side effects in this range.

The range contains 2,156 `#define` entries under 293 register comments. It starts in the middle of the `SDMA1_QUEUE5` register group, covers complete `SDMA1_QUEUE6` and `SDMA1_QUEUE7` queue field sets, then continues through SDMA1 hyper/perf/power blocks, GRBM, CP, PA, and the beginning of SH compute dispatch definitions. Address block markers visible in this chunk are:

- `gc_gfx_cpwd_sdma0_sdmahypdec:1`
- `gc_gfx_cpwd_sdma0_sdmapspdec:1`
- `gc_gfx_cpwd_sdma0_sdmaperfsdec:1`
- `gc_gfx_cpwd_sdma0_sdmaperfddec:1`
- `gc_gfx_cpwd_sdma0_sdmapwrdec:1`
- `gc_gfx_cpwd_cpwd_grbmdec`
- `gc_gfx_cpwd_cpwd_cpdec`
- `gc_gfx_cpwd_cpwd_padec`
- `gc_gfx_cpwd_cpwd_shdec`

## APIs And Exports

The exported API surface is the macro namespace for GC 12.0.0 register field manipulation. Consumers include AMDGPU/KFD v12 code that includes `gc/gc_12_0_0_sh_mask.h` and pairs these masks with register offsets from adjacent `*_offset.h` headers. The macros are intended for idioms such as masking status bits, assembling register values, and decoding bitfields read from MMIO registers.

Major macro families in this chunk:

- `SDMA1_QUEUE5_*`: tail of queue 5 mid-command data and queue management fields. The range includes `MIDCMD_DATA1` through `MIDCMD_DATA10`, wait threshold, MQD base/control, dequeue request, and context status masks.
- `SDMA1_QUEUE6_*` and `SDMA1_QUEUE7_*`: complete queue control field sets for ring buffer control, base addresses, read/write pointers, indirect buffer control and base/size, doorbell state/log/offset, CSA address, scheduling, AQL control, minor pointer update, context-switch exception status, mid-command save/restore data, MQD base/control, dequeue request, and context status.
- `SDMA1_VM_*`, `SDMA1_ACTIVE_FCN_ID`, `SDMA1_VIRT_RESET_REQ`, `SDMA1_VM_CNTL`, `SDMA1_MCU_CNTL`, and `SDMA1_IC_*`: virtualized SDMA1 context, reset, MCU, and instruction-cache-related fields.
- `SDMA1_PERFCNT_*` and `SDMA1_PERFCOUNTER*`: SDMA1 performance counter selection, mode, trigger, enable/clear, result, and low/high counter readback masks.
- `GFX_ICG_SDMA1_CTRL`: clock-gating override and hysteresis fields for SDMA1 subblocks.
- `GRBM_*`: graphics register bus manager control/status/error/interrupt/trap/reset/fence/scratch fields.
- `CP_*`: command processor CPC/CPF/PFP/ME status, busy, stalled, free-count, ring/ROQ/STQ/MEQ, command debug, interrupt debug, preemption, and privilege violation fields.
- `VGT_*`, `IA_UTCL1_*`, `WD_UTCL1_*`, `GE_*`, `GFX_PIPE_CONTROL`, and related PA/GE fields: primitive/geometry frontend, UTCL1 fault/status/control, and pipeline status/control masks.
- `COMPUTE_*`: beginning of compute shader dispatch setup fields, including dispatch initiator, dimensions, start coordinates, per-axis thread counts, program address, dispatch packet/scratch addresses, program resources, VMID, resource limits, CU destination/static thread management for SE0-SE3, temporary ring sizing, restart coordinates, tracing, dispatch IDs, and the start of request-control fields.

The macros use literal suffixes such as `L` and, in a few places, `UL`. Users should treat these values as 32-bit register masks even though the C type of the literal may vary by platform ABI.

## Control Flow

There is no executable control flow in this chunk. The meaningful flow is declarative and hardware-order oriented:

1. The chunk completes the tail of the `SDMA1_QUEUE5` definition group.
2. It repeats the same queue register schema for `SDMA1_QUEUE6` and `SDMA1_QUEUE7`, preserving field layouts across queues.
3. It transitions into SDMA1 global/virtualization/performance/power controls.
4. It transitions to global graphics manager (`GRBM`) status and control masks.
5. It transitions to command processor (`CP`) debug/status/ring queue masks.
6. It transitions to primitive assembler / geometry frontend (`PA`/`GE`/`VGT`/`IA_UTCL1`) masks.
7. It begins shader-dispatch (`SH`) compute state masks and stops part-way through `COMPUTE_REQ_CTRL`.

Runtime control flow lives in source files that include this header. In those users, these constants determine which bits are read, written, or polled. For example, `GRBM_STATUS__GUI_ACTIVE_MASK` is directly referenced by `gfx_v12_0.c` to test graphics activity.

## State Model

The state represented here is hardware register state, not software-owned memory. Important state domains visible in this chunk include:

- SDMA queue state: ring enablement, ring size, VMID, privilege, write-pointer polling, read-pointer writeback, indirect buffer position, doorbell capture/error state, context-switch/preemption state, queue exceptions, MQD base address, and dequeue requests.
- SDMA global state: VM context limits, active function id, virtual reset request, VM control, MCU controls, instruction-cache base/control/op fields, SDMA performance counter configuration/results, and SDMA clock-gating overrides.
- GRBM state: global graphics busy/clean/pending status, per-shader-engine status for SE0-SE3, soft reset bits for CP/RLC/GFX/SDMA blocks, read/write error attribution, interrupt enables, traps, DSM bypass, fence ranges, invalid pipe, scratch registers, and interface controls.
- CP state: CPC/CPF/CPG/PFP/ME busy and stalled indicators, queue free counts, command dump registers, ring and ROQ/STQ/MEQ pointers/thresholds/availability, interrupt-debug status, debug index, preemption status, and privilege violation addresses.
- PA/GE/UTCL1 state: frontend FIFO depths, memory-controller timestamp resolution, UTCL1 fault/retry/PRT reporting, WD/IA UTCL1 control/status bits, geometry engine status, static CU disable/control fields, pipe control, and VGT reset debug.
- Compute dispatch state: dispatch enable/mode flags, dimensions and start coordinates, per-axis full/partial thread counts, program and packet addresses, scratch base, resource descriptors, VMID, resource throttling/placement limits, static CU masks, temporary ring sizing, restart coordinates, trace enable, and dispatch/threadgroup identifiers.

Because this is a mask header, there is no synchronization, locking, allocation, or lifetime ownership here. Correctness depends on consumers applying matching shift/mask pairs to the right GC 12.0.0 register offsets.

## Dependencies

This chunk depends on the surrounding generated header contract:

- The include guard and license are outside this range at the top of the file.
- Register address macros are expected to come from sibling GC 12.0.0 offset headers, not from this file.
- Consumers depend on stable macro names matching AMD register specifications and other generated ASIC register headers.
- Queue definitions are patterned after neighboring SDMA queue chunks. Queue 5 is split before this chunk, queue 6 and queue 7 are complete here, and additional SDMA/compute definitions continue outside this range.

Observed repository integration includes AMDGPU/KFD/MES/SDMA v12 implementation files including `gc/gc_12_0_0_sh_mask.h`. This chunk therefore forms part of a compile-time hardware abstraction layer for GC 12.0.0 register programming and diagnostics.

## Risks

- Boundary split risk: line 5109 starts after `SDMA1_QUEUE5_MIDCMD_CNTL` and `SDMA1_QUEUE5_MIDCMD_DATA0`; consumers or merged research must combine this with the previous chunk to understand the full queue 5 mid-command state layout.
- Boundary split risk: line 7584 stops in the middle of `COMPUTE_REQ_CTRL`; the remaining shift definitions and all masks for that register are in the next chunk.
- Generated-header drift risk: changing a numeric mask or shift manually can silently corrupt MMIO register programming. There are no local tests in the header to catch a wrong bit position.
- Type-width risk: masks use `L` or `UL` suffixes. They are intended as 32-bit register masks, so consumers should avoid assumptions that depend on host `long` width beyond ordinary C integer conversion rules.
- Copy-pattern risk: `SDMA1_QUEUE6_*` and `SDMA1_QUEUE7_*` are nearly identical. A single wrong queue number, field name, mask, or shift would be hard to spot in review but could target the wrong SDMA queue.
- Hardware-generation risk: these masks are GC 12.0.0 specific. Reusing them with GC 12.1.0 or older GC families can compile but produce incorrect register accesses if field layouts differ.
- Reserved/diagnostic field risk: some fields expose low-level reset, trap, privilege violation, clock-gating, and debug controls. Incorrect writes by consumers may hang or reset hardware blocks.

## Unresolved Cross-Chunk References

- Previous chunk: full context for `SDMA1_QUEUE5_CONTEXT_SWITCH_STATUS`, `SDMA1_QUEUE5_MIDCMD_CNTL`, and `SDMA1_QUEUE5_MIDCMD_DATA0` appears immediately before line 5109.
- Previous chunk: the address block that owns the `SDMA1_QUEUE5/6/7` queue definitions begins before this range.
- Next chunk: `COMPUTE_REQ_CTRL` is incomplete at line 7584. The remaining shifts for `GLOBAL_SCANNING_EN`, `ALLOCATION_RATE_THROTTLING_THRESHOLD`, and `DEDICATED_PREALLOCATION_BUFFER_LIMIT`, plus all `COMPUTE_REQ_CTRL__*_MASK` definitions, begin after this range.
- Next chunk: additional `gc_gfx_cpwd_cpwd_shdec` compute-state registers follow after `COMPUTE_REQ_CTRL`, beginning with `COMPUTE_STATIC_THREAD_MGMT_SE8` and user accumulator fields.
- Whole-file merge: consumers need the paired register-offset header and other chunks of this mask header to map these field masks to complete register address definitions and the rest of the GC 12.0.0 hardware namespace.


### chunk_9b4cd21c0ede_0004 lines 7585-10048

# Chunk Research: chunk_9b4cd21c0ede_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`
Line range: 7585-10048

## Scope

This chunk is a generated-style slice of the AMD GC 12.0.0 shift/mask header. It defines preprocessor constants for register bitfield positions and masks. There are no functions, structs, enums, storage objects, executable statements, or preprocessor conditionals in this range.

The visible range contains 2,148 `#define` lines. The exported API pattern is:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for a field inside a 32-bit register value.
- `<REGISTER>__<FIELD>_MASK`: bit mask for extracting or composing that field.

The chunk begins in the middle of `COMPUTE_REQ_CTRL` and ends after `GCVM_INVALIDATE_ENG3_SEM`; both boundary conditions mean the line range is not a self-contained register-block unit.

## APIs And Data Defined

Major register and field families in this range:

- Compute dispatch and shader programming fields: tail fields for `COMPUTE_REQ_CTRL`, static CU enable masks for `COMPUTE_STATIC_THREAD_MGMT_SE4` through `SE8`, user accumulator contribution fields, `COMPUTE_PGM_RSRC3` fields such as shared VGPR count, instruction prefetch size, `GLG_EN`, and `IMAGE_OP`, dispatch interleave sizing, relaunch payload/event/state fields, wave restore address fields, prescaled dispatch dimensions, `COMPUTE_USER_DATA_0` through `COMPUTE_USER_DATA_15`, dispatch tunnel/end data, and reserved SH data registers.
- RAS and CAC/EDC/throttle fields in `gc_gfx_cpwd_cpwd_rasdec` and `gc_gfx_cpwd_cpwd_pfonly_gccacdec`: `RAS_GE_SIGNATURE0`, CAC control windows/enables/snapshot selection, GC and per-SE aggregate counters, EDC enable/reset/threshold/stretch controls, throttle controls for EDC/PCC/PWRBRK/DIDT, stall pattern tables, hysteresis status, rolling power delta counters, clock monitor control, CAC soft snapshot, and many per-block CAC weight registers.
- GC EA CPWD and SE SDP fields: virtual-channel mapping, arbitration burst limits, priorities, tag and response-credit limits, per-VC reserve pools, request pass/block controls, link-manager timing/status controls, error status and clear bits, read/write backdoor command/data credit fields, SDP original-clock control, and SDP enable/early-credit fields. The CPWD and SE blocks use nearly parallel field layouts.
- GCR and PMM fields: `GCR_PIO_CNTL`/`GCR_PIO_DATA` register index/data and indirect access controls, plus PMM control/status fields for clock gating, reset, shadowing, power-down, clear, busy, timeout, halt/interrupt, and counter state.
- GCUTCL2 shared VM aperture and memory-location fields: NB MMIO base/limit, PCI control/arbitration, DRAM top, FB offset, system aperture default addresses, steering, shared virtual reset request/ack, cacheable DRAM and local sysmem address ranges, APT controls, local FB range and lock control, UTCL2 clock-gating controls, active function ID, busy control, harvest bypass groups, and group return fault status.
- GCVM L2 fields: L2 cache enable and cache-mode controls, invalidate controls, cache status and parity status, dummy page fault controls/address, protection fault controls/status/address/default-address fields, context-1 identity aperture and physical-offset fields, L2 control extensions, 16 MM group RT class fields in `GCVM_L2_MM_GROUP_RT_CLASSES`, bank-select reserved client IDs, cache parity injection/check controls, clock gating, GCR controls, walker macro/micro throttling, PTE cache dump controls, GPUVA/VMID translation-assist request/response address and attribute fields, bank-select masks, and credit-safety update fields.
- GCVM shared VC and context controls: FB location, AGP top/bottom/base, system aperture low/high addresses, L1 TLB controls, `GCVM_CONTEXT0_CNTL` through `GCVM_CONTEXT15_CNTL`, `GCVM_CONTEXTS_DISABLE`, and invalidate engine semaphore fields for engines 0-3.

## Control Flow

There is no runtime control flow. The file section is a flat list of macro definitions grouped by generated `// addressBlock:` and `//<REGISTER>` comments.

Consumer control flow lives outside this chunk. Driver code will include this header, combine these masks and shifts with register offsets from the matching GC 12.0.0 offset header, and then use AMDGPU register access helpers to read, modify, write, poll, or decode hardware registers.

The ordering in this range is register-database order:

1. Finish a compute request-control/register-programming block.
2. Define RAS signature and GC CAC/EDC/throttle/power-management bitfields.
3. Define EA CPWD and EA SE SDP credit/arbitration/request-control bitfields.
4. Define GCR/PMM fields.
5. Define shared GCVM aperture, GCVM L2, shared VC, and per-VMID context-control fields.
6. Start the invalidate semaphore set, ending at engine 3.

## State And Data Effects

This header has no direct state effects. It does not allocate memory, mutate driver state, issue MMIO, synchronize, sleep, or take locks.

The constants are state-affecting only when used by consumers to compose register values. The affected hardware state includes:

- Compute scheduling/request policy, CU enable masks, dispatch interleaving, relaunch state, wave restore addresses, and user data payload registers.
- Power, energy, and throttling behavior through CAC, EDC, PCC, PWRBRK, and DIDT fields, including threshold programming, stall pattern generation, hysteresis, performance counters, and soft snapshots.
- EA/SDP transport behavior through VC mapping, credit reservation, burst limits, priority selection, pass/write/atomic request controls, blocking controls, and error handling.
- VM address translation behavior through GCMC aperture registers, L1 TLB enable/mode settings, GCVM L2 cache controls, invalidation controls, page fault policy, dummy/default page handling, cache parity behavior, and per-context page-table/fault settings.
- Fault reporting and diagnostics through GCVM protection fault status/address registers, translation-assist request/response registers, PTE cache dumps, CAC/EDC counters, PMM status, and GCR PIO data.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_offset.h` provides the corresponding register offset macros. This chunk supplies bit layout only, not addresses.
- AMDGPU GC, VM, GFX, compute, RAS, power-management, and debugging code consume these macros through register helper patterns such as read-modify-write, field extraction, and field update helpers.
- SOC15/IP version dispatch code decides whether GC 12.0.0 register layouts are valid for the active ASIC. This header itself has no runtime guard.
- Hardware register database generation is an external dependency. The local source shows the generated masks and shifts, but not the underlying silicon documentation or access restrictions.
- Multiword registers in this chunk depend on consumers pairing low/high halves correctly, such as wave restore addresses, GC CAC aggregate lower/upper counters, EDC thresholds, rolling power deltas, VM aperture addresses, protection fault addresses, identity aperture addresses, and translation-assist addresses.
- Repeated register instances depend on consumer code selecting the intended instance: compute static thread management SE4-SE8, per-SE CAC aggregate counters, VM contexts 0-15, and invalidate engines.

## Risks And Invariants

- Boundary risk: the chunk starts with `COMPUTE_REQ_CTRL__GLOBAL_SCANNING_EN__SHIFT`, while earlier fields for the same `COMPUTE_REQ_CTRL` register are before line 7585. A per-chunk analysis cannot treat the visible `COMPUTE_REQ_CTRL` list as complete.
- Boundary risk: the chunk ends at `GCVM_INVALIDATE_ENG3_SEM`. Later invalidate engine semaphore registers, if present, are outside this chunk.
- Every field should have a consistent `__SHIFT` and `_MASK` pair. Broken pairings can produce values that compile but read or write the wrong bits.
- Many fields use bit 31 masks such as `0x80000000L`. Consumers must avoid signed-int assumptions and should use the unsigned register-value types already expected by AMDGPU helpers.
- Fields named with `MASK_MASK`, such as throttle-source masks and link-manager mask fields, are generated names, not typographical errors. Renaming them manually would break existing include users.
- The GCVM context-control blocks for contexts 0-15 are intentionally repetitive. A single wrong field in one context can create a VMID-specific fault policy bug that is hard to detect by visual inspection.
- The power/throttle blocks expose enable, reset, override, force-stall, threshold, and pattern fields. Incorrect composition can cause severe performance loss, unexpected throttling, or failure to throttle when required.
- Fault-control fields include clear bits, retry/no-retry policy bits, interrupt enables, and crash-on-fault controls. Wrong use can lose fault diagnostics, generate interrupt storms, or convert recoverable faults into fatal events.
- Address split fields often mask only high nibble or low 32-bit portions. Consumers must shift and mask addresses exactly as required by the hardware register definition.
- This header supplies bit layout but not access semantics. Some fields are likely status-only, write-one-to-clear, latch-on-read, or require ordered programming, but that cannot be proven from this chunk alone.

## Unresolved Cross-Chunk References

- The `COMPUTE_REQ_CTRL` register definition starts before line 7585; only the tail shifts and masks are visible here.
- Earlier chunks contain the file-level license, include guard, and preceding GC 12.0.0 register field families.
- Later chunks contain any `GCVM_INVALIDATE_ENG4_SEM` and higher semaphore definitions, additional GCVM registers after engine 3, later address blocks, and the final include-guard `#endif`.
- Register offsets and base-index data are not in this file; they must be resolved through the matching GC 12.0.0 offset header.
- Actual consumers, sequencing rules, lock ordering, polling loops, reset ordering, and ASIC-specific applicability live in AMDGPU driver code and hardware documentation outside this macro-only chunk.


### chunk_1cff8b1d8e03_0005 lines 10049-12533

# Chunk Research: chunk_1cff8b1d8e03_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`
Line range: 10049-12533

## Scope

This chunk is a macro-only slice of the generated AMD GC 12.0.0 register field header. It defines `__SHIFT` and `_MASK` constants for a large set of GPU virtual memory, UTCL2/L2 performance, IOMMU, and command processor registers. There are no functions, structs, enums, storage objects, or executable statements in this range.

The range starts cleanly at `GCVM_INVALIDATE_ENG4_SEM` and continues through the first four `CP_DDID_CNTL` shift definitions. It contains 2,120 visible `#define` directives. The final register block is split: `CP_DDID_CNTL` starts here, but its remaining shift fields and all masks continue after line 12533.

## APIs And Constants Defined

- `GCVM_INVALIDATE_ENG4_SEM` through `GCVM_INVALIDATE_ENG17_SEM`: one-bit semaphore fields for GCVM invalidation engines 4-17. Engines 0-3 are defined immediately before this chunk.
- `GCVM_INVALIDATE_ENG0_REQ` through `GCVM_INVALIDATE_ENG17_REQ`: repeated request bitfields for per-VMID invalidation (`PER_VMID_INVALIDATE_REQ`, bits 0-15), `FLUSH_TYPE`, L2 PTE/PDE invalidation, L1 PTE invalidation, protection-fault-address clearing, request logging, and 4K-only invalidation.
- `GCVM_INVALIDATE_ENG0_ACK` through `GCVM_INVALIDATE_ENG17_ACK`: acknowledgement masks exposing per-VMID invalidation completion bits.
- `GCVM_INVALIDATE_ENG0_ADDR_RANGE_*` through `GCVM_INVALIDATE_ENG17_ADDR_RANGE_*`: low/high 32-bit logical page number ranges for address-scoped invalidations.
- `GCVM_CONTEXT0_PAGE_TABLE_*` through `GCVM_CONTEXT15_PAGE_TABLE_*`: per-context page-table base, start, and end address field masks. Base registers expose 64-bit page-directory-entry halves; start/end registers expose 32 low logical-page bits plus a 4-bit high field.
- `GCVM_L2_PER_PFVF_PTE_CACHE_FRAGMENT_SIZES` and `GCVM_L2_CONTEXT0..15_PER_PFVF_PTE_CACHE_FRAGMENT_SIZES`: small-page fragment size, big-page fragment size, and bank-select fields for global and per-context L2 PTE cache behavior.
- `GCVML2_PERFCOUNTER2_*`, `GCMC_VM_L2_PERFCOUNTER*`, and `GCUTCL2_PERFCOUNTER*`: low/high counter value fields plus select, mode, enable, clear, start/stop trigger, and result-control masks for VM/L2 and UTCL2 performance counters.
- `GCUTCL2_TRANSLATION_BYPASS_BY_VMID`, `GCVM_IOMMU_*`, `GCUTC_*`, and `GCUTCL2_COMP_EN_OVERRIDES`: masks controlling VMID translation bypass/GPA mode, GPU-host translation, IOMMU enable/performance optimization, translation-fault default physical page behavior, and compression override bits.
- `CP_*`, `CPC_*`, `CPG_*`, and `CPF_*` command-processor fields: CU-mask address/control, wait-time tuning, interrupt info, virtualization status, PASID, graphics error reporting, UTCL1 controls/errors, ring-buffer base/control/read/write pointers, interrupt enable/status registers, priorities, fatal error bits, doorbell ranges, debug controls, F32 interrupt sources, power/ECC/EDC controls, queue selection, program-counter/interrupt-routine starts, context limits, VMID reset/preempt/status, suspend/resume state save controls, and DDID base/control fields.

These macros are part of the public-ish internal register interface used by AMDGPU driver code after including the matching GC 12.0.0 offset header. The naming convention is consistent: `<REGISTER>__<FIELD>__SHIFT` gives the bit position and `<REGISTER>__<FIELD>_MASK` gives the already-shifted field mask.

## Control Flow

There is no control flow inside the chunk. Runtime behavior occurs only in consumers that combine these masks with MMIO register addresses from sibling offset headers and write/read registers through AMDGPU helper macros such as `RREG32`, `WREG32`, `SOC15_REG_OFFSET`, or generated register-access wrappers.

The implied control flows are hardware programming sequences:

- GCVM invalidation users acquire/select an invalidation engine, program optional address-range registers, set request bits for one or more VMIDs and cache levels, then poll/read acknowledgement fields.
- VM-context setup writes page-table base/start/end fields for one of 16 contexts, so the start/end high masks define a 36-bit logical-page boundary contract.
- Performance-monitor setup selects events, modes, start/stop triggers, and clear/enable bits, then reads low/high counter result registers.
- IOMMU and translation-fault controls define how GPU virtual addresses interact with host/IOMMU translation and default fault pages.
- CP/CPC setup configures ring buffers, queue VMIDs, doorbell ranges, interrupt enables, debug gating, scheduler/priority waits, preemption, suspend/resume, and DDID buffers.

## State And Data Effects

The macros themselves hold no state and have no side effects. They describe bit-level contracts for stateful GPU registers. If consumed correctly, they affect hardware-visible state in these areas:

- VM/TLB state: invalidation semaphores, requests, acknowledgements, address ranges, context page tables, VMID reset/preempt/status, and translation bypass controls.
- Memory translation and fault handling: IOMMU enable flags, GPU-host translation enable, translation assist, default fault physical page fields, UTCL1 invalidation/drop/XNACK behavior, and permission/snoop override bits.
- Performance instrumentation: event selection, compare modes, trigger routing, counter clearing/enabling, result selection, and low/high counter reads.
- Command processor queue execution: ring-buffer addresses and sizes, read/write pointers, writeback address alignment, doorbell ranges, VMID assignment, queue index selection, priorities, process quantum, wait times, and polling controls.
- Interrupt and error reporting: CP/CPC/ME pipe interrupt enables and statuses, F32 interrupt source bits, fatal error controls, ECC first-occurrence metadata, EDC mode, and graphics/UTCL1 error flags.
- Power/debug controls: command processor clock halt bits, debug bus selection, packet/predicate/filter disables, data poisoning interrupt disables, RAM clock-gating overrides, and pipeline/reset disable fields.

## Dependencies

- The header guard `_gc_12_0_0_SH_MASK_HEADER` starts before this chunk. This chunk depends on the surrounding header context but introduces no new includes.
- Register addresses are not in this file. Consumers need the matching GC 12.0.0 offset header, typically `gc_12_0_0_offset.h`, for `mm...` register addresses and base indices.
- Reset/default values are likewise outside this chunk, in generated default headers for the ASIC generation.
- The macros are intended for AMDGPU DRM driver code under `sources/linux/drivers/gpu/drm/amd`, especially GC/GFX, VM, ring, interrupt, and performance-counter paths.
- The bitfield values depend on the hardware register specification that generated this file. There is no local type checking or validation tying a mask to its matching register address.

## Risks And Invariants

- This is generated register metadata. Manual edits are high risk because a wrong shift or mask silently programs the wrong hardware bit.
- Repeated register families must remain index-consistent. The `GCVM_INVALIDATE_ENGn_*` blocks repeat for engines 0-17, while context page-table and fragment-size blocks repeat for contexts 0-15. Missing or shifted entries would break code that derives behavior by engine/context number.
- Request and status fields are not interchangeable even when bit positions match. For example `*_INT_CNTL` fields enable interrupt sources while `*_INT_STATUS` fields report them; using the wrong macro family can turn status tests into writes or vice versa.
- Many masks encode alignment requirements: address fields shifted by 2, 6, or 12 imply 4-byte, 64-byte, or 4 KiB granularity. Consumers must preserve low bits rather than forcing arbitrary byte addresses through these masks.
- Full-width masks such as `0xFFFFFFFFL` are stored with a long suffix. On unusual C data-model assumptions, careless casts or signed intermediate expressions could matter; normal kernel code uses unsigned register values.
- Several CP debug and control fields are disable/override bits. A write that sets a mask by name without respecting polarity can disable packet filtering, interrupt handling, clock gating, or hardware detection.
- The chunk boundary at line 12533 splits `CP_DDID_CNTL`. A parser or summarizer must not treat the visible `CP_DDID_CNTL` fields as the complete register definition.

## Unresolved Cross-Chunk References

- `GCVM_INVALIDATE_ENG0_SEM` through `GCVM_INVALIDATE_ENG3_SEM` are immediately before this chunk, so the full semaphore family is cross-chunk.
- The rest of `CP_DDID_CNTL`, including `VMID_SEL`, `POLICY`, `MODE`, `ENABLE`, and every mask for that register, is after this chunk.
- The matching register offsets, base-index macros, and reset defaults are outside this file range.
- The hardware sequences that consume these masks are in AMDGPU source files outside this chunk; this slice does not show which fields are actively used for GC 12.0.0 initialization, VM invalidation, interrupt handling, or queue setup.
- The register-generation source or ASIC XML/IP description is not visible here, so field meanings beyond their names and bit positions remain inferred from macro names.


### chunk_b4ba3ae5c090_0006 lines 12534-15152

# Chunk Research: chunk_b4ba3ae5c090_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`
Line range: 12534-15152

## Scope

This chunk is a generated AMDGPU GC 12.0.0 register bitfield header segment. It contains only C preprocessor definitions for hardware register fields: each register field is exposed as a `__SHIFT` macro and a matching `MASK` macro. There are no functions, structs, variables, inline helpers, include directives, or executable statements in this line range.

The chunk starts in the middle of the `CP_DDID_CNTL` macro group that began before line 12534. It then covers command processor, queue descriptor, doorbell, DMA/watchpoint, UTCL1, graphics context, privileged function, GCR, graphics user register, scratch, DMA command, indirect buffer, coherency, RLC perf counter, GRBM, VGT, and GE register field definitions. The chunk ends in the middle of `GE_GS_FAST_LAUNCH_WG_DIM_1`; the matching mask and following register groups are in the next chunk.

## APIs

The API surface is a macro namespace consumed by AMDGPU driver code and related generated register headers. Each register group follows this shape:

- A comment naming the register, such as `//CP_GFX_HQD_CNTL`.
- One or more `REGISTER__FIELD__SHIFT` constants giving the field's least significant bit.
- One or more `REGISTER__FIELD_MASK` constants giving the field's bit mask in a 32-bit register value.

Important register families visible in this chunk include:

- `CP_DDID_CNTL` and graphics/HQD DDID counters and pointers: DDID control, inflight count, write pointer, read pointer, and delta report count fields.
- `CP_GFX_HPD_*`, `CP_GFX_MQD_*`, and `CP_GFX_HQD_*`: graphics high-priority dispatch, memory queue descriptor, queue VMID, priority, quantum, ring base/read/write pointer, doorbell, dequeue, queue manager, IQ timer, HQ status/control, and MQD control fields.
- `CP_DMA_WATCH[0-3]_*` and `CP_DMA_WATCH_STAT*`: DMA watchpoint addresses, masks, control, and status fields.
- `CP_*_BUSY_HYSTERESIS*`, `CP_RB_*`, `CPG_RCIU_CAM_*`, timestamp offsets, SDMA control bits, GCR control, UTCL1 status, soft reset, and CPC graphics control fields.
- Address block `gc_gfx_cpwd_cpwd_cpphqddec`: generic `CP_HQD_*` queue descriptor fields for persistent state, PQ/IB/EOP rings, atomic preops, HQ scheduler/status, context save, GDS resources, error reporting, AQL control, suspend state, DDID pointers, and dequeue status.
- Address block `gc_gfx_cpwd_cpwd_gfxdec0`: coherency destination base fields, CP context IDs, VGT draw/DMA/tessellation/shader-stage fields, and GE IA/WD enhancement fields.
- Address block `gc_gfx_cpwd_cpwd_pfvf_cpdec`: PF/VF command processor control fields, including `CP_MEC_CNTL`, `CP_ME_CNTL`, 64 `CP_UNMAPPED_QUEUE*` slots, unmapped doorbell, and queue bank fields.
- Address block `gc_gfx_cpwd_cpwd_pfvf_grbmdec`: `GRBM_GFX_CNTL` and `GRBM_NOWHERE`.
- Address block `gc_gfx_cpwd_cpwd_pfonly_cpdec`: privileged-only fetcher/DFY control, status, address, data, and command fields.
- Address block `gc_gfx_cpwd_cpwd_pfonly_cpphqddec`: HPD MES/ROQ offsets and HPD status.
- Address block `gc_gfx_cpwd_cpwd_pfonly_gcrdec`: GCR general control, target disable, command status, spare, and PMM control fields.
- Address block `gc_gfx_cpwd_cpwd_gfxudec`: user-accessible CP EOP/fence/statistics/scratch/atomic/append/DMA/IB/coherency fields plus RLC perf, GRBM index, VGT primitive/index/draw fields, and GE primitive/subgroup/user-VGPR/stereo/VRS/fast-launch fields.

Consumers use these macros to construct register values or extract fields with the conventional pattern `(value & REGISTER__FIELD_MASK) >> REGISTER__FIELD__SHIFT`, or to insert a field with `(field << SHIFT) & MASK`. This header does not provide those helper expressions itself.

## Control Flow

There is no runtime control flow in this chunk. Preprocessor behavior is purely declarative:

- Each macro expands to an integer constant.
- Register comments and `addressBlock` comments preserve grouping from the register database.
- Macro definitions are order-independent for normal C preprocessing, but human and generated tooling rely on their contiguous grouping by register.

The runtime control flow belongs to driver code that includes this header and writes or reads GC registers through MMIO, indirect register access, command processor programming, queue setup, or debug/status paths.

## State and Data Model

This chunk models hardware state, not C program state. The state represented by the macros includes:

- Queue/ring state: MQD base addresses, HQD active/mapped state, VMIDs, priorities, quantum scheduling, queue manager control, PQ/IB/EOP ring addresses, read/write pointers, doorbells, dequeue requests, and suspend/context-save offsets.
- Dispatch and scheduling state: high-priority dispatch status/control, IQ timers, HQ scheduler and status fields, persistent state, DMA offload/offload controls, AQL control, and DDID tracking.
- Memory and coherency state: coherency destination bases, `CP_ME_COHER_*` size/base/status fields, GCR invalidate/writeback controls, UTCL1 status and error fields, cache-policy bits, and TMZ/security-related bits in queue controls.
- Debug and diagnostics state: DMA watchpoints, DFY debug registers, scratch registers, atomic scratch operations, CP completion/sample/status fields, busy hysteresis fields, and pipe/statistics counters.
- Graphics pipeline state: VGT draw initiators, primitive/index types, tessellation distribution/configuration, shader stage enablement, streamout draw opaque state, primitive counts, GE subgroup sizing, GS throttle, VRS rate, stereo control, and user VGPR enable/data fields.
- Virtualization/partitioning state: PF/VF control blocks, unmapped queues and doorbells, GRBM broadcast/index selectors, VMID fields, and address block separation between common, PF/VF, PF-only, and user-visible decode regions.

All values are 32-bit register masks and bit positions, with `L` suffixes on masks. Address fields are commonly split into low/high registers or aligned low-register fields that start at bit 2.

## Dependencies

Direct dependencies are limited to the C preprocessor and integer constant expressions. The chunk has no local includes and no direct references to C types or functions.

Practical dependencies are external:

- The surrounding header's include guard and earlier/later macro groups are outside this chunk.
- Register address definitions are expected to come from the matching GC 12.0.0 offset header, likely in the same generated ASIC register directory.
- AMDGPU driver code depends on these masks matching GC 12.0.0 hardware register specifications exactly.
- The naming and block order depend on AMD's generated register database; manual edits are likely to be overwritten by regeneration.
- Related generated headers for other ASIC generations may define similarly named registers with different masks or field availability, so consumers must include the generation-appropriate header.

## Risks and Edge Cases

- The chunk starts and ends on partial register groups. `CP_DDID_CNTL` is incomplete at the start because its comment and first fields are before line 12534; `GE_GS_FAST_LAUNCH_WG_DIM_1` is incomplete at the end because only its shift line is visible.
- All macros are untyped numeric constants. The compiler cannot detect using a mask with the wrong register, mixing a GC 12.0.0 field into another generation's register, or shifting a caller value that exceeds the field width.
- Field insertion must be masked by consumers. If code only shifts a value without applying the corresponding mask, upper bits can corrupt adjacent fields.
- Several register families carry security, VM, cache, coherency, and queue-control semantics. Wrong masks or shifts can cause GPU hangs, memory corruption, VM faults, broken queue scheduling, incorrect coherency, or security policy violations.
- Similar names appear across graphics-specific and generic HQD blocks, for example `CP_GFX_HQD_*` and `CP_HQD_*`. They are not interchangeable despite overlapping field concepts.
- Repeated numbered registers, such as `CP_DMA_WATCH0` through `CP_DMA_WATCH3`, `SCRATCH_REG0` through `SCRATCH_REG7`, and `CP_UNMAPPED_QUEUE0` through `CP_UNMAPPED_QUEUE63`, invite copy/paste mistakes in call sites.
- Masks with reserved fields are exposed alongside active fields. Consumers should preserve or program reserved bits according to hardware documentation; the header itself does not distinguish safe writable fields from diagnostic or reserved fields beyond names such as `RESERVED`, `UNUSED`, and `RSVD`.

## Unresolved Cross-Chunk References

- The beginning of `CP_DDID_CNTL` is in the previous chunk; this chunk only includes `VMID_SEL`, `POLICY`, `MODE`, `ENABLE`, and the masks for that register.
- The completion of `GE_GS_FAST_LAUNCH_WG_DIM_1` and subsequent VGT/GE register fields are in the next chunk.
- The file-level copyright, include guard, generated-source provenance, and final `#endif` are outside this chunk.
- Register address macros are not present in this `*_sh_mask.h` slice; they must be resolved from the companion offset header and consumer code.
- Runtime meaning for many fields, especially queue scheduling, GCR/UTCL1, PF/VF, DFY, and CP DMA command fields, depends on AMDGPU driver call sites and hardware documentation outside this generated mask header.


### chunk_b9e14cd1b641_0007 lines 15153-17785

# Chunk Research: chunk_b9e14cd1b641_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`
Line range: 15153-17785

## Scope

This chunk is a generated AMD GC 12.0.0 register shift/mask header slice. It contains only preprocessor constants: 2,107 `#define`s, with 1,053 `__SHIFT` macros and 1,054 `_MASK` macros. There are no functions, types, structs, enums, include directives, conditionals, or executable statements in the requested range.

The range starts in the middle of graphics-engine/vertex-geometry register metadata, with the final mask for `GE_GS_FAST_LAUNCH_WG_DIM_1` visible before complete `VGT_*` and `GE_*` field groups. It then enters four address-block sections:

- `gc_gfx_cpwd_cpwd_cprs64dec`, covering CP MES, CP MEC, and CP GFX RS64 register fields.
- `gc_gfx_cpwd_cpwd_chdec`, covering channel arbitration, client credit, compression, compressor override, and CHC control/status fields.
- `gc_gfx_cpwd_cpwd_gl2dec`, covering GL2C and GL2A cache, address-match, credit, hashing, reset, and throttle fields.
- `gc_gfx_cpwd_cpwd_perfddec`, beginning the performance-counter field groups for CPG, CPC, CPF, GRBM, GE, and GC EA counters.

The chunk ends after `GC_EA_CPWD_PERFCOUNTER0_HI`; subsequent performance-counter groups continue in the next chunk.

## APIs And Data Defined

The public API surface is the generated macro naming contract:

- `REGISTER__FIELD__SHIFT` gives the least-significant bit position for a hardware field.
- `REGISTER__FIELD_MASK` gives the already-positioned mask for the same field.

These constants are consumed by AMD GPU register helper macros and table builders that paste register and field tokens together. This chunk provides field layout metadata only; it does not provide register offsets or MMIO accessors. The matching address/offset definitions are expected from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_offset.h` and related generated register lists.

Representative field groups include:

- `CP_MES_CNTL`, with MES icache invalidation, pipe reset/active, halt, and step bits.
- `CP_MES_DC_OP_CNTL`, `CP_MEC_DC_OP_CNTL`, and `CP_GFX_RS64_DC_OP_CNTL`, with dcache invalidate, completion, bypass, and related operation bits.
- `CP_MES_PROCESS_QUANTUM_PIPE*`, with quantum duration, timer-expired, scale, and enable fields.
- `CP_*_RS64_EXCEPTION_STATUS`, with illegal-instruction, misaligned-address, page-fault, and instruction-address status fields.
- `CH_ARB_CTRL`, `CH_ARB_STATUS`, `CHA_CHC_CREDITS`, `CHA_COMPRESSION_MODE`, and `CHC_CTRL*`, describing channel arbitration, credits, compression policy, and status.
- `GL2C_CTRL*`, `GL2C_STATUS`, `GL2C_WBINVL2`, `GL2C_SOFT_RESET`, and `GL2C_EA_CREDITS_CTRL`, describing graphics L2 cache controls, flush/reset, status, compression, hashing, and EA credit fields.
- `GL2A_CTRL*`, `GL2A_CHANNEL_HASH_CTRL`, `GL2A_DISABLE`, and `GL2A_RESP_THROTTLE_CTRL`, describing GL2A arbitration, channel hashing, disable masks, and response throttling.
- `*_PERFCOUNTER*_LO/HI` and `*_LATENCY_STATS_DATA`, which expose full-width low/high counter and data fields.

## Control Flow

There is no local control flow. Runtime behavior emerges when GC 12.0.0 driver code includes this header and uses the macros through register access helpers.

Typical external flow is:

1. A GFX, KFD, MES, SDMA, GFXHUB, or initialization path selects a GC 12.0.0 register by name.
2. A helper macro expands a field token into this header's shift and mask constants.
3. The caller composes, extracts, or read-modify-writes a register value.
4. Hardware effects occur in the CP RS64/MES/MEC processors, command/channel fabric, GL2 cache, or perf counter block.

This chunk does not encode register sequencing, polling loops, delays, reset ordering, interrupt handling, or legal field values. Those rules live in consumer code and in the hardware register specification.

## State And Semantics

The represented state is hardware register layout rather than software storage. Every macro maps a named field to a bit position and mask. Many fields are full 32-bit values, including firmware-visible program-counter, interrupt, scratch, status, cause, address, timer, data, and performance-counter registers. Others are narrow control fields packed into command-processor, channel, or GL2 control registers.

The CP RS64/MES/MEC portion describes state for:

- RS64 entry points and trap vectors, including program counter starts, interrupt routine starts, and MTVEC low/high fields.
- Runtime control bits for icache invalidation, pipe reset/activity, halt, and single-step behavior.
- Interrupt enable/pending/data registers and RISC-style machine status/cause/bad-address/cycle/time/instret/vendor/arch IDs.
- General-purpose register low/high pairs, local aperture/base/mask registers, scratch apertures, and instruction/data cache operations.
- Repeated data-cache aperture windows `0-15` for MES and MEC, and two banks of `CP_GFX_RS64_DC_APERTURE*_BASE/MASK/CNTL` for GFX RS64.

The channel and GL2 portions describe state for:

- Arbitration busy flags, memory-pipe configuration, burst sizing, free-delay timers, and request/data credits.
- Compression overrides and bypass/write-compression-disable controls by client type.
- GL2C cache sizing, FIFO sizing, metadata behavior, miss/hit counters, writeback/invalidate/soft-reset controls, clock-gating overrides, compression/DCC behavior, hashing, discard/stall control, and supported compression schemes.
- GL2A address match controls, request/response/data credit safety values, channel hash bit selection, disable masks, and response throttling.

The perf-counter portion describes state as 32-bit low/high halves or full data registers for CPG, CPC, CPF, GRBM, GE1, GE2 distribution, and the first GC EA CPWD counter pair.

## Dependencies

Direct include users found in the repository include GC 12.0.0 GFX, MES, KFD, SDMA, IMU, GFXHUB, SOC, and AMDKFD integration paths such as `gfx_v12_0.c`, `mes_v12_0.c`, `kfd_mqd_manager_v12.c`, `kfd_device_queue_manager_v12.c`, `amdgpu_amdkfd_gfx_v12.c`, `sdma_v7_0.c`, `imu_v12_0.c`, `gfxhub_v12_0.c`, and `soc24.c`.

This chunk depends on:

- The surrounding header for include guards, generated-file context, and earlier/later register groups.
- `gc_12_0_0_offset.h` for corresponding register addresses or indices.
- AMD register helper macros that consume `<register>__<field>__SHIFT` and `<register>__<field>_MASK` names through token pasting.
- Hardware/firmware contracts for CP MES/MEC/GFX RS64, channel fabric, GL2 cache, and performance counters.

Related GC generation families, including older `gc_10_1_0_sh_mask.h` and `gc_11_5_0_sh_mask.h`, contain similarly named CP MES and GL2 field groups. That suggests cross-generation shared consumer patterns, but this chunk alone cannot prove semantic equivalence between ASIC generations.

## Risks And Invariants

- Numeric fidelity is the key invariant. A one-bit mask or shift error can corrupt neighboring hardware fields while still compiling cleanly.
- The chunk begins with an unmatched `_MASK` macro for `GE_GS_FAST_LAUNCH_WG_DIM_1`; its matching `__SHIFT` is in the previous chunk. Merged analysis must account for that boundary split.
- Repeated aperture groups must remain consistently generated. MES, MEC, and GFX RS64 each expose many `DC_APERTURE*_{BASE,MASK,CNTL}` groups, and the GFX RS64 groups are repeated for bank `0` and bank `1`.
- Several fields have direct processor-control side effects: reset, active, halt, step, icache/dcache invalidate, bypass, cache prime, and soft-reset bits should not be treated as ordinary configuration flags by consumers.
- Status and completion fields such as `*_ACTIVE`, `*_COMPLETE`, `*_PENDING_INTERRUPT`, `*_EXCEPTION_STATUS`, `REQ_ARB_BUSY`, `RET_ARB_BUSY`, `GL2C_STATUS`, and perf-counter values require read semantics not expressed by the macros.
- Compression, DCC, cache-policy, VMID, channel hashing, credit, and throttle fields affect memory-system behavior. Incorrect helper use can cause performance regressions, hangs, incorrect cache behavior, or lost compression.
- Reserved, spare, deprecated, and chicken-bit fields are present. Generated masks make them addressable, but safe values and write permissions are external to this header.
- Full-width `0xFFFFFFFFL` masks are intentional for data, address, interrupt, counter, and scratch fields. A checker should not flag them without register semantics.

## Unresolved Cross-Chunk References

- The previous chunk is needed for the complete `GE_GS_FAST_LAUNCH_WG_DIM_1` shift/mask pair and broader GE/VGT grouping context immediately before line 15153.
- The next chunk is needed for the rest of `gc_gfx_cpwd_cpwd_perfddec`, beginning with `GC_EA_CPWD_PERFCOUNTER1_LO` and later GC EA/GL2 performance-counter groups.
- Register offsets, access paths, reset values, legal field encodings, read/write permissions, and write-one-to-clear behavior are not defined in this shift/mask chunk.
- Consumer sequencing for RS64 firmware control, MES/MEC/GFX pipe reset, cache invalidation, GL2 flush/reset, compression overrides, and performance-counter sampling must be resolved from driver code and hardware documentation outside this range.
- The generator input or authoritative register database is not visible here, so field meanings beyond names, shifts, and masks remain externally defined.


### chunk_379a7f44bbce_0008 lines 17786-20336

# Chunk Research: chunk_379a7f44bbce_0008

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`
Line range: 17786-20336

## Scope

This chunk is a generated AMD GC 12.0.0 register field mask header segment. It contains only preprocessor macros for register bit shifts and masks; there are no functions, structs, runtime branches, or C state transitions in this line range. The visible register coverage spans the tail of performance counter data registers, the `gc_gfx_cpwd_cpwd_perfsdec` performance selector block, GDFLL/XVMIN/GRTAVFS control blocks, several hypervisor-facing RLC/CP/GRBM blocks, and the start of the `gc_gfx_cpwd_cpwd_rlcdec` RLC block.

## APIs And Exports

The exported surface is a flat macro namespace. Each register field is represented as:

- `<REGISTER>__<FIELD>__SHIFT`, the bit offset used when packing or extracting the field.
- `<REGISTER>__<FIELD>_MASK`, the mask for the field in the 32-bit register value.

The initial lines continue full-width low/high performance counter value registers for `GC_EA_CPWD`, `GC_EA_SE`, `GL2C`, `GL2A`, `CHC`, `RLC`, `GCR`, and `CHA`. These use `PERFCOUNTER_LO` or `PERFCOUNTER_HI` at shift `0x0` with mask `0xFFFFFFFFL`.

The `gc_gfx_cpwd_cpwd_perfsdec` block defines performance event selection macros for command processor subblocks (`CPG`, `CPC`, `CPF`), graphics register bus management (`GRBM`), geometry engines (`GE1`, `GE2_DIST`), EA, GL2, CHC, GCR, CHA, and RLC. Common selector fields include 10-bit `PERF_SEL` lanes, secondary `PERF_SEL1/2/3` lanes, 4-bit counter or performance modes in the high nibble range, and SPM-related mode fields. It also exports latency/statistics selectors and draw-window registers such as `CP_DRAW_OBJECT`, `CP_DRAW_WINDOW_LO/HI`, and `CP_DRAW_WINDOW_CNTL`.

The RLC SPM portion exports ring, mux, accumulation, pause, status, request/return, and command-ack fields. Notable registers include `RLC_SPM_PERFMON_CNTL`, ring base/size/wrptr/rdptr, global and SE mux select address/data pairs, accumulation data/control/status/mode fields, RSPM request and return registers, and `RLC_SPM_RSPM_CMD_ACK` bits for `SE0` through `SE7` plus `SPM_ACK`.

The GDFLL/XVMIN/GRTAVFS sections export voltage/frequency control and proxy-access fields: hysteresis control/status, XVMIN write data, RTAVFS address/write/read/control/status fields, target frequency/voltage request fields, soft reset, PSM sampling, clock select, and `GFX_ICG_GRTAVFS_CTRL__DYN_OVERRIDE`.

The hypervisor-facing RLC and CP blocks export status, microcode, memory, instruction-cache, address-range, checksum, remapping, and virtual-function/physical-function selection masks. Examples include `RLC_SDMA*_STATUS`, RLC microcode/IRAM/DRAM/SRM address-data pairs, GL2/CH pipe steering maps, CP PFP/ME/MEC/MES microcode address/data/version fields, instruction-cache base/control/op-control fields, MES data/code bounds, and GRBM SR/index/remap control fields.

The `gc_gfx_cpwd_cpwd_rlcdec` block starts at line 19741 and exports RLC control/status, timers, interrupts, clock counting, doorbells, power gating, clock gating, CGCG/CGLS, dynamic/static per-WGP power gating, SERDES, general-purpose registers, and GPM interrupt controls. The requested range ends after `RLC_SRM_CNTL__RESERVED__SHIFT`; the corresponding `RLC_SRM_CNTL` masks and following SRM command/index fields are outside this chunk.

## Control Flow

There is no executable control flow in this chunk. The practical flow is imposed by consumers that include this header and use the shift/mask pairs to compose MMIO register values, decode readbacks, configure performance monitoring, upload or validate microcode, select per-engine counters, program power/clock gating behavior, and poll status/acknowledgement bits.

Several visible register groups imply driver-side sequences:

- Performance monitoring setup likely writes selector registers (`*_PERFCOUNTER*_SELECT*`), enables sampling via `CP_CP_PERFMON_CNTL`, `RLC_PERFMON_CNTL`, SPM mode/control registers, then reads low/high counter data from earlier value registers.
- RLC SPM accumulation likely uses mode/control strobes, ring base/size, mux select address/data, sample counts, thresholds, status bits, and command acknowledgements.
- GRTAVFS proxy access likely programs an address and write data, toggles `SET_WR_EN` or `SET_RD_EN`, then polls write-ack or read-data-valid status before consuming read data.
- CP/RLC microcode access likely uses address/data pairs and checksum/version registers, with `PIPE_SEL` fields selecting per-pipe views where provided.
- Clock and power management flows likely write RLC clock-count controls, power-gating controls, CGTT/MGCG overrides, CGCG/CGLS controls, delay thresholds, WGP masks, and doorbell controls, then read status/valid/busy fields.

## State

The file itself carries no mutable state. It defines symbolic constants for hardware state fields. The hardware state represented by this chunk includes:

- Performance counter configuration and counter readback state for CP, GRBM, GE, EA, GL2, CHC, RLC, GCR, and CHA blocks.
- RLC SPM ring buffer base/size/pointers, mux selection, accumulation data RAM/controller RAM, accumulation mode/status, pause/status FSM state, RSPM request/return data, and command acknowledgements.
- GDFLL/RTAVFS voltage-frequency request, target, reset, PSM, clock, and dynamic clock-gating override state.
- RLC hypervisor and RLCG state: SDMA status, semaphores, busy/clock gating controls, interrupt handler cookie state, microcode checksum, RLC GPM/LX6/SRM addressable memories, pipe steering, SA/GL2C disable maps, and RLCG doorbells.
- CP hypervisor state: context range, PFP/ME/MEC/MES microcode address/data/checksum/version registers, instruction-cache base/control/op-control registers, and MES/GFX/MEC code/data memory bounds.
- GRBM targeting/remap state for indexed save/restore or hypervisor access, including SE/SA/instance broadcast and remap fields.
- RLC runtime state in `rlcdec`: F32 enable/version, busy flags, active SE mask, timers, legacy and CP/RLC interrupts, GPU/reference clock counters, power-gating controls, thread priority/enable/reset/cache invalidation, SERDES busy/data, general-purpose scratch registers, and interrupt disable/force masks.

## Dependencies

This header segment depends on the rest of `gc_12_0_0_sh_mask.h` for adjacent register definitions and on companion AMD register offset headers for the actual register addresses. Consumers are expected to be AMDGPU kernel code that already has MMIO access helpers, register address macros, and bitfield helper conventions.

There are no local includes or external library calls in the chunk. The macros use C integer literals with an `L` suffix and assume 32-bit register values. Correct use depends on consumers pairing these masks with the matching register offsets from the same ASIC generation and using appropriate read/modify/write helpers for reserved fields.

## Risks And Edge Cases

- The chunk starts after `GC_EA_CPWD_PERFCOUNTER0_{LO,HI}` and begins at `GC_EA_CPWD_PERFCOUNTER1_LO`, so the complete counter-value family is split across chunks.
- The chunk ends mid-register at `RLC_SRM_CNTL`: only shifts are visible for `SRM_ENABLE`, `AUTO_INCR_ADDR`, `SRM_GPM_FIFO_RESET`, and `RESERVED`; their masks appear immediately after the requested range.
- Many registers contain reserved fields with explicit masks. Driver writes must preserve or intentionally set reserved bits according to hardware guidance; blind writes built only from visible non-reserved masks can still affect adjacent reserved bits if not read-modify-written.
- Repeated selector patterns are similar but not identical. For example `CPF_TC_PERF_COUNTER_WINDOW_SELECT__INDEX_MASK` is narrower than CPG/CPC equivalents, and some `*_SELECT1` registers order `PERF_MODE2/3` differently. Mechanical reuse across blocks can misprogram fields.
- Several low/high register pairs represent 64-bit values split across two 32-bit registers. Consumers need a hardware-correct latch/read ordering; the macros do not describe atomicity.
- Fields named `*_CLEAR`, `*_STROBE*`, `*_RESET*`, and `*_CAPTURE` likely have write-one or edge-trigger semantics. The masks alone do not encode side effects.
- Power/clock/voltage control fields (`RLC_PG_CNTL`, `RLC_CGTT_MGCG_OVERRIDE`, `RLC_CGCG_CGLS_CTRL`, GRTAVFS target fields) can affect hardware availability and timing. The header cannot express required sequencing, polling, or firmware ownership.
- Hypervisor and microcode address/data fields expose privileged control surfaces. Using the wrong `PIPE_SEL`, VMID, bounds, checksum, or cache invalidation sequence could corrupt CP/RLC firmware state.
- Widths vary substantially: 1-bit flags, 2-bit modes, 3-bit remaps, 4-bit modes, 8/10/16-bit selectors, 18-bit ranges, and full-width data fields all appear. Callers must shift before masking or use local field-prep helpers consistently.

## Unresolved Cross-Chunk References

- The preceding chunk contains earlier performance counter value registers, including `GE2_DIST_PERFCOUNTER*` and `GC_EA_CPWD_PERFCOUNTER0_{LO,HI}`, which complete the counter families started before line 17786.
- Register address macros for all names in this chunk are not in this `_sh_mask.h` segment; they should be resolved in the companion `gc_12_0_0_offset.h` or related generated offset headers.
- The mask half of `RLC_SRM_CNTL` and the following `RLC_SRM_GPM_COMMAND_STATUS` and SRM index-control registers continue after line 20336.
- Behavior for the performance monitor, RLC SPM, RTAVFS, RLCG doorbell, CP microcode, and power-gating programming sequences must be inferred from AMDGPU driver source and hardware documentation outside this chunk.


### chunk_0a5edd87d67a_0009 lines 20337-22801

# Chunk Research: chunk_0a5edd87d67a_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`
Line range: 20337-22801

## Scope

This chunk is a generated-style AMD GC 12.0.0 register shift/mask header slice. It contains C preprocessor constants only: `#define` entries for register bit-field `__SHIFT` values and matching `_MASK` values. There are no functions, structs, enums, inline helpers, branches, loops, or runtime statements in this range.

The range starts inside the `RLC_SRM_CNTL` register definition, after that register's shift definitions, and ends inside the `GFX_ICG_GL2C_CTRL` mask definitions. It is therefore not a standalone complete register group at either boundary.

## APIs and Register Surfaces

The API exposed by this chunk is the generated macro namespace consumed by AMDGPU GC/RLC/MES/KFD code. Field macros follow the usual shape:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

This requested range contains 2,155 `#define` directives: 1,083 visible shift macros and 1,072 visible mask macros. The mismatch is expected from the chunk ending before all masks for `GFX_ICG_GL2C_CTRL` are visible and starting after the shifts for `RLC_SRM_CNTL`.

Major register families visible in this chunk:

- RLC SRM/GPM/UTCL1 controls and status: tail of `RLC_SRM_CNTL`, `RLC_SRM_GPM_COMMAND_STATUS`, SRM indexed address/data windows 0-7, `RLC_SRM_STAT`, GPM/SPM/SRM/LX6 UTCL1 control and translated-request error registers, `RLC_UTCL1_STATUS` and `RLC_UTCL1_STATUS_2`.
- RLC clock and power controls: `RLC_CGCG_CGLS_CTRL_3D`, `RLC_CGCG_RAMP_CTRL_3D`, semaphores, `RLC_MEM_SLP_CNTL`, RLC/SMU safe-mode registers, SMU command/message/argument registers, SRM GPM command/abort, IMU bootload address/size/misc/reset-vector fields.
- RLC SPP/profiling and residency accounting: `RLC_SPP_CTRL`, shader profile enable masks, SSF capture and thresholds, inflight read address/data, profiling info registers, PVT status registers, reset/status/stall/PBB fields, CAC mask, and power/clock/deep-sleep/ULV/PCC/general residency counter controls, event counters, and reference counters.
- Interrupt and status surfaces: GPM interrupt status, RLC spare interrupt fields, GFX IH client control and arbiter/SE/SDMA/other status bitmaps, CP/SPM/SDMA interrupt control/info/status fields in the RLCS decoder block, doorbell monitor/range/control/status/data fields, XT core interrupt vector force/clear/mux fields, and GRBM idle/busy interrupt controls.
- Microcontroller and firmware-facing registers: LX6 control/status/firmware version/status, XT core status/fault/reset/reserved fields, IMU bootload status/id status fields, IMU/RLC message data/control/cntl mailboxes, telemetry, mutex, IMU RAM address/data/cntl windows, KMD log controls, GCR phase data/status, and RLC/IMU status fields.
- Address block `gc_gfx_cpwd_cpwd_rlcsdec`: RLCS exception registers, CGCG request/status, SOC/GFX deep-sleep controls, GFX deep-sleep allow masks, GPM status mirrors, aborted power-down sequence, PG change status/read, semaphores, general 0-16 registers, auxiliary registers, UTCL2 control/busy handshakes, SDMA interrupt handling, graphics memory power controls, SE power controls, and `RLC_RLCS_DEC_END`.
- Address block `gc_gfx_cpwd_cpwd_pfvfdec_rlc`: `RLC_SAFE_MODE`, SPM sample/MC/int status/info controls, CSIB address/length fields, CP scheduler/EOF interrupt controls, and spare interrupt fields.
- Address block `gc_gfx_cpwd_cpwd_pwrdec`: GL2C disable masks and clock-gating/ICG controls for IA, WD, GL2A, CP, CPF, CPC, RLC, GCR, GC CAC, GRBM, EA CPWD, and the beginning of GL2C.

## Control Flow

There is no executable control flow in this chunk. Ordering is textual and generated: register comments group related `__SHIFT` and `_MASK` constants, and address-block comments mark hardware decoder regions.

The implicit consuming flow is:

1. A GC 12.0.0 source file includes this header together with the matching offset header.
2. Driver code names a register field through helper macros or direct constants.
3. A value is shifted by the `__SHIFT` macro and constrained or extracted with the corresponding `_MASK` macro.
4. Hardware behavior occurs only when downstream code uses the computed field value in MMIO reads, writes, or read-modify-write operations.

Because many visible registers are command, interrupt, status, acknowledge, reset, safe-mode, bootload, mailbox, or power-management registers, downstream control flow can be strongly affected by the constants here even though this header itself has no branches.

## State Model

This chunk describes hardware register bit layout, not software-owned state.

- RLC/SRM/GPM/UTCL1 fields model firmware command queues, indexed control/data windows, FIFO status, busy/stall status, translated request errors, XNACK redo timers, invalidate/bypass/drop modes, and snooping/fragment controls.
- Clock-gating and power fields model CGCG/CGLS enablement, ramp divisors, memory sleep controls, safe-mode handshakes, deep-sleep allow masks, busy masks, clock-residency counters, and static/power-gating progress status.
- SPP and profiling fields model shader profiling enablement, capture controls, SSF thresholds, per-WGP/PVT status, stall-state updates, inflight reads, and profiling info registers.
- Interrupt/status fields model GPM legacy interrupts, GFX IH client routing and status, XT core interrupt vectors, CP/SPM/SDMA interrupt control/info/status, doorbell monitor status/data, spare interrupts, and GRBM idle/busy status.
- IMU/RLC mailbox and bootload fields model firmware bootload state, ID-loaded bitmaps for IDs 0-63, IMU voltage-change request/ack/data, message data/control toggle handshakes, telemetry current/voltage/temperature/rail data, mutex acquisition, IMU RAM windows, and RLC/IMU liveness/status bits.
- PWRDEC ICG/clock-control fields model dynamic/register/perfmon overrides, client override bitmaps, soft stall override bits, off hysteresis, on delay, and block-specific clock-gating override controls.

## Dependencies

Direct dependencies are preprocessor-level only:

- Consumers include `gc_12_0_0_sh_mask.h` with `gc_12_0_0_offset.h` to combine field masks/shifts with register offsets.
- Visible in-tree consumers include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v12_0.c`, `mes_v12_0.c`, `soc24.c`, `sdma_v7_0.c`, `gfxhub_v12_0.c`, `imu_v12_0.c`, `amdgpu_amdkfd_gfx_v12.c`, and KFD queue/MQD code under `sources/linux/drivers/gpu/drm/amd/amdkfd/`.
- Macro names must remain synchronized with generated offset/default headers and with AMDGPU helper patterns that token-paste register and field names.
- Field meanings depend on the GC 12.0.0 hardware register database and the runtime code that knows which registers are read-only status, write-one-to-clear, command-triggering, or safe to read-modify-write.

Visible address-block context:

- The chunk continues the earlier `gc_gfx_cpwd_cpwd_rlcdec` block that began before this line range.
- It fully enters `gc_gfx_cpwd_cpwd_rlcsdec` at line 21540.
- It then enters `gc_gfx_cpwd_cpwd_pfvfdec_rlc` at line 22398.
- It enters `gc_gfx_cpwd_cpwd_pwrdec` at line 22504 and remains there through the end of the requested range.

## Risks and Edge Cases

- The range begins at `RLC_SRM_CNTL__SRM_ENABLE_MASK`; the corresponding `RLC_SRM_CNTL` register comment and `__SHIFT` macros are in the previous chunk. Chunk-local validators must not treat the visible masks as orphaned definitions.
- The range ends at `GFX_ICG_GL2C_CTRL__EXECUTE_OVERRIDE_MASK`; remaining masks for the same register continue after line 22801. Chunk-local analysis of GL2C ICG override fields is incomplete.
- Names with fields ending in `MASK` generate macros with repeated `MASK`, such as `*_BUSY_MASK_MASK` or `*_ALLOW_MASK_*_MASK`. This is expected from the hardware field names and should not be normalized away.
- Some comments mark registers without local `#define` lines, for example decoder start/end markers. They still carry address-block structure and should not be mistaken for missing macro generation by themselves.
- Many fields are status, ACK, command, reset, interrupt, mailbox toggle, or safe-mode bits. Incorrect downstream use of the masks can clear interrupts, trigger firmware actions, reset blocks, alter power state, or break bootload/mailbox handshakes.
- Full-width `DATA_MASK` or `RESERVED_MASK` fields are common. A full-width mask does not imply a field is safe to write wholesale; access semantics come from the register's hardware contract.
- Repeated arrays and bitmaps, including SRM index windows 0-7, semaphores 0-3, RLC general registers, bootload ID bits 0-63, message data registers, doorbell data pairs, SDMA busy masks 0-7, and GL2A client overrides, are prone to off-by-one and copy/paste errors in tables.
- Manual edits are high risk because this file is generated and consumers may rely on exact spelling for token pasting even when numeric values appear unchanged.

## Unresolved Cross-Chunk References

- `RLC_SRM_CNTL` begins before line 20337. Its shift definitions and register comment must be merged from the previous chunk for a complete field-pair view.
- Earlier parts of the surrounding `gc_gfx_cpwd_cpwd_rlcdec` address block, including prior RLC GPM/general/interrupt definitions, are outside this range.
- `GFX_ICG_GL2C_CTRL` continues after line 22801 with the remaining masks, and `GFX_ICG_GL2C_CTRL1` begins after the requested range.
- Register offsets, base indices, defaults, and reset values are not present in this `*_sh_mask.h` slice. They must be resolved from companion generated GC 12.0.0 headers.
- Runtime semantics for SRM/GPM command queues, UTCL1/UTCL2 errors and busy handshakes, RLC safe mode, SMU/IMU bootload messaging, GFX IH routing, SDMA interrupts, residency counters, and clock-gating overrides are implemented in other AMDGPU/KFD source files and cannot be proven from this macro-only chunk alone.


### chunk_d455a918d9cc_0010 lines 22802-25211

# Chunk Research: chunk_d455a918d9cc_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`
Line range: 22802-25211

## Scope

This chunk is a middle slice of the generated AMD GC 12.0.0 shift/mask header. It contains C preprocessor bitfield constants only: `REGISTER__FIELD__SHIFT` values and `REGISTER__FIELD_MASK` values used by driver code to compose, extract, and update MMIO register fields.

The range is not a standalone header. It begins in the middle of `GFX_ICG_GL2C_CTRL`, after that register's field shifts were defined in the previous chunk, and ends in the middle of `TA_CNTL_AUX`, after its first fourteen shift macros and before the remaining shifts and all masks. Within the requested lines there are 2,177 visible `#define` directives: 1,088 shift macros and 1,089 mask macros. The one extra mask is expected because the chunk opens with trailing masks for a register whose shifts are outside the range.

Visible address blocks cover GC command/security and PSP-decoded registers, CH power/clock override registers, GFX IMU control and RAM access registers, GRBMH/PA front-end registers, SQ shader-queue registers, SX/SPI shader export and interpolator registers, and the start of TP/texture-register fields.

## APIs And Data Defined

- The public API surface is the macro naming contract `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`.
- Shift macros provide the starting bit position for a field. Examples include `GFX_ICG_GL2C_CTRL1__TAG_PROBE_OVERRIDE__SHIFT 0x18`, `GFX_IMU_CORE_CTRL__CRESET__SHIFT 0x0`, `SQ_CONFIG__DISABLE_ILLEGAL_OPCODE_DETECTION__SHIFT 0x17`, `SPI_CONFIG_CU_MASK_CS7__CU_EN_SA1__SHIFT 0x10`, and `TD_CNTL__DONE_SCOREBOARD_DEPTH__SHIFT 0x1a`.
- Mask macros provide the already-shifted bit mask. Examples include `GC_EA_CPWD_SECURE_CTRL__CREST_OFFSET_MASK 0xFFFFFF00L`, `SQ_CONFIG__DISABLE_ISC_PREFETCH_LIMITER_MASK 0x80000000L`, `SX_DEBUG_BUSY__RESERVED_MASK 0xFFFF8000L`, `SPI_GFX_CRAWLER_CONFIG__RA_PSWAVE_CREDITS_MASK 0x1C000000L`, and `TD_CNTL__DONE_SCOREBOARD_DEPTH_MASK 0xFC000000L`.
- Full-width data/address registers use `0xFFFFFFFFL` masks with shift `0`, such as CP/MES/MEC DM index data, IMU RAM data, scratch registers, indirect data, and debug-read data.
- Repeated field layouts appear throughout the chunk: CID security level maps split 16 client IDs into four-bit nibbles; SPI CU masks split SA0 and SA1 into low/high 16-bit halves; SPI lifetime/debug/status registers frequently use paired 16-bit or 8-bit lanes; watchpoint registers repeat for `SQ_WATCH0` through `SQ_WATCH3`.

Major visible register families include:

- Clock-gating override fields for GL2C and CH blocks: `GFX_ICG_GL2C_CTRL1`, `CHI_CHR_MGCG_OVERRIDE`, `ICG_CHA_CTRL`, and `ICG_CHC_CLK_CTRL`.
- CP/PSP/security fields: DM index address/data registers, `CPG_PSP_DEBUG`, `CPC_PSP_DEBUG`, `GC_EA_CPWD_SECURE_CTRL`, SDP non-IO/IO security-level maps, `GRBM_SEC_CNTL`, GRBM CAM index/data, RLC secure interrupt status, and UTC bypass control.
- GFX IMU fields: C2PMSG access control, scratch, RLC RAM index/address/data, core and reset control, D-RAM/I-RAM access, and bootloader address/size fields.
- GRBMH and PA/GE front-end fields: GRBMH control/status, foreground clock-gating targets, soft reset, read error, invalid pipe, shader-array disables, rate controls, PA/CL/SU/SC/PH debug and FIFO fields.
- SQ fields: shader queue configuration, SQC configuration, LDS configuration, random wave priority, SQG status, FIFO sizes, DSM controls, thread trace configuration, SP configuration, arbitration, dynamic VGPR, host trap status, GL1X controls, snapshot control, shader-rate config, interrupt controls, watchpoints, indirect index/data, command fields, and SQC miscellaneous configuration.
- SX/SPI fields: SX debug busy groups, SPI max wave ID, scratch address status, GFX and debug controls, EDC count, debug busy state, CU enable masks for PS/GFX/HP3D/CS, wave lifetime controls/status, WGP work pending, CREST mode, load-balancer counters and masks, GDS credits, export/scoreboard buffer sizes, wave active counters, trap-screen base registers, crawler configs, and related debug reads.
- TP/TA/Td start: `TD_CNTL`, `TD_STATUS`, `TD_POWER_CNTL`, `TD_CNTL2`, `TD_SCRATCH`, `TA_CNTL`, and the beginning of `TA_CNTL_AUX`.

## Control Flow

There is no executable control flow in this chunk. The macros influence driver behavior through compile-time expansion in MMIO helper code.

The typical consuming flow is:

1. GC 12 driver code includes `gc_12_0_0_offset.h` for register offsets and this file for field definitions.
2. Code reads a register with helpers such as `RREG32_SOC15()` or builds a write/update value for `WREG32_SOC15()`/register-update helpers.
3. Callers use a `*_MASK` macro to clear or select the field and a matching `*__SHIFT` macro to position a value.
4. The resulting register value controls hardware state such as clock gating, security overrides, IMU reset/RAM access, shader queue behavior, work distribution, debug/trap controls, and texture unit behavior.

Because these are generated constants, a bad bit position changes runtime control flow indirectly: the driver can enable the wrong hardware field, fail to poll the intended status bit, or corrupt adjacent fields while preserving normal C compilation.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- The constants describe hardware register bit layout and are used to manipulate GPU state in consumers.
- State reachable through visible macros includes GC clock-gating overrides, PSP/secure-access policy, CP/IMU indexed memory windows, GRBMH status and reset state, shader-array and PA/GE front-end behavior, SQ/SQC/LDS arbitration and debug state, SPI CU masks and wave scheduling/debug counters, trap-screen address programming, crawler configuration, and TD/TA texture data behavior.
- Many fields are control bits with hardware-wide impact, for example secure override bits, reset bits, clock-gating override bits, illegal-instruction detection disables, CU enable masks, and deterministic-texture-operation controls.
- Several groups are read/status oriented, such as busy/status/debug-read registers and lifetime/active counters. Consumers must treat those as observational state rather than write configuration even though this header only exposes masks and shifts.

## Dependencies

- Direct GC 12 users include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v12_0.c`, `mes_v12_0.c`, `soc24.c`, `sdma_v7_0.c`, `gfxhub_v12_0.c`, `imu_v12_0.c`, `amdgpu_amdkfd_gfx_v12.c`, `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v12.c`, and `kfd_device_queue_manager_v12.c`, all of which include this generated mask header or the matching offset header.
- The matching register-offset dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_offset.h`. It provides `reg<REGISTER>` and `reg<REGISTER>_BASE_IDX` definitions for registers whose fields are described here.
- Register access depends on AMDGPU/SOC15 helper macros and local register-update helpers that combine `reg*` offsets with `*_MASK` and `*__SHIFT` constants.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/imu_v12_0.c` visibly uses GC 12 IMU and TD-related register names; for example, it accesses `regGFX_IMU_CORE_CTRL` and applies an IMU RLC RAM golden value for `regTD_CNTL`.
- Adjacent generated GC revisions, especially `gc_12_1_0_sh_mask.h` and `gc_11_*_sh_mask.h`, define similar fields and are useful comparison points, but this file is the GC 12.0.0 contract.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A one-bit error in a shift or mask can write the wrong field or span adjacent fields without causing a compiler error.
- Shift/mask pairs must stay aligned: a mask should cover the bit range implied by its companion shift and field width. This chunk has expected unmatched pairs at the source boundaries because it starts after `GFX_ICG_GL2C_CTRL` shifts and ends before `TA_CNTL_AUX` masks.
- Macro names are part of the API. Token-pasting and field-update helpers depend on exact register, field, `__SHIFT`, and `_MASK` spelling.
- Generated empty register comments such as `//TD_DSM_CNTL` and `//TD_DSM_CNTL2` appear without local field macros. Validators must not treat those comments as missing definitions by themselves.
- Many wide or reserved masks are intentional. Examples include full-width data masks and high-bit reserved/debug masks; duplicate shapes across repeated instances are not evidence of copy/paste bugs.
- Security, reset, clock-gating, CU-mask, and illegal-opcode-detection fields are high-risk consumers. Incorrect use can affect GPU initialization, isolation, scheduling, or debug behavior.
- Manual edits are especially risky because this is generated hardware-description data. Regeneration from the authoritative register database is safer than local hand edits unless a hardware erratum explicitly requires a patch.

## Unresolved Cross-Chunk References

- Lines before 22802 contain the `GFX_ICG_GL2C_CTRL` comment and all of that register's shift macros plus early mask macros. This chunk only sees the trailing masks from `RETURN_BUFFER_OVERRIDE_MASK` through `KEY_ARRAY_OVERRIDE_MASK`.
- Lines after 25211 contain the remaining `TA_CNTL_AUX` shift macros beginning with `MINMAG_UNNORM`, all `TA_CNTL_AUX` masks, and the rest of the TP-decoded register block.
- Field use cannot be fully understood from this chunk alone. Runtime semantics require the matching offsets in `gc_12_0_0_offset.h`, the register access helpers, and the GC 12 call sites that read, write, or poll each register.
- The generator source or hardware register database that explains reserved gaps, empty register comments, field widths, and block ordering is outside this chunk.
- Neighbor chunk reports for this same oversized source file were not present at research time, so boundary continuity is inferred directly from the source lines around 22802 and 25211.


### chunk_45aea4e4eaea_0011 lines 25212-27690

# Chunk Research: chunk_45aea4e4eaea_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`
Line range: 25212-27690

## Scope

This chunk is a generated AMD GC 12.0.0 register bitfield header segment. It exports C preprocessor constants only: every register field is represented by a `REGISTER__FIELD__SHIFT` value and a matching `REGISTER__FIELD_MASK` value. There are no functions, types, variables, inline helpers, or runtime branches in this range.

The range starts inside the `TA_CNTL_AUX` field list and ends inside `DB_SHADER_CONTROL`, immediately before the next `DB_DEPTH_CONTROL` register definition. It crosses several address-block comments:

- `gc_gfx_se_gfx_se_rbdec`: DB/RB backend, color buffer, global backend addressing, and cache/debug controls.
- `gc_gfx_se_gfx_se_spipdec2`: SPI queue/event and export throttling controls.
- `gc_gfx_se_rmi_gfx_se_rmidec`: RMI, UTCL1-facing RMI, scoreboard, xbar, XNACK, and spare controls.
- `gc_gfx_se_gfx_se_utcl1dec`: UTCL1 cache/hash/status controls.
- `gc_gfx_se_gfx_se_shdec`: SPI shader program resource, user data, meshlet, and request controls for PS, GS/ES, and HS/LS paths.
- `gc_gfx_se_gfx_se_spipdec`: SPI arbitration, workload pipe percentages, VMID/user accumulator, debug, compute queue reset, context-save status.
- `gc_gfx_se_gfx_se_tcpdec`: TCP watchpoint address/control fields.
- `gc_gfx_se_gfx_se_rasdec`: RAS signature capture/mask registers.
- `gc_gfx_se_gfx_se_gfxdec0`: context DB render/depth/stencil/shader control fields.

## API Surface

The public API is the macro namespace. Downstream kernel code includes this header to compose, update, or decode 32-bit GC register values using the generated names rather than numeric literals. The visible conventions are:

- `*_SHIFT` constants give the least-significant bit position for a field.
- `*_MASK` constants give the complete field bitmask, usually with an `L` suffix.
- One-bit fields have identical shift and single-bit mask semantics; multi-bit fields reserve packed ranges such as `DB_DEBUG__FORCE_Z_MODE_MASK`, `GB_ADDR_CONFIG__NUM_SHADER_ENGINES_MASK`, and `SPI_SHADER_PGM_RSRC1_PS__FLOAT_MODE_MASK`.
- Full-register payload fields use `0xFFFFFFFFL`, for example `TA_SCRATCH__SCRATCH_MASK`, many `SPI_SHADER_USER_DATA_*__DATA_MASK` entries, shader program address low registers, and RAS signature registers.
- High address fragments are narrower, for example `SPI_SHADER_PGM_HI_ES__MEM_BASE_MASK`, `DB_Z_READ_BASE_HI__BASE_HI_MASK`, and related `*_HI` base macros.

Important macro families in this chunk:

- TA texture-address auxiliary/status controls: tail of `TA_CNTL_AUX`, plus `TA_CNTL2`, `TA_STATUS`, and `TA_SCRATCH`.
- DB/RBDEC debug and flow controls: `DB_DEBUG`, `DB_DEBUG2` through `DB_DEBUG7`, `DB_EXCEPTION_CONTROL`, `DB_MEM_CONFIG`, `DB_ARB_CONFIG`, FIFO/watermark/credit registers, DFD indirect select/data, summarizer timeouts, FGCg clock overrides, backend disable, and GB address/backend map identifiers.
- CB backend controls: `CB_HW_CONTROL`, `_1`, `_2`, `_3`, `_4`, memory arbiter, SRAM override, and cache evict point controls.
- RMI and UTCL1 bridge controls/status: general control/status, subblock status, xbar config and arbiters, demux controls, UTCL1 invalidate/perf/fault controls, TCIW formatters, scoreboard controls/statuses, RMI clock controls, GLX CID map, XNACK debug, spare/redundancy fields.
- UTCL1 local controls: bypass/force-range invalidation in `UTCL1_CTRL_1`, hash control, address-logging fields, and status counters/flags.
- SPI shader-stage programming: PS, GS/ES, and HS/LS checksum, program address, resource, user-data, request-control, output-config, accumulator, meshlet, and late allocation/throttle fields.
- SPI front-end controls: arbiter priorities/cycles, pipe percentage allocation for graphics/HP3D/CS queues, VMID accumulator/debug controls, compute queue reset, wavefront context save, and save/restore status.
- TCP watchpoints: address high/low and control fields for watchpoints 0 through 3.
- RAS signatures: signature control/mask and unit signatures for SX, DB, PA, SC, SPI, CB, BCI, and GE.
- Context DB controls: render control, depth view, render overrides, depth/stencil surface info and base addresses, GL1 interface, temporal hints, depth bounds, count control, viewport control, VRS center location, and the beginning of shader depth/stencil interaction control.

## Control Flow

There is no executable control flow. The effective flow is compile-time substitution:

1. Client code includes the generated register address header and this mask header.
2. Client code selects a register macro from an address header and field macros from this header.
3. Values are shifted and masked before being written to MMIO/register packets, or masked and shifted after reads to decode hardware state.

Within the file itself, ordering is linear and grouped by address block, then register, then fields. For each register, the chunk typically lists all `SHIFT` definitions first, followed by all `MASK` definitions. This ordering is important for generated-diff review and for humans comparing fields against hardware specs, but C compilation does not depend on the order except that names must be unique before use by downstream code.

## State Model

The header does not own mutable software state. It describes hardware state layout:

- DB/CB/GB macros model render backend, depth/stencil, compression, cache, clock-gating, arbitration, and debug state.
- RMI/UTCL1 macros model request routing, invalidation, XNACK/fault status, scoreboard flush tracking, and memory-interface behavior.
- SPI shader macros model shader program resource state: program base addresses, SGPR/VGPR counts, scratch/trap/exception flags, LDS/shared VGPR sizing, CU masks, wave limits, user SGPR data, meshlet dimensions, and request scheduling.
- TCP watchpoint macros model debug watch address and mode/control state.
- RAS macros model error-signature collection state.

Because this is a mask file, state validity depends on external register programming code using the right value encodings for each bit range. The macros identify field positions but do not encode enums, legal value ranges beyond bit width, sequencing requirements, or hardware-side dependencies.

## Dependencies

Compile-time dependencies are minimal:

- C preprocessor support for `#define`.
- Consumers that know the paired register address names, usually from adjacent generated GC 12.0.0 register offset/address headers.
- AMDGPU register helper macros/functions elsewhere in the driver, such as field preparation, read-modify-write, packet emission, or debug decode helpers.

Semantic dependencies are external to this chunk:

- The GC 12.0.0 hardware register specification that generated these field positions.
- Matching address definitions for registers named here. This chunk only defines field masks/shifts, not register addresses.
- Cross-stage shader setup code that must keep PS, GS/ES, and HS/LS resource fields consistent with compiler-produced shader metadata.
- Render/depth setup code that must keep DB/CB surface, compression, sample count, swizzle mode, VRS, and shader export controls consistent.
- VM/fault-handling code that must use RMI/UTCL1 invalidation, XNACK, and scoreboard fields with the correct ordering around VMID changes and flush completion.

## Risks

- The line range begins mid-register at `TA_CNTL_AUX`; earlier `TA_CNTL_AUX` fields are outside this chunk. A merged report must reconstruct that register from previous chunk content.
- The line range ends mid-area after `DB_SHADER_CONTROL`; the following `DB_DEPTH_CONTROL` register starts outside this chunk. Context DB coverage is therefore incomplete here.
- Any single-bit drift in generated masks can cause silent hardware misprogramming. The macros do not self-check that each mask aligns with its shift.
- Several fields are named `RESERVED`, `SPARE`, or debug/override/disable fields. These are high-risk for normal driver code because setting them without hardware guidance can change undocumented behavior.
- Many full-width data fields share the same shape, especially `SPI_SHADER_USER_DATA_*` and RAS signature registers. Mechanical generation makes them easy to consume uniformly, but also easy to accidentally index into the wrong shader stage or register family.
- Similar register families exist with small suffix differences, such as `GB_ADDR_CONFIG`, `GB_ADDR_CONFIG_1`, `GB_ADDR_CONFIG_READ`, `SPI_SHADER_REQ_CTRL_PS`, `SPI_SHADER_REQ_CTRL_ESGS`, and `SPI_SHADER_REQ_CTRL_LSHS`. Call sites must choose the generation- and stage-specific register intentionally.
- Address high/low base fields expose only layout, not alignment or address-space rules. Base addresses such as DB Z/stencil read/write bases and SPI program/user-data bases need external validation.
- RMI/UTCL1 invalidation, scoreboard, and XNACK fields describe synchronization/fault state, but this header does not encode the required wait/poll/ack sequence.

## Unresolved Cross-Chunk References

- Earlier chunk needed for the beginning of `TA_CNTL_AUX`, including the register comment and initial field definitions before line 25212.
- Later chunk needed for `DB_DEPTH_CONTROL` and subsequent context DB state that follows `DB_SHADER_CONTROL`.
- Paired address/offset definitions are outside this source file or elsewhere in the generated ASIC register include tree; this chunk cannot map masks to numeric register addresses.
- Enum value meanings for multi-bit fields such as depth compare functions, swizzle modes, compression modes, arbitration modes, shader float modes, and request throttling modes are not defined here.
- Runtime users are not visible in this chunk. To assess actual call-site behavior, search the AMDGPU driver for representative macro names such as `DB_RENDER_CONTROL__DEPTH_CLEAR_ENABLE_MASK`, `SPI_SHADER_PGM_RSRC1_PS__VGPRS_MASK`, `RMI_UTCL1_CNTL1__REG_INV_TOGGLE_MASK`, and `GB_ADDR_CONFIG__NUM_PIPES_MASK`.


### chunk_881b69fd5c99_0012 lines 27691-30189

# Chunk Research: chunk_881b69fd5c99_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`
Line range: 27691-30189

## Scope

This chunk is a generated-style slice of the AMD GC 12.0.0 shader/register shift-mask header. It contains C preprocessor constants only: `__SHIFT` bit positions and `_MASK` bit masks for individual fields in 32-bit graphics-core registers. There are no functions, structs, enums, conditionals, includes, executable statements, or file-level guards in this range.

The requested range contains 2,153 `#define` lines: 1,075 shift macros and 1,078 mask macros. The small mismatch is caused by chunk boundaries. The chunk starts inside the tail of `DB_SHADER_CONTROL`, where only the final mask definitions are visible, and it ends at the first `PA_CL_CLIP_CNTL` shift definition, with the rest of that register outside the range.

Most complete content in this chunk covers depth/stencil state, scissor and viewport state, raster configuration, variable-rate shading state, viewport transform and clip-plane constants, pixel shader interpolation/input export controls, PS input mapping slots, SX color/blend optimization registers, CB blend controls, point-size registers, and the first line of clip-control state.

## APIs And Data Defined

The exported API is macro-only. Consumers include this header and use symbols with these forms:

- `<REGISTER>__<FIELD>__SHIFT`: right-shift amount for a field within a register.
- `<REGISTER>__<FIELD>_MASK`: bit mask selecting that field in a register value.

Consumers pair these constants with the matching GC 12.0.0 register offset header and AMDGPU register helper macros to build, update, or decode MMIO register values.

Major visible register families:

- Partial depth-buffer shader control tail: final `DB_SHADER_CONTROL` masks for pre-shader depth coverage, OREO blend, and intrinsic-rate override fields are present without their matching shifts.
- Depth/stencil and antialiasing state: `DB_DEPTH_CONTROL`, `DB_STENCIL_CONTROL`, `DB_EQAA`, `DB_ALPHA_TO_MASK`, stencil reference/op/read/write mask registers, and BC base address low/high registers.
- Memory policy knobs for scan/depth metadata paths: `SC_MEM_TEMPORAL` and `SC_MEM_SPEC_READ` define VRS, HiZ, and HiS temporal/speculative read/write policy fields.
- Viewport and scissor rectangles: `PA_SC_VPORT_0_TL/BR` through `PA_SC_VPORT_15_TL/BR`, screen/window/generic scissor TL/BR registers, cliprect TL/BR registers 0-3, viewport scissor TL/BR registers 0-15, and cliprect extension registers 0-3.
- User clip plane constants: `PA_CL_UCP_0_X/Y/Z/W` through `PA_CL_UCP_5_X/Y/Z/W` are full-width data-register macros, followed by `PA_CL_PROG_NEAR_CLIP_Z`.
- Raster and screen mapping controls: `PA_RATE_CNTL`, `PA_SC_RASTER_CONFIG`, `PA_SC_RASTER_CONFIG_1`, `PA_SC_SCREEN_EXTENT_CONTROL`, `PA_SC_TILE_STEERING_OVERRIDE`, `PA_SC_EDGERULE`, `PA_SU_HARDWARE_SCREEN_OFFSET`, `CB_CP_PIPEID`, and `CB_CP_VMID`.
- Variable-rate shading and rate feedback: `PA_SC_VRS_OVERRIDE_CNTL`, VRS rate feedback base/ext/size, `PA_SC_VRS_INFO`, VRS rate base/ext/size, and related surface/writeback controls.
- Color-buffer and viewport transform data: `CB_RMI_GL2_CACHE_CONTROL`, blend color channels, guard-band clip/discard adjustments, and viewport scale/offset/Z min/Z max registers for viewports 0-15.
- Pixel shader interpolation and export formats: `SPI_PS_IN_CONTROL`, `SPI_INTERP_CONTROL_0`, `SPI_SHADER_IDX_FORMAT`, `SPI_SHADER_POS_FORMAT`, `SPI_SHADER_Z_FORMAT`, `SPI_SHADER_COL_FORMAT`, `SPI_BARYC_CNTL`, `SPI_PS_INPUT_ENA`, and `SPI_PS_INPUT_ADDR`.
- Pixel shader input routing: `SPI_PS_INPUT_CNTL_0` through `SPI_PS_INPUT_CNTL_31` define offset, flat-shade control, default value, cylinder-wrap, attribute index, component packing, field extension, and primitive-attribute flags. The later slots omit the `FLAT_SHADE` field visible in the earlier slots, so consumers should not assume every slot has identical field count.
- SPI/SX scratch, downconvert, and blend optimization: `SPI_BARYC_SSAA_CNTL`, `SPI_TMPRING_SIZE`, graphics scratch base low/high, `SX_PS_DOWNCONVERT_CONTROL`, `SX_PS_DOWNCONVERT`, `SX_BLEND_OPT_EPSILON`, `SX_BLEND_OPT_CONTROL`, and `SX_MRT0_BLEND_OPT` through `SX_MRT7_BLEND_OPT`.
- Color blend controls: `CB_BLEND0_CONTROL` through `CB_BLEND7_CONTROL` define source/destination blend factors, color/alpha combine functions, separate alpha blend, enable, and ROP3 disable bits for each MRT.
- Tail registers: `PA_CL_POINT_X_RAD`, `PA_CL_POINT_Y_RAD`, `PA_CL_POINT_SIZE`, `PA_CL_POINT_CULL_RAD`, `GE_MAX_OUTPUT_PER_SUBGROUP`, and the first `PA_CL_CLIP_CNTL__UCP_ENA_0__SHIFT` line.

Common field patterns include low/high halfword coordinate packing (`*_X` at shift `0x0`, `*_Y` at shift `0x10`), full-width payload masks (`0xFFFFFFFFL`), repeated per-viewport and per-MRT families, one-bit enable/status/control flags, and compact enum fields with 2-, 3-, 4-, 5-, or 8-bit masks.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is the generated register-map order: depth/stencil fields, scan/raster viewport/scissor fields, clip-plane and viewport transform fields, SPI pixel-shader setup, SX blend optimization, CB blend controls, point-size state, and then the start of clip-control state.

Runtime control flow is implemented by consumers outside this header. A typical consuming path includes the matching offset and mask headers, builds a register value by shifting a requested field value by a `__SHIFT` macro, constrains or selects bits with the matching `_MASK`, and then reads or writes hardware registers through AMDGPU MMIO helpers or generated register-update wrappers.

Because this chunk has no preprocessor branching, it cannot choose behavior by ASIC stepping, feature flag, pipe count, render-backend topology, or shader mode. Those decisions are made by the driver code that selects which registers to program and which field values are legal.

## State And Data Effects

This chunk has no direct state effects. It does not allocate memory, declare storage, acquire locks, access MMIO, submit commands, or mutate driver data structures.

The macros affect hardware state indirectly when used by driver code:

- Depth/stencil macros control Z/stencil enablement, depth writes, stencil operations, front/back stencil compare functions, EQAA sample behavior, alpha-to-mask behavior, and stencil reference/mask values.
- Viewport/scissor/clip macros affect rasterization bounds, window and screen clipping, cliprect inclusion rules, edge rules, hardware screen offsets, viewport scissors, user clip planes, near clip Z, and viewport transform scale/offset/Z bounds.
- Raster configuration and tile-steering macros affect mapping among shader engines, scan converters, packers, render backends, VMID/pipe identification, and screen extent behavior.
- VRS and memory policy macros affect rate image/feedback base addresses, dimensions, override rate selection, feedback writeback, and temporal/speculative behavior for VRS, HiZ, and HiS metadata paths.
- SPI pixel-shader macros affect interpolation modes, point-sprite override components, pixel shader wave width, export formats, barycentric controls, PS input enables, PS input addresses, and per-input attribute mapping.
- SX and CB macros affect render-target downconversion, blend optimization disable/epsilon settings, per-MRT blend optimization equations, and actual per-MRT color/alpha blend state.
- Scratch and temporary-ring macros expose full-width scratch base and temp-ring size programming surfaces for graphics shader operation.

Correctness depends on consumers preserving unrelated bits on partial-field updates, programming repeated register instances with the intended index, and respecting hardware sequencing rules that are not represented in this generated header.

## Dependencies

Visible and inferred dependencies:

- The matching offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_offset.h`, supplies MMIO register offsets and base indexes. This chunk supplies only field positions and masks.
- Known local includers of this GC 12.0.0 mask header include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v12_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v12.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/soc24.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mes_v12_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v7_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/imu_v12_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v12_0.c`, `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v12.c`, and `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_v12.c`.
- AMDGPU register access helpers and generated token-pasting macros depend on the exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention.
- Runtime semantics depend on the GC 12.0.0 hardware register specification or generator database. The mask widths reveal bit layout, but not reset values, legal enum values, access direction, write-one-to-clear behavior, or required programming order.
- Similar register families exist in other GC ASIC headers, but this file is the authoritative bit layout for GC 12.0.0 consumers and should not be mechanically substituted with GC 10.x or GC 11.x definitions.

## Risks And Invariants

- Numeric fidelity is the main invariant. Wrong shifts or masks compile cleanly but can program incorrect depth/stencil state, raster bounds, VRS state, PS input routing, blend equations, or render-target behavior.
- Boundary risk: the chunk begins with only the final `DB_SHADER_CONTROL` masks. The corresponding shifts and earlier masks for that register are before line 27691.
- Boundary risk: the chunk ends at `PA_CL_CLIP_CNTL__UCP_ENA_0__SHIFT`; the remaining clip-control shifts and all masks are after line 30189.
- Repeated register families are intentionally dense: 16 viewport TL/BR pairs, 16 viewport scissor TL/BR pairs, 16 viewport transform/Z groups, 32 PS input control slots, 8 MRT blend-optimization blocks, and 8 CB blend-control blocks. Duplicate-looking values are expected, but a wrong index suffix or copied field name can redirect programming to the wrong register.
- Shift/mask pairing is an invariant for complete registers. Local checks over only this chunk must account for partial boundary registers and for generated field names that may include words such as `MASK` as semantic names.
- Packed coordinate fields often use high-half masks like `0xFFFF0000L` or reduced-width variants like `0x1FFF0000L`; consumers must range-check values before shifting because the preprocessor macros do not enforce legal field values.
- Full-width `DATA_REGISTER`, base-address, scratch, and blend-color masks do not imply all bit patterns are valid for hardware. Alignment, address high/low pairing, and color encoding rules come from consumers and hardware documentation.
- Reserved fields in `DB_DEPTH_CONTROL` and `DB_EQAA` are exposed as macros. Callers still need hardware-specific reserved-bit policy, since this header does not say whether those bits must be preserved or written as zero.
- The `L` suffix on masks is part of the generated C literal style and should be preserved to avoid accidental type/width churn in kernel bit operations.

## Unresolved Cross-Chunk References

- Earlier `DB_SHADER_CONTROL` shift and mask definitions are immediately before line 27691, so this chunk alone cannot describe the full register.
- The rest of `PA_CL_CLIP_CNTL` follows line 30189, including additional `UCP_ENA_*`, clip-mode, disable, kill, rasterization, and mask definitions.
- The file-level license, include guard, earlier GC field groups, later GC field groups, and final `#endif` are outside this range.
- Absolute MMIO addresses, register base indexes, and any generated register lists are outside this chunk, primarily in neighboring GC 12.0.0 offset/header files and AMDGPU runtime tables.
- Consumer code is needed to resolve which of these fields are programmed during graphics pipeline state emission, queue setup, KFD paths, suspend/resume, or initialization.
- Hardware documentation or the generator database is needed for access direction, reset values, valid enum names, reserved-bit policy, write-one-to-clear behavior, VRS programming sequence, blend optimization semantics, and any required synchronization before writing depth/raster/SPI/SX/CB fields.


### chunk_b5046452eb27_0013 lines 30190-32573

# Chunk Research: chunk_b5046452eb27_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`  
Line range: 30190-32573

## Scope

This chunk is part of the generated AMD GC 12.0.0 register bitfield mask header. It exposes preprocessor constants only: visible fields are represented as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros. There are no functions, structs, inline helpers, branches, allocations, or runtime storage in this range.

The range starts inside the `PA_CL_CLIP_CNTL` register group: `PA_CL_CLIP_CNTL__UCP_ENA_0__SHIFT` and the group comment are above the chunk, while the rest of the shifts and all masks are visible here. It ends inside `SQ_DEBUG_STS_GLOBAL`: the chunk includes the `BUSY`, `INTERRUPT_BUSY`, and wave-level shifts plus only the `BUSY_MASK`; the remaining masks continue after line 32573.

The chunk contains 2,180 `#define` lines, split evenly except for the end boundary: 1,091 shift macros and 1,089 mask macros.

## API Surface

The public API is a large set of C preprocessor names consumed by AMDGPU GC 12 code. These names are normally paired with register offset macros from companion address headers and with register access helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, MMIO read/write paths, and PM4 packet construction code.

Major visible macro families include:

- Primitive assembly, clipping, setup, and viewport controls: `PA_CL_CLIP_CNTL`, `PA_CL_VTE_CNTL`, `PA_CL_VS_OUT_CNTL`, `PA_SU_SC_MODE_CNTL`, `PA_CL_NANINF_CNTL`, line stipple controls, primitive filtering, `PA_CL_NGG_CNTL`, over-rasterization, stereo, and `PA_CL_VRS_CNTL`.
- Render target and shader color masks: `CB_TARGET_MASK`, `CB_SHADER_MASK`, and `CB_COLOR_CONTROL`.
- Scan converter and raster state: `PA_SC_MODE_CNTL_0`, `PA_SC_MODE_CNTL_1`, line stipple, line control, AA config, vertex control, centroid priority, sample locations, AA masks, NGG mode, conservative rasterization, shader control, and sample properties.
- Color buffer target state for MRT slots 0 through 7: `CB_COLORn_BASE`, `VIEW`, `VIEW2`, `ATTRIB`, `FDCC_CONTROL`, `ATTRIB2`, `ATTRIB3`, `BASE_EXT`, `INFO`, and `CB_MEMn_INFO`.
- Depth/stencil and HiZ/HiS surface state: `DB_HTILE_SURFACE`, stencil-results compare state, `PA_SC_HIZ_INFO`, `PA_SC_HIS_INFO`, base/base-ext/size registers, `PA_SC_HISZ_CONTROL`, and `PA_SC_HISZ_RENDER_OVERRIDE`.
- Primitive binning and scan-converter tuning: `PA_SC_BINNER_OUTPUT_TIMEOUT_CNTL`, dynamic batch limit, binner control registers, binner override/flags, binner event routing, binner perf thresholds, FIFO sizing, packer wave IDs, ATM control, wave table sizing, and forced EOV count limits.
- VRS and surface-cache controls in the `gc_gfx_se_gfx_se_pfvf_padec` address block: `PA_SC_VRS_SURFACE_CNTL`, `PA_SC_VRS_SURFACE_CNTL_1`, `SC_MEM_SCOPE`, plus VRS-related fields in `PA_CL_VS_OUT_CNTL`, `PA_SC_CONSERVATIVE_RASTERIZATION_CNTL`, and `PA_SC_ENHANCE_3`.
- Hardware enhancement/debug knobs: `PA_SC_ENHANCE`, `PA_SC_ENHANCE_1`, `PA_SC_ENHANCE_2`, `PA_SC_ENHANCE_3`, `PA_PH_ENHANCE`, `PA_SC_HIZ_DEBUG`, and `PA_SC_HIS_DEBUG`.
- A transition into the `gc_gfx_se_gfx_se_pfvf_sqdec` address block with `SQ_RUNTIME_CONFIG` and the beginning of `SQ_DEBUG_STS_GLOBAL`.

The naming convention is consistent across the range:

- `REGISTER__FIELD__SHIFT` gives the least-significant bit position for a field.
- `REGISTER__FIELD_MASK` gives the full unshifted bit mask for that field.
- Full-width data/address registers usually expose one field such as `DATA_REGISTER`, `BASE_256B`, `BASE_256B_EXT`, `THRESHOLD`, or `SIZE` with mask `0xFFFFFFFFL` or a near-full register mask.
- Repeated hardware instances use numbered register prefixes, especially `CB_COLOR0` through `CB_COLOR7`, `CB_MEM0` through `CB_MEM7`, and the 16 `PA_SC_AA_SAMPLE_LOCS_PIXEL_*` registers.

## Control Flow

There is no software control flow in this chunk. All behavior is declarative register layout.

Hardware sequencing implied by these fields is external:

- Rasterization state is assembled by outside code that programs clip/cull controls, viewport transform enables, primitive filter choices, polygon offset, sample locations, conservative rasterization, and shader-output selection before draws.
- Color target programming uses the repeated `CB_COLORn_*` groups to set GPU addresses, slices, mip level, fragment count, compression policy, resource type, format, number type, component swap, blending behavior, and temporal memory policy.
- HiZ/HiS and VRS surface programming uses base/base-ext/size registers plus surface-cache controls and flush/sync-disable fields. Correct sequencing depends on cache invalidation, context synchronization, and render backend state outside this header.
- Binning and PBB behavior is controlled by binner modes, event-control fields, timeout counters, batch/context thresholds, and SC enhancement flags. The chunk describes the knobs, not when the driver should alter them.
- SQ state at the end is status-oriented: `SQ_DEBUG_STS_GLOBAL` exposes busy and wave-level status bits that external debug or reset code can poll or decode.

## State and Hardware Meaning

This chunk describes mutable GPU hardware register state, not software-owned state.

Key state categories visible here:

- Clip/viewport/shader-output state: user clip-plane enables, clip disable and kill controls, DirectX clip-space and rasterization-kill flags, viewport scale/offset enables, vertex format selections, clip/cull distance masks, point size/edge/render-target/viewport/kill/line-width/VRS output enables, and VRS rate combiner bypasses.
- Primitive setup and filtering: face culling, polygon mode and offset enables, provoking vertex policy, perspective correction disable, multi-primitive index-buffer enable, small-primitive filtering, NGG subgroup controls, line stipple, over-rasterization, and stereo state.
- Floating-point exceptional-value handling: `PA_CL_NANINF_CNTL` controls NaN/Inf discard, retain, conversion, W reciprocal behavior, clip-distance handling, and negative-zero output.
- Scan conversion and AA state: line stipple state, SC mode bits, line control, AA sample count/coverage controls, vertex quantization controls, centroid priority order, explicit sample locations for pixel quadrants, and AA masks.
- Geometry and payload state: `GE_SE_ENHANCE`, `VGT_REUSE_OFF`, `VGT_DRAW_PAYLOAD_CNTL`, GS max vertex output and instance count, and NGG subgroup count fields.
- Color buffer target state: eight repeated MRT slots expose base address, slice range, mip level, fragment count, compression and FDCC fields, dimensions, swizzle/tile/resource-type fields, base extension, color format/number type/blend settings, and temporal read/write policy.
- HiZ/HiS and VRS surface state: base addresses, sizes, max tags, evict points, prefetch and flush behavior, nonstalling/partial/EOP sync settings, feedback-rate override, memory-scope controls, and debug overrides for depth/stencil summarization behavior.
- PBB/binner state: binning mode, contexts/states per bin, direct override mode, pipe override flag, event routing tables for CP/VGT/SQ/DB/CB/thread-trace/pixel-pipe events, timeout counters, performance thresholds, FIFO sizes, wave in-flight limits, and forced end-of-vector counters.
- Enhancement and debug state: many fields enable or disable out-of-order scan-converter behavior, clock-gating paths, PBB optimizations, reset processing, fast null-primitive and Z-prepass optimizations, VPZ handling, VRS-rate normalization, and HiZ/HiS test/update behavior. Several fields are named `ECO_SPARE`, `RESERVED`, or `RSVD`, indicating generated access to bits whose public semantics may be limited.

## Dependencies

This header chunk has no direct `#include`s or C dependencies, but practical use depends on:

- Companion GC 12.0.0 address/register headers, especially the matching `_d.h` file that maps these field layouts to register offsets.
- AMDGPU register helper macros that expect the exact `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` naming scheme.
- GC 12 driver code that includes this header, including `amdgpu/gfx_v12_0.c`, `amdgpu/soc24.c`, `amdgpu/mes_v12_0.c`, `amdgpu/gfxhub_v12_0.c`, `amdgpu/sdma_v7_0.c`, `amdgpu/imu_v12_0.c`, `amdgpu/amdgpu_amdkfd_gfx_v12.c`, and KFD queue/MQD code.
- Hardware register database semantics for valid enum values in fields such as formats, number types, sw modes, resource types, sample counts, VRS rates, binning modes, force/override modes, cache flush event masks, and debug mux selections.
- Adjacent chunks of this same generated header for complete register groups split by the requested line boundaries.

## Risks

- Boundary incompleteness: `PA_CL_CLIP_CNTL` starts above this chunk, and `SQ_DEBUG_STS_GLOBAL` continues below it. A merged report must restore those full register definitions.
- Generated-header drift is high impact. A one-bit error in these masks or shifts would directly alter hardware programming for rasterization, render targets, cache behavior, depth/stencil summaries, VRS, or shader debug status.
- The header exposes many low-level tuning and debug bits with names like `DISABLE_*`, `FORCE_*`, `RESERVED_*`, `RSVD`, and `ECO_SPARE*`. These should not be treated as self-documenting safe controls; correct values are ASIC- and firmware-dependent.
- Repeated `CB_COLORn_*` layouts are mechanically similar but must stay per-slot exact. Copying a field from the wrong MRT slot or using an old-generation layout can silently program the wrong target.
- Fields controlling compression, format, swizzle, base address extension, size, and resource type interact with memory tiling and surface metadata outside this chunk. Incorrect combinations can cause rendering corruption or GPU faults.
- HiZ/HiS/VRS surface cache controls include flush, sync, prefetch, max-tag, and evict-point settings. Misprogramming can produce stale depth/stencil/VRS data or introduce synchronization hazards.
- Many binner event-control fields pack two-bit event policies for numerous events. Using the wrong field width or forgetting to preserve adjacent fields can change unrelated event handling.
- The masks use `L`-suffixed integer constants. Callers should use unsigned-width-safe operations where needed, especially for `0x80000000L` masks on platforms where signedness assumptions matter.

## Unresolved Cross-Chunk References

- `PA_CL_CLIP_CNTL__UCP_ENA_0__SHIFT` and the `//PA_CL_CLIP_CNTL` group comment are immediately before line 30190. This report only covers the visible remainder of that register group.
- The next lines after 32573 contain `SQ_DEBUG_STS_GLOBAL__INTERRUPT_BUSY_MASK`, `WAVE_LEVEL_SA0_MASK`, and `WAVE_LEVEL_SA1_MASK`, followed by `SQ_DEBUG_STS_GLOBAL2`, `SH_MEM_BASES`, `SH_MEM_CONFIG`, and `SQ_DEBUG`. The SQ debug/status group is therefore incomplete in this chunk.
- Register offsets are not present in this `_sh_mask.h` file; the merged per-file analysis should connect these field definitions to the matching GC 12.0.0 address header.
- Valid enumerated values for formats, number types, compression modes, swizzle modes, sample counts, binning modes, cache event masks, and VRS/HiZ/HiS debug modes are not defined in this chunk.
- Runtime ownership of these registers is not visible here. Some fields may be programmed through PM4 context state, some through privileged MMIO, and some by firmware or reset/clear-state tables in adjacent driver code.


### chunk_f12032838cc5_0014 lines 32574-35101

# Chunk Research: chunk_f12032838cc5_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`
Line range: 32574-35101

## Scope

This chunk is part of a generated AMD GC 12.0.0 register field mask header. It defines C preprocessor constants for register bit positions and masks using the pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. There are no functions, structs, executable statements, or local algorithms in this range; the API is the macro namespace consumed by AMDGPU/KFD code and register programming helpers.

The range starts in the middle of the `SQ_DEBUG_STS_GLOBAL` register definition, containing only three `_MASK` definitions for fields whose `_SHIFT` definitions are immediately before the chunk. It ends after `TCP_PERFCOUNTER3_LO`, before the paired `TCP_PERFCOUNTER3_HI` and TCP perf filter definitions that follow.

## Address Blocks And Register Families

Visible address block markers:

- `gc_gfx_se_gfx_se_pfonly_spidec` at line 32629.
- `gc_gfx_se_gfx_se_pfonly_utcl1dec` at line 32876.
- `gc_gfx_se_gfx_se_pfonly_tcpdec` at line 33166.
- `gc_gfx_se_gfx_se_pfonly2_spidec` at line 33316.
- `gc_gfx_se_gfx_se_gfxudec` at line 33607.
- `gc_gfx_se_gfx_se_gl1dec` at line 33934.
- `gc_gfx_se_gfx_se_pfonly_secacdec` at line 34339.
- `gc_gfx_se_gfx_se_perfddec` at line 34792.

Before the first visible address block, the chunk completes part of `gc_gfx_se_gfx_se_pfvf_sqdec` content: `SQ_DEBUG_STS_GLOBAL`, `SQ_DEBUG_STS_GLOBAL2`, `SH_MEM_BASES`, `SH_MEM_CONFIG`, `SQ_DEBUG`, `SQ_SHADER_TBA/TMA_LO/HI`.

## API Surface

The chunk contributes about 2,147 macro definitions. They are compile-time constants for packing and extracting fields from 32-bit hardware registers. Callers normally combine a value with `FIELD__SHIFT`, mask it with `FIELD_MASK`, and write/read the register named in the paired offset header.

Important macro groups:

- SQ/debug and shader memory setup: `SQ_DEBUG_STS_GLOBAL*`, `SH_MEM_BASES`, `SH_MEM_CONFIG`, `SQ_DEBUG`, `SQ_SHADER_TBA_*`, and `SQ_SHADER_TMA_*`. `SH_MEM_CONFIG` includes address mode, alignment mode, F8 mode, initial instruction prefetch, and `ICACHE_USE_GL1`.
- SPI debug/control: `SPI_CDBG_SYS_*`, `SPI_GDBG_*`, `SPI_RESET_DEBUG`, `SPI_ARB_CNTL_0`, `SPI_FEATURE_CTRL`, `SPI_SHADER_RSRC_LIMIT_CTRL`, `SPI_COMPUTE_WF_CTX_SAVE_STATUS`, `SPI_CONFIG_CNTL*`, `SPI_GS_THROTTLE_CNTL*`, `SPI_ATTRIBUTE_RING_*`, `SPI_SQG_EVENT_CTL`, and launch guarantee registers.
- UTCL1 and GCRD controls: `UTCL1_CTRL_0`, `UTCL1_CTRL_2`, `UTCL1_FIFO_SIZING`, `UTCL1_IDENTITY_MODE0` through `UTCL1_IDENTITY_MODE7`, `UTCL1_UTCL0_INVREQ_DISABLE`, `GCRD_SA*_TARGETS_DISABLE`, and `GCRD_CREDIT_SAFE`.
- TCP controls: `TCP_INVALIDATE`, `TCP_STATUS`, `TCP_CNTL`, `TCP_CNTL2`, `TCP_CREDIT`, `TCP_COMPRESSION_CNTL`, and `TCP_ARB`.
- Per-CU SPI resource reservations: `SPI_RESOURCE_RESERVE_CU_0` through `_15` and `SPI_RESOURCE_RESERVE_EN_CU_0` through `_15`, with fields for VGPR, SGPR, LDS, waves, barriers, and enables.
- Graphics user-decode registers: tessellation/ring setup (`VGT_TF_RING_SIZE`, `VGT_HS_OFFCHIP_PARAM`, `GE_*_RING_*`), line stipple and screen extents, P3D/HP3D/trap screen controls, SQ thread trace userdata, SQC cache controls, TA BC base addresses, DB occlusion counters, and SPI/GS throttle/configuration.
- GL1/GL1X cache and UTCL0 controls: `GL1_ARB_CTRL`, `GL1_DRAM_BURST_*`, `GL1A_*`, `GL1X_*`, `GL1XA_*`, `GL1C_*`, `GL1XC_*`, including compression mode, compressor override, credits, status, retry, and control fields.
- SE CAC/DIDT power/thermal accounting: `SE_CAC_CTRL_*`, `SE_CAC_*` window and override registers, `DIDT_EDC_*`, and many `SE_CAC_WEIGHT_*` registers for TA, TD, TCP, SQ, SP, LDS, SQC, CU, BCI, CB, DB, SX, GL1C/GL1XC, SPI, PC, PA, SC, and GE contribution weights.
- Perf counter data registers: `GE2_SE`, `GRBMH`, `PA_SU`, `PA_SC`, `SPI`, `PC`, `SQ`, `SQG`, `SX`, `TA`, `TD`, and TCP low/high perf counter data registers. Most define full-width `PERFCOUNTER_LO` or `PERFCOUNTER_HI` fields with mask `0xFFFFFFFFL`.

## Control Flow

There is no runtime control flow in this chunk. Build-time control is limited to the surrounding file include guard. All behavior arises in consumers that include this header and use the macros to form register values.

The implicit data flow is:

1. Consumer code includes `gc_12_0_0_sh_mask.h`.
2. Consumer code also uses register offsets/base indices from `gc_12_0_0_offset.h`.
3. Consumer code constructs values with `value << REGISTER__FIELD__SHIFT`, constrains them with `REGISTER__FIELD_MASK`, and writes or interprets MMIO/indirect register values.

## State Modeled

The state represented here is hardware register state for the GC 12.0.0 graphics shader engine:

- Shader memory configuration and trap handler address state.
- SQ/SPI debug state, wave stall controls, trap enable state, and reset debug inhibition state.
- TCP, UTCL1, GL1, and GL1X cache, invalidation, compression, credit, retry, and status state.
- Per-CU resource reservation state for SPI scheduling.
- Graphics pipeline ring, trap screen, line stipple, occlusion, and thread trace userdata state.
- CAC/DIDT control, throttling, overflow, power delta, and per-block activity weighting state.
- Performance counter readback state across shader, geometry, primitive assembly, scan converter, texture, depth, TCP, GL-related, and SQG blocks.

Because these are masks and shifts only, the current values of that hardware state are not stored in this file.

## Dependencies

Primary dependency is the paired offset header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_offset.h`, which provides `reg*` register addresses and `_BASE_IDX` macros for the same register names. Examples visible in the offset header include `regSQ_DEBUG_STS_GLOBAL`, `regSH_MEM_CONFIG`, `regSPI_SHADER_RSRC_LIMIT_CTRL`, `regTCP_CNTL`, `regGL1C_CTRL`, `regDIDT_EDC_CTRL`, many `regSE_CAC_WEIGHT_*` entries, `regPA_SC_PERFCOUNTER*`, and `regTCP_PERFCOUNTER3_LO`.

Direct include consumers in the repository include GC 12 AMDGPU/KFD sources such as `amdgpu/gfx_v12_0.c`, `amdgpu/mes_v12_0.c`, `amdgpu/soc24.c`, `amdgpu/sdma_v7_0.c`, `amdgpu/gfxhub_v12_0.c`, `amdgpu/imu_v12_0.c`, `amdgpu/amdgpu_amdkfd_gfx_v12.c`, `amdkfd/kfd_mqd_manager_v12.c`, and `amdkfd/kfd_device_queue_manager_v12.c`.

Observed direct macro use from this chunk includes `SH_MEM_CONFIG__ADDRESS_MODE__SHIFT`, `SH_MEM_CONFIG__ALIGNMENT_MODE__SHIFT`, `SH_MEM_CONFIG__INITIAL_INST_PREFETCH__SHIFT`, and related `SH_MEM_CONFIG` fields in GC 12 AMDGPU/KFD setup paths.

## Risks

- Field constants are hardware ABI. A wrong mask, wrong shift, or swapped register family silently programs incorrect hardware bits and can affect hangs, cache coherency, performance counter accuracy, scheduling, throttling, or trap/debug behavior.
- The chunk starts and ends on partial register-family boundaries. Reviewing this chunk alone cannot validate the full `SQ_DEBUG_STS_GLOBAL` definition or the full TCP perf counter/filter sequence.
- Many similarly named macro families differ only by suffix, index, or block variant, for example `GL1C` vs `GL1XC`, `GL1A` vs `GL1XA`, `SPI_RESOURCE_RESERVE_CU_N` vs `SPI_RESOURCE_RESERVE_EN_CU_N`, and perf counter `_LO` vs `_HI`. Mechanical edits are high risk.
- Full-width masks use `0xFFFFFFFFL`. On normal kernel targets this is expected for 32-bit register fields, but consumers must still use appropriate unsigned-width operations when shifting and masking values.
- Several control registers contain debug, reset-disable, stall, throttling, CAC, and DIDT controls. Misuse can hide real faults, perturb performance measurements, or interfere with reset/recovery paths.
- Some registers are PF-only or PF/VF scoped by address block name. Consumers must respect virtualization/access constraints outside this header.

## Unresolved Cross-Chunk References

- `SQ_DEBUG_STS_GLOBAL` starts before line 32574. The `_SHIFT` macros for `BUSY`, `INTERRUPT_BUSY`, `WAVE_LEVEL_SA0`, and `WAVE_LEVEL_SA1`, plus the `BUSY_MASK`, are outside this chunk.
- `TCP_PERFCOUNTER3_LO` is the last complete register in this chunk. `TCP_PERFCOUNTER3_HI` and subsequent `TCP_PERFCOUNTER_FILTER*` definitions begin after line 35101.
- The preceding chunk likely contains the address block marker for the SQ PF/VF decode section and earlier SQ register definitions.
- Later chunks are needed to understand perf counter select/filter registers that pair with the counter data registers listed here.
- Runtime semantics for legal field values, reset defaults, and sequencing are not present in this mask header; they must come from GC 12 hardware documentation, generated register metadata, driver programming code, or the paired offset/default headers if available.


### chunk_279aa576dbb0_0015 lines 35102-37555

# Chunk Research: chunk_279aa576dbb0_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`  
Line range: 35102-37555

## Scope

This chunk is a generated AMD GC 12.0.0 register shift/mask header segment. It contains only C preprocessor constants and register/address-block comments: no functions, structs, enums, global storage, inline helpers, direct MMIO, or executable control flow.

The range contains 2,154 `#define` lines and covers two visible register address blocks:

- The tail of a performance-counter area before `gc_gfx_se_gfx_se_perfsdec`, starting at `TCP_PERFCOUNTER3_HI` and continuing through low/high counter-value registers for TCP, GL1C, GL1XC, CB, DB, RMI, PA_PH, UTCL1, GL1A, and GL1XA.
- `gc_gfx_se_gfx_se_perfsdec`, which defines selection, mode, filter, control, sample-finish, and thread-trace register fields for graphics/shader performance monitoring.
- `gc_gfx_se_gfx_se_pwrdec`, which defines clock-gating, soft-stall, force-clock, and override fields for SPI, PC, BCI, VGT, GS/NGG, PA, SQG, SQ, SP, and the beginning of SX clock-control registers.

The chunk starts on a complete register comment for `TCP_PERFCOUNTER3_HI`, but the matching TCP counter low registers and earlier TCP counter instances are in the previous chunk. It ends mid-register inside `GFX_ICG_SX_CLK_CTRL1`, before that register's remaining masks.

## APIs And Macro Surface

The public API surface is the generated macro namespace:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers pair these constants with matching GC 12.0.0 offset/address macros and AMDGPU register helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `SOC15_REG_GOLDEN_VALUE`, `RREG32`, and `WREG32`-style accessors elsewhere in the driver. This header is included by GC 12 users such as `gfx_v12_0.c`, `mes_v12_0.c`, `sdma_v7_0.c`, `gfxhub_v12_0.c`, `amdgpu_amdkfd_gfx_v12.c`, and KFD queue/MQD code.

Visible macro groups include:

- Counter value windows: `*_PERFCOUNTER[0-7]_{LO,HI}` style definitions for TCP, GL1C, GL1XC, CB, DB, RMI, PA_PH, UTCL1, GL1A, and GL1XA. These expose full-width `PERFCOUNTER_LO` or `PERFCOUNTER_HI` fields.
- TCP filters: `TCP_PERFCOUNTER_FILTER`, `TCP_PERFCOUNTER_FILTER2`, and `TCP_PERFCOUNTER_FILTER_EN` fields for buffer, flat/dim, data and numeric formats, compression enable, shader-write mode, sample count, opcode type, temporal locality, scope, and request mode filtering.
- Perfmon state controls: `GRBMH_CP_PERFMON_CNTL` and `CP_PERFMON_CNTL_1` fields for perfmon state, SPM perfmon state, enable mode, and sample enable.
- Perf counter selectors: repeated `*_PERFCOUNTER<n>_SELECT` and `*_SELECT1` definitions for GE2_SE, GRBMH, PA_SU, PA_SC, SPI, PC, SQ, SQG, SX, TA, TD, TCP, GL1C/GL1XC, CB, DB, RMI, PA_PH, UTCL1, GL1A, and GL1XA. Common fields select event IDs (`PERF_SEL`, `PERF_SEL0..3`), counter modes (`CNTR_MODE`), streaming/perf modes (`SPM_MODE`, `PERF_MODE*`), and in larger GRBMH selectors the per-SIMD/SA/SE enable masks.
- Perf counter controls: `SQG_PERFCOUNTER_CTRL`, `SQG_PERFCOUNTER_CTRL2`, `SQ_PERFCOUNTER_CTRL`, `SQ_PERFCOUNTER_CTRL2`, `SQG_PERF_SAMPLE_FINISH`, `RMI_PERF_COUNTER_CNTL`, `SPI_PERFCOUNTER_BINS`, and `CB_PERFCOUNTER_FILTER`. These fields gate shader-stage counting, disable ME pipe sources, force or VMID-filter counters, expose sample-finish status, filter CB operations/formats/MRTs/sample counts/fragments, and scope RMI counters by transaction/event/TC/CID/VMID/burst threshold.
- SQ thread trace: `SQ_THREAD_TRACE_BUF0/BUF1_{SIZE,BASE_LO,BASE_HI}`, `SQ_THREAD_TRACE_CTRL`, `MASK`, `TOKEN_MASK`, `WPTR`, `HALT`, `POWEROFF_RESTORE_1`, `STATUS`, `STATUS2`, draw/marker/dropped counters, and `FINISH_DONE_DEBUG`. These macros define buffer placement, mode, interrupts, double buffering, high/low-water behavior, SPI/SQ stalls, wave-start filtering, token inclusion/exclusion, write pointer buffer ID, halt/poweroff handshakes, owner VMID, busy/error/full/lost-packet status, and debug counters.
- Power and clock gating: `GFX_ICG_SPI_*`, `CGTX_SPI_DEBUG_CLK_CTRL`, `GFX_ICG_PC_CLK_CTRL`, `GFX_ICG_BCI_CTRL`, `CGTT_VGT_CLK_CTRL`, `CGTT_GS_NGG_CLK_CTRL`, `CGTT_PA_CLK_CTRL`, `CGTT_SQ_CLK_CTRL`, `CGTT_SQG_CLK_CTRL`, `SQ_ALU_CLK_CTRL`, `SQ_TEX_CLK_CTRL`, `SQ_LDS_CLK_CTRL`, `SQ_CLK_CTRL`, `ICG_SQ_CLK_CTRL`, `ICG_SP_CLK_CTRL`, `GFX_ICG_SX_CLK_CTRL0`, and the partial `GFX_ICG_SX_CLK_CTRL1`. These fields expose on/off delays, hysteresis, soft-stall overrides, per-subblock force-clock enables, fine-grained clock-gating overrides, wave-clock overrides, per-WGP force-on masks, debug enables, and reserved high/low regions.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is created by external code that token-pastes or directly references these macro names, combines values with shifts and masks, and performs MMIO reads/writes against the corresponding GC 12.0.0 registers.

The field organization implies several hardware programming flows:

- Perfmon setup flow: select events and modes with `*_PERFCOUNTER*_SELECT*`, configure global perfmon state through CP/GRBMH control fields, optionally enable SPM or VMID-scoped collection, then read low/high counter-value registers.
- Counter filtering flow: narrow TCP, CB, and RMI events by request mode, buffer/data/format/opcode attributes, render-target/sample/fragment attributes, CID/VMID, transaction class, event windows, or burst-length threshold.
- SQ/SQG sampling flow: enable shader-stage counters, disable selected ME pipe sources, optionally force or VMID-filter counting, and observe `SQG_PERF_SAMPLE_FINISH__STATUS`.
- SQ thread-trace flow: program buffer base/size pairs, configure trace mode and token masks, enable interrupts or stalls, poll/write the trace write pointer, request halt/poweroff transitions, and inspect finish, busy, error, owner-VMID, buffer-full, packet-loss, and debug counter fields.
- Clock-control flow: write CGTT/ICG/FGCG override registers to force clocks on, bypass clock-gating logic, tune on/off delays and hysteresis, override stalls, or keep selected shader, SPI, VGT, PA, PC, BCI, SQ, SQG, SP, SX, ALU, TEX, and LDS subblocks active during bring-up, debug, profiling, or power-management workarounds.

Ordering constraints, polling timeouts, write-one-to-clear behavior, self-clearing bits, and legal field encodings are not represented here.

## State Represented

The file defines immutable compile-time constants, but the constants describe these runtime hardware states:

- Performance data state: low/high 32-bit counter values for multiple graphics blocks and up to eight PA_PH counters.
- Selection/configuration state: event select fields, counter modes, perf/SPM modes, sample enable, perfmon state, forced enable, VMID enable mask, shader-stage enables, disabled ME pipe sources, and per-SIMD/SA/SE counter enable masks.
- Filter state: TCP memory/request characteristics, CB operation/format/clear/MRT/sample/fragment filters, and RMI transaction/event/TC/CID/VMID/window/burst-threshold selection.
- Trace state: trace buffer addresses and sizes, trace mode, interrupt/double-buffer/high-water controls, stall controls, wave-start and token masks, write pointer offset and buffer ID, halt/poweroff readiness, owner VMID, finish/error/busy/full/lost-packet flags, and trace marker/draw/drop counters.
- Clock/power-management state: CGTT/ICG on-delay and off-hysteresis fields, soft-stall override bits, force-clock enable bits, performance/register/core/debug override bits, per-WGP force-on masks for shader subunits, and reserved fields that must be preserved or avoided by consumers.

## Dependencies

- Depends on the matching GC 12.0.0 register offset/address headers, especially sibling `gc_12_0_0_offset.h` style generated files, to supply actual MMIO register addresses and base indices.
- Depends on AMDGPU/KFD register helper conventions that expect the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` names to exist exactly as generated.
- Depends on GC 12.0.0 hardware documentation or generator input for field meanings, legal values, access width, reset values, read/write permissions, and side effects.
- Depends on adjacent chunks for complete boundary context: this range does not include the earlier TCP counter set-up registers before `TCP_PERFCOUNTER3_HI`, and it does not finish `GFX_ICG_SX_CLK_CTRL1`.
- Runtime interpretation depends on GC, MES, KFD, GFXHUB, SDMA, profiling, debug, and power-management code outside this header. The header alone does not reveal which fields are used for normal operation versus diagnostics or workaround tables.

## Risks

- Generated mask constants such as `0x80000000L`, `0xFFFF0000L`, and `0xFFFFFFFFL` rely on consumers doing unsigned-width register operations. Ad hoc signed arithmetic or narrower temporary types can mis-handle high-bit and full-width fields.
- Many selector registers are mechanically repeated with similar but not identical field sets. For example, some counters have full `PERF_SEL0..3`/`PERF_MODE0..3` or `CNTR_MODE` fields while others expose only `PERF_SEL` and `PERF_MODE`. Generic code must not assume every block has the richer layout.
- Names ending in `_MASK_MASK` can arise when the hardware field itself is named `*_MASK`, especially in clock-control or thread-trace fields. Consumers must distinguish generated suffixes from semantic mask fields.
- The header exposes debug, trace, clock-force, and soft-stall override controls with the same macro strength as ordinary perf counter selectors. Incorrect writes can perturb power management, clock gating, profiling, or shader execution without producing compile-time failures.
- Reserved fields are explicitly named in several clock-control registers. Full-register writes that do not preserve reserved bits risk hardware-specific side effects.
- This chunk cannot distinguish read-only status fields from writeable controls, write-one-to-clear bits, sticky error flags, or self-clearing commands. Fields such as `STATUS`, `FINISH_DONE`, `WRITE_ERROR`, `BUSY`, `HALT`, `POWEROFF_READY`, `SOFT_RESET`, and override bits require consumer-side semantics.
- Thread-trace buffer base high fields expose only low 13 bits while base low fields are full-width; callers must apply the matching address alignment and address-size rules from hardware documentation, not just the masks in this header.
- Clock-gating override registers may interact with firmware, golden settings, runtime power management, and profiling. Static analysis of this header cannot prove safe sequencing.

## Unresolved Cross-Chunk References

- Previous chunk: needed for the full TCP perf-counter value block, including `TCP_PERFCOUNTER0_LO` through `TCP_PERFCOUNTER3_LO` and any surrounding address-block context before line 35102.
- Previous chunk: needed to determine whether preceding TD/TCP perf-counter controls share filters or counter sequencing with the `TCP_PERFCOUNTER_FILTER*` fields visible here.
- Next chunk: needed to complete `GFX_ICG_SX_CLK_CTRL1`; lines after 37555 contain at least the remaining `DBG_EN`, `RESERVED1`, `SX_SX_IO_SOFT_OVERRIDE`, and `BDS_SOFT_OVERRIDE` masks.
- Next chunk: needed for subsequent SX clock-control registers, beginning with `GFX_ICG_SX_CLK_CTRL2`, and for the rest of the `gc_gfx_se_gfx_se_pwrdec` clock-control area.
- External consumers: needed to resolve legal event IDs for each `PERF_SEL*` field, valid `PERF_MODE`/`SPM_MODE` encodings, RMI/CB/TCP filter value semantics, thread-trace ownership and buffer lifecycle, and clock-gating override sequencing.


### chunk_066fc06e99cb_0016 lines 37556-40059

# Chunk Research: chunk_066fc06e99cb_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`
Line range: 37556-40059

## Scope

This chunk is a generated-style AMD GC 12.0.0 register bitfield header slice. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, runtime branches, include directives, or include-guard boundaries are visible in this range.

The range defines 2,166 `#define` entries. The exported macro API follows the standard AMD register-header convention: `REGISTER__FIELD__SHIFT` gives the low bit position, and `REGISTER__FIELD_MASK` gives the packed mask. Consumers combine these field definitions with matching register address macros from `gc_12_0_0_offset.h`.

## APIs And Data Defined

The chunk starts mid-register with remaining masks for `GFX_ICG_SX_CLK_CTRL1`, then defines full or mostly-full field maps for several hardware register groups:

- Graphics clock-gating override controls: `GFX_ICG_SX_CLK_CTRL2/3/4`, `GFX_ICG_TA_CTRL`, `GFX_ICG_TD_CTRL`, `DB_CGTT_CLK_CTRL_0`, `GFX_ICG_CB_CTRL`, `GFX_ICG_RMI_CTRL`, `GFX_ICG_SE_CAC_CLK_CTRL`, `CGTT_PH_CLK_CTRL0` through `3`, `GFX_ICG_TCP_CTRL`, `ICG_LDS_CLK_CTRL`, `GFX_ICG_UTCL1_CTRL`, and `GFX_ICG_GRBMH_CTRL`.
- Screen control and per-block clock controls under `gc_gfx_se_gfx_sc_pwrdec`: `CGTT_SC_CLK_CTRL0` through `4`, covering delay/hysteresis fields and many SC/PBB/DB/PA interface clock and stall override bits.
- GL1 clock, MGCG, and steering controls under `gc_gfx_se_gfx_se_gl1_pwrdec` and `gc_gfx_se_gfx_se_hypdec`: `ICG_GL1C_CLK_CTRL`, `GL1I_GL1R_MGCG_OVERRIDE`, `GL1XI_GL1XR_MGCG_OVERRIDE`, `ICG_GL1XC_CLK_CTRL`, `ICG_GL1A_CTRL`, `ICG_GL1XA_CTRL`, `GL1_PIPE_STEER`, and `GL1X_PIPE_STEER`.
- User-visible harvest, redundancy, and shader-rate controls: `GC_USER_SHADER_ARRAY_CONFIG`, `GRBMH_GC_USER_SA_UNIT_DISABLE`, `GC_USER_SA_UNIT_DISABLE_1`, `GC_USER_RB_BACKEND_DISABLE`, `GC_USER_RMI_REDUNDANCY`, `GC_USER_SHADER_RATE_CONFIG`, and `GC_USER_SHADER_RATE_CONFIG_1`.
- GRBMH remap controls: `GRBMH_WGP_SA0_REMAP_CNTL`, `GRBMH_WGP_SA1_REMAP_CNTL`, `GRBMH_RB_SA0_REMAP_CNTL`, `GRBMH_RB_SA1_REMAP_CNTL`, and `GRBMH_GRBM_SA_REMAP_CNTL`. These define WGP-side, shader-array, render-backend, and shader-engine remap enable and target fields.
- Security and CAC/power-monitoring registers: `UTCL1_SECURITY`, `GC_CAC_ID`, `GC_CAC_CNTL`, and accumulator registers for CP, EA, UTCL2 router/VML/walker, GE, PMM, SDMA, CHC, RLC, GRBM, and GL2C blocks. Most accumulator registers expose a full-width `ACCUMULATOR_31_0` field.
- CAC and power-break lookup/status registers: `EDC_STALL_TO_RELEASE_LUT_*`, `PCC_STALL_TO_RELEASE_LUT_*`, `STALL_TO_PWRBRK_LUT_*`, `PWRBRK_STALL_TO_RELEASE_LUT_*`, `PWRBRK_RELEASE_TO_STALL_LUT_*`, `FIXED_PATTERN_PERF_COUNTER_1` through `10`, and `HW_LUT_UPDATE_STATUS_1/2`.
- RTAVFS indirect-register fields under `rtavfs_rtavfs_ind_reg_blk`: `RTAVFS_REG0` through the beginning of `RTAVFS_REG189`. These include zone start/stop counts, zone enable masks, VF frequency/voltage-code pairs, guardbands, CPO average dividers, FSM timing counters, PI/voltage regulator controls, PSM controls, CPO start/stop counters, CPO enable masks, average divider controls, zone/error status, ripple counters for CPO0 through CPO63, frequency-counter overrides, debug-bus controls, and the first visible voltage-code result field in `RTAVFS_REG189`.

## Control Flow

There is no runtime control flow in this chunk. It is declarative register metadata consumed by driver code at compile time.

The typical consuming flow is:

1. A GC 12.0.0 implementation file includes `gc_12_0_0_offset.h` for MMIO register addresses and this `gc_12_0_0_sh_mask.h` header for field layouts.
2. Driver code builds or decodes 32-bit register values with helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, or direct mask/shift expressions.
3. The computed values are written to, or read from, hardware registers via AMDGPU/KFD register access paths.

Within this chunk, the visible constants mostly describe low-level control surfaces for clock gating, stall and power-break sequencing, shader-array harvesting/remapping, cache/UTCL security, CAC accounting, and RTAVFS voltage/frequency adaptation. The actual sequencing policy is outside the chunk.

## State And Data Effects

The header itself has no mutable state and performs no reads or writes. Its constants describe mutable GPU hardware state:

- `GFX_ICG_*`, `CGTT_*`, and `ICG_*` fields can force or disable clock-gating behavior for graphics blocks and interfaces.
- `GRBMH_*REMAP*`, `GC_USER_*DISABLE*`, and related fields describe harvested/disabled units, redundancy controls, and logical remapping of WGPs, shader arrays, render backends, and shader engines.
- `UTCL1_SECURITY` exposes an identity-mode enable bit and reserved upper bits.
- `GC_CAC_*` and fixed perf counter fields expose accounting and threshold data used for CAC/power telemetry.
- LUT fields encode hardware transition patterns for EDC/PCC stall-to-release, stall-to-power-break, and power-break release/stall flows; update-status registers expose done/error/error-step fields.
- `RTAVFS_REG*` fields describe AVFS control and observation state, including zone tables, CPO counters, PI gains/limits, voltage regulator controls, PSM measurements, debug-bus selection, and ripple-counter readbacks.

The important invariant is numeric fidelity. If any mask or shift is wrong, consumers can compile successfully while programming or decoding the wrong hardware bitfield.

## Dependencies

- Direct GC 12.0.0 header consumers visible in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v12_0.c`, `soc24.c`, `mes_v12_0.c`, `sdma_v7_0.c`, `gfxhub_v12_0.c`, `imu_v12_0.c`, `amdgpu_amdkfd_gfx_v12.c`, and KFD files `kfd_mqd_manager_v12.c` and `kfd_device_queue_manager_v12.c`.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_offset.h` supplies the matching register addresses. This chunk only supplies field shifts and masks, so absolute register locations cannot be derived from it alone.
- Common AMDGPU/KFD register helpers depend on the exact token spelling of `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Renaming a macro is an API break even if the numeric value is unchanged.
- The register families are ASIC-specific. Similar names exist in other `gc_*_sh_mask.h` headers, but adjacent generations may have different field counts or bit positions. For example, this chunk's GC 12.0.0 WGP remap fields expose WGP0-WGP7 per side, while another generation may expose a different number of WGP slots.

## Risks And Invariants

- This file is generated hardware-contract data. Manual edits risk divergence from the authoritative register database and from the matching offset header.
- Reserved fields must remain preserved by consumers doing read/modify/write operations. Several registers expose large `RESERVED` masks, especially in RTAVFS and clock-control areas.
- Full-width fields such as `ACCUMULATOR_31_0`, `PERF_COUNTER`, and many zone enable masks should not be treated as narrow bitfields.
- Repeated register families must stay aligned by instance number. Examples include `CGTT_SC_CLK_CTRL0` through `4`, `GC_CAC_ACC_*` accumulators, `FIXED_PATTERN_PERF_COUNTER_1` through `10`, `RTAVFS_REG54` through `117` CPO start/stop counters, and `RTAVFS_REG122` through `185` CPO ripple counters.
- Clock-gating and stall override bits are high-risk in consumers because setting a wrong bit can alter power/performance behavior or mask a hardware clock/stall path unexpectedly.
- Remap and harvest fields are high-risk because they affect logical routing of GPU units; incorrect masks could expose disabled units or route work to the wrong WGP/RB/SA target.
- RTAVFS fields are high-risk because voltage/frequency adaptation, PI loop parameters, and override selectors can affect stability and power management if programmed incorrectly.

## Unresolved Cross-Chunk References

- Lines before this chunk contain the heading and shift definitions for `GFX_ICG_SX_CLK_CTRL1`; this chunk begins at its `DBG_EN`, reserved, `SX_SX_IO_SOFT_OVERRIDE`, and `BDS_SOFT_OVERRIDE` masks.
- Lines before this chunk also contain earlier graphics clock-control blocks such as `ICG_SP_CLK_CTRL` and `GFX_ICG_SX_CLK_CTRL0`; this chunk continues that larger clock-gating section.
- Lines after this chunk complete `RTAVFS_REG189` with the remaining masks for `RTAVFSVOLTCODEFROMBINARYSEARCH`, `RTAVFSVDDREGON`, `RTAVFSVDDABOVEVDDRET`, and `RESERVED`, then continue into `RTAVFS_REG190` and later RTAVFS controls.
- The full RTAVFS block is not complete in this range. `RTAVFS_REG0` through part of `RTAVFS_REG189` are visible here, but later AVFS control/status registers are outside the chunk.
- The matching offset/base-index definitions are outside this source file in `gc_12_0_0_offset.h`; this chunk cannot identify MMIO addresses or index spaces by itself.
- Actual programming and validation paths for the visible macros live in AMDGPU/KFD implementation files and common register helper macros outside this chunk.


### chunk_eef78f13ede0_0017 lines 40060-40550

# Chunk Research: chunk_eef78f13ede0_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_0_0_sh_mask.h`  
Line range: `40060-40550`

## Scope

This chunk is the final slice of a generated AMD GC 12.0.0 register shift/mask header. It contains C preprocessor constants only: no functions, structs, enums, direct register accesses, branches, or loops.

The visible macro contract is the standard AMD ASIC register-field surface:

- `<REGISTER>__<FIELD>__SHIFT` gives the low bit position for a field.
- `<REGISTER>__<FIELD>_MASK` gives the bit mask used to isolate or program that field.
- Address-block comments group related register fields by generated hardware block.

The chunk starts mid-register with the tail masks for `RTAVFS_REG189`, then completes `RTAVFS_REG190` through `RTAVFS_REG194`, defines the `PACKER_CONTROL` fields, covers a large Shader Queue indexed-register block under `gfx_se_sqind`, defines two `gfx_se_secacind` CAC registers, and ends the file with `#endif`.

## APIs And Data Surface

The exported API surface is macro-only. Consumers include this header together with matching GC 12.0.0 register address/offset headers and use the masks/shifts with AMDGPU register helper macros or generated register tables.

Visible macro families:

- `RTAVFS_REG189` tail masks: voltage code, regulator-on, above-retention-voltage, and reserved fields. The matching shifts and earlier fields are outside this chunk.
- `RTAVFS_REG190`: runtime AVFS control fields for ignoring RLC requests, ripple-counter output selection, running the loop, saving/restoring CPO weights, and resetting retention registers.
- `RTAVFS_REG191`: debug stop-point controls for the RTAVFS state machine, including startup, idle, reset/start CPO/ripple-counter phases, final result ready, voltage-code ready, target-voltage ready, stop CPOs, and wait-for-ack.
- `RTAVFS_REG192` through `RTAVFS_REG194`: AVFS scaled/final minimum CPO counts, FSM state, and ripple-counter readback.
- `PACKER_CONTROL`: a 64-bit register layout with present/enable bits, stream ID, and reserved fields.
- `SQ_DEBUG_STS_LOCAL`, `SQ_DEBUG_CTRL_LOCAL`, `SQ_WAVE_ACTIVE`, and `SQ_WAVE_VALID_AND_IDLE`: local SQ debug status/control and wave-slot visibility.
- `SQ_WAVE_*` state registers: wave mode, status, private state, GPR/LDS allocation, instruction-buffer status/debug, exception flags, trap control, scratch base, hardware IDs, scheduler mode, shader cycle counters, DVGPR allocation, PC, TTMP registers, `M0`, and `EXEC`.
- `SQ_PERF_SNAPSHOT_*`: performance snapshot data and PC fields.
- `SE_CAC_ID` and `SE_CAC_CNTL`: shader-engine CAC block/signal selection and threshold fields.

## Control Flow

There is no runtime control flow in this range. The only ordering semantics are generated-file organization:

1. Address-block comments select a hardware register block.
2. Register comments introduce a register name.
3. Most registers list all `__SHIFT` macros first, followed by the matching `_MASK` macros.
4. Repeated wave-state registers use consistent one-field or packed-field patterns.
5. The final `#endif` closes the header guard opened earlier in the file.

Runtime behavior is supplied by code that includes this header and performs MMIO reads/writes through AMDGPU register helpers. For example, code may read an SQ wave status register, mask `SQ_WAVE_STATUS__VALID_MASK`, then shift by `SQ_WAVE_STATUS__VALID__SHIFT` to test whether a selected wave slot is valid. This chunk itself does not show those call sites.

## State And Register Semantics

All state described here is hardware register state, exposed indirectly by constants:

- RTAVFS fields model adaptive-voltage/frequency loop control, debug stop points, CPO counts, FSM state, and ripple-counter readback.
- `PACKER_CONTROL` appears to describe a debug/trace packing port: presence, enable, stream ID, and wide reserved upper bits.
- SQ debug status fields expose local busy state and per-subunit busy flags (`SQ`, `IS`, `IB`, `ARB`, `EXP`, `BRMSG`, and `VM`).
- Wave-state fields expose or control selected wave execution context: mode flags, trap/debug status, validity/idle state, privilege/trap state, barrier state, priorities, halt/error flags, scratch/perf/ttrace enablement, VGPR/LDS allocation, outstanding instruction-buffer counters, exception flags, trap enables, scratch base address, hardware identity, scheduler dependency mode, cycles, PC, temporary trap registers, `M0`, and execution masks.
- DVGPR allocation is split across `SQ_WAVE_DVGPR_ALLOC_LO` and `SQ_WAVE_DVGPR_ALLOC_HI`, with four 7-bit segment fields per register.
- `SQ_WAVE_TTMP0` through `SQ_WAVE_TTMP15`, `SQ_WAVE_M0`, `SQ_WAVE_EXEC_LO`, and `SQ_WAVE_EXEC_HI` are full-width data-style fields with masks of `0xFFFFFFFFL`.
- `SE_CAC_ID` packs CAC block and signal selection into low bits, while `SE_CAC_CNTL` exposes a 16-bit threshold.

The header does not identify access permissions. Some fields are named like controls, others like status/readback, and consumers must rely on hardware documentation or generated register metadata outside this `_sh_mask.h` file to know whether a field is writable.

## Dependencies

This chunk depends on the broader generated GC 12.0.0 register ecosystem:

- The file-level include guard and earlier generated context before line 40060.
- Matching register address/offset definitions, typically in paired GC 12.0.0 offset headers, because this file only defines field layouts.
- AMDGPU register helper macros and generated register tables that combine register addresses with these shift/mask names.
- RLC/AVFS management code for the `RTAVFS_REG*` fields.
- Debug, profiling, wave inspection, and trap/debug support paths for the `SQ_*` wave and performance snapshot fields.
- Hardware documentation or generator metadata for field access permissions, reset values, enumerated meanings, and per-ASIC validity.

## Risks And Maintenance Notes

- Generated-header risk: hand-editing any shift or mask can silently break register programming or debug readback. Corrections should come from the ASIC register generator or authoritative hardware metadata.
- Boundary risk: the chunk begins with masks for `RTAVFS_REG189` but not the corresponding field shifts, so that register cannot be fully validated from this slice alone.
- Width risk: `PACKER_CONTROL` uses 64-bit masks such as `0xFFFFFFFFFFFFFF00L`, while most other fields are 32-bit. Consumers and generator tooling must preserve the intended integer width.
- Signedness risk: masks with the high bit set, such as `0x80000000L`, `0xC0000000L`, `0xE0000000L`, and `0xF8000000L`, rely on the kernel's existing unsigned register-helper usage.
- Packed-field risk: many fields share a register word. A mismatched shift/mask pair can corrupt adjacent wave state, trap state, or debug counter fields.
- Status/control confusion risk: fields named `BUSY`, `IDLE`, `VALID`, `CURRENT`, exception flags, and performance snapshot values may be read-only or write-one-to-clear, but those semantics are not visible here.
- ABI naming risk: macro names are consumed mechanically. Apparent spelling quirks such as `RTAVFSSTOPATTARGETVOLATGEREADY` should not be corrected locally unless all generated headers and users are regenerated consistently.

## Unresolved Cross-Chunk References

- The start of `RTAVFS_REG189` is before line 40060; its shifts and earlier fields are needed to validate the visible tail masks.
- The file header, include guard name, generation provenance, and all earlier GC 12.0.0 register blocks are outside this chunk.
- Matching register address macros and base/index definitions are not in this `_sh_mask.h` slice.
- Access permissions, reset values, enumerated field meanings, and hardware sequencing requirements are not encoded here.
- Runtime consumers for RTAVFS, SQ wave inspection, trap/debug handling, performance snapshots, and CAC programming are outside this chunk and must be inspected separately to determine which fields are actively used.

