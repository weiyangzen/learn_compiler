# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_8e7952dfa3f8_0001: lines 1-2574
- chunk_56134568643d_0002: lines 2575-5130
- chunk_479ba1bc96f6_0003: lines 5131-7587
- chunk_bec62aa53fbf_0004: lines 7588-9919
- chunk_889764de086f_0005: lines 9920-12292
- chunk_cc801b25565e_0006: lines 12293-14940
- chunk_90bda7d49aac_0007: lines 14941-17385
- chunk_6006dc464e75_0008: lines 17386-19881
- chunk_eaf71d3a8543_0009: lines 19882-22331
- chunk_501642a22854_0010: lines 22332-24728
- chunk_1e12743db960_0011: lines 24729-27328
- chunk_9d2af1cd2fa5_0012: lines 27329-30062
- chunk_a0ff13b3026a_0013: lines 30063-32612
- chunk_34a8f003c601_0014: lines 32613-35148
- chunk_d6ea322b1477_0015: lines 35149-37579
- chunk_bf615a1d3469_0016: lines 37580-40159
- chunk_3c6bf49f4b77_0017: lines 40160-41664

## Synthesized Findings

### chunk_8e7952dfa3f8_0001 lines 1-2574

# Chunk Research: chunk_8e7952dfa3f8_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`  
Line range: 1-2574

## Scope

This chunk is the opening slice of a generated AMD GPU register bitfield-mask header for GC 11.0.0. It contains the copyright/license block, include guard `_gc_11_0_0_SH_MASK_HEADER`, the complete `gc_sdma0_sdma0dec` address block, and the first few definitions of the following `gc_sdma0_sdma1dec` block. The source file is 41,664 lines, so this chunk is only the start of the header.

The exported API is entirely preprocessor macros. Each visible register field is represented as:

- `<REGISTER>__<FIELD>__SHIFT`, a numeric bit offset.
- `<REGISTER>__<FIELD>_MASK`, a bit mask, commonly with an `L` suffix.

There are no C functions, types, variables, or runtime initialization in this chunk.

## API Surface

The chunk starts with `SDMA0_*` masks for the SDMA0 decoder:

- Top-level SDMA0 control and identity registers: `SDMA0_DEC_START`, `SDMA0_F32_MISC_CNTL`, global timestamp low/high, `SDMA0_POWER_CNTL`, `SDMA0_CNTL`, `SDMA0_ID`, and `SDMA0_VERSION`.
- SDMA0 command/control tuning registers: `SDMA0_CHICKEN_BITS`, `SDMA0_CHICKEN_BITS_2`, `SDMA0_CNTL1`, `SDMA0_HBM_PAGE_CONFIG`, `SDMA0_BA_THRESHOLD`, `SDMA0_ATOMIC_CNTL`, `SDMA0_RELAX_ORDERING_LUT`, `SDMA0_GLOBAL_QUANTUM`, `SDMA0_CRD_CNTL`, `SDMA0_RLC_CGCG_CTRL`, `SDMA0_AQL_STATUS`, `SDMA0_TLBI_GCR_CNTL`, and `SDMA0_TILING_CONFIG`.
- Addressing and fetch state: `SDMA0_GB_ADDR_CONFIG`, `SDMA0_GB_ADDR_CONFIG_READ`, ring/IB fetch offsets, physical address low/high, hole address low/high, scratch RAM data/address, timestamp capture, and microcode checksums.
- Status and diagnostics: `SDMA0_STATUS_REG`, `SDMA0_STATUS1_REG`, `SDMA0_STATUS2_REG`, `SDMA0_STATUS3_REG`, `SDMA0_STATUS4_REG`, `SDMA0_STATUS5_REG`, `SDMA0_STATUS6_REG`, `SDMA0_INT_STATUS`, `SDMA0_ERROR_LOG`, `SDMA0_CLOCK_GATING_STATUS`, `SDMA0_FED_STATUS`, EDC configuration/counter/clear registers, and dummy/public debug registers.
- UTCL1/MMU-related fields: `SDMA0_UTCL1_CNTL`, watermarks, timeout, page attributes, read/write status, invalidation controls, read/write XNACK address/status pairs, and DBIT address/index helpers.
- Queue control blocks for SDMA0 queues 0 through 7. Each queue repeats a mostly identical macro family for ring-buffer control, base addresses, read/write pointers, writeback/poll addresses, IB control and base/size fields, skip count, context status, doorbell status/log/offset, CSA address, schedule control, preemption controls, AQL controls, minor pointer update, mid-command data slots 0-10, and mid-command control.

At the end of the chunk, line 2556 starts the `gc_sdma0_sdma1dec` address block. Lines 2557-2574 include complete `SDMA1_DEC_START`, `SDMA1_F32_MISC_CNTL`, timestamp, and power-control macros, plus only the first two `SDMA1_CNTL` shift definitions. The `SDMA1_CNTL` masks and remaining SDMA1 registers continue after this chunk.

## Control Flow

There is no executable control flow. The only compile-time flow is the include guard:

- `#ifndef _gc_11_0_0_SH_MASK_HEADER`
- `#define _gc_11_0_0_SH_MASK_HEADER`

The closing `#endif` is outside this chunk. Consumers include this header to compile symbolic bit operations against memory-mapped GPU registers. Typical use is to combine a base register address from the companion offset header with these masks/shifts for read-modify-write, polling, and field extraction.

The logical hardware-control flow implied by the macros is:

1. Configure global SDMA0 behavior with `SDMA0_CNTL`, power, clock-gating, chicken/tuning, address-config, and UTCL1/MMU fields.
2. Configure queue-local ring buffers and IB state through per-queue `SDMA0_QUEUE<n>_*` registers.
3. Enable/disable or poll queue state using `RB_ENABLE`, `CONTEXT_STATUS`, doorbell, preempt, and status bits.
4. Inspect fault, ECC/EDC, XNACK, timeout, and status registers for diagnostics and recovery.

## State Model

The state represented by this chunk is hardware register state, not software-owned storage.

- Most fields describe persistent hardware configuration bits until changed by driver register writes.
- `*_STATUS*`, `*_ERROR_LOG`, `*_FED_STATUS`, EDC, and XNACK fields expose latched or live hardware state for polling and diagnostics.
- Queue registers model eight independent SDMA0 queue contexts. The repeated queue families suggest consumers can either use queue-specific macro names or derive queue register addresses elsewhere while reusing bit layouts.
- Ring-buffer and indirect-buffer fields expose address alignment constraints through nonzero shifts and low-bit-cleared masks, for example pointer/address fields with shifts of `0x2` or `0x5`.
- Several fields are explicitly reserved. Consumers must avoid treating reserved fields as stable driver API unless another hardware document or generated header revision confirms their semantics.

## Dependencies and Consumers

This chunk depends only on the C preprocessor; it does not include other headers in the visible range. Its definitions must be consistent with companion GC 11.0.0 register offset headers, especially the matching `gc_11_0_0_offset.h`/address-definition files used by AMDGPU code.

Repository consumers visible from include search include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v6_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v11.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/mes_v11_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v3_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_v11.c`
- `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v11.c`
- display and SOC integration files that include the same generated header.

One direct use visible in `amdgpu_amdkfd_gfx_v11.c` manipulates `SDMA0_QUEUE0_RB_CNTL__RB_ENABLE_MASK` in SDMA queue enable/disable paths. That makes queue-control mask correctness operationally important for KFD/AMDGPU SDMA scheduling.

## Risks

- This is generated hardware-interface data. Any incorrect shift or mask can cause writes to the wrong hardware bits, leading to queue hangs, bad address programming, interrupt issues, or GPU faults.
- The chunk boundary splits `SDMA1_CNTL`: line 2574 contains only `SDMA1_CNTL__SEM_WAIT_INT_ENABLE__SHIFT`. The corresponding remaining shifts and masks are outside this chunk, so this report cannot validate SDMA1 control completeness.
- The header contains repeated queue macro families. Mechanical copy or generation errors can be subtle because queue 0-7 layouts are highly similar but must remain aligned with the underlying register map.
- Many masks use 32-bit values with an `L` suffix, including high-bit masks such as `0x80000000L`. Consumers should use unsigned-width-safe operations where compiler integer width/sign rules might matter.
- Reserved fields are exposed as macros. Driver code writing whole registers must preserve reserved bits unless hardware documentation says otherwise.
- Address/pointer masks encode alignment. Consumers that shift or mask in the wrong order can silently truncate GPU addresses, especially for ring-buffer pointer writeback, IB base, CSA address, and poll address fields.

## Unresolved Cross-Chunk References

- The include guard close and all later address blocks are outside this chunk.
- `SDMA1_CNTL` starts at the chunk end and continues after line 2574, so SDMA1 interrupt/preempt/fault-control masks cannot be summarized completely here.
- The rest of the `gc_sdma0_sdma1dec` block, and any subsequent GC, CP, GDS, shader, or graphics-register blocks in the same file, are outside this range.
- Companion offset/register-address definitions are required to understand where these bitfields are applied in MMIO space.
- Consumer code determines register sequencing, locking, reset order, and read-modify-write policy; this chunk only provides symbolic bit positions.


### chunk_56134568643d_0002 lines 2575-5130

# Chunk Research: chunk_56134568643d_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`
Line range: 2575-5130

## Scope and Role

This chunk is a generated-style AMD GPU register field mask header segment for GC 11.0.0 SDMA-related registers. It exports C preprocessor constants only: every visible API is a `#define` naming a register field's bit shift or bit mask. There are no functions, types, local variables, runtime branches, or executable control flow in this range.

The dominant naming contract is:

- `<REGISTER>__<FIELD>__SHIFT` gives the field's low bit position.
- `<REGISTER>__<FIELD>_MASK` gives the field mask as a 32-bit hex literal with `L` suffix.
- Comment lines such as `//SDMA1_QUEUE0_RB_CNTL` group following definitions by hardware register.
- Address block comments near the end identify hypervisor decode blocks: `gc_sdma0_sdma0hypdec` and `gc_sdma0_sdma1hypdec`.

Consumers are expected to include this header together with the matching register offset header, then use these constants to compose, mask, extract, or test AMD GPU register values in driver code.

## Exported Macro Groups

The chunk begins in the middle of `SDMA1_CNTL`. Lines 2575-2608 provide most, but not all, control-field shifts and masks for SDMA1 interrupts, byte swapping, preemption, page fault/null/retry interrupts, performance counting, world switch, context-empty, frozen, indirect-buffer preempt, and ring-buffer preempt.

Early SDMA1 global and engine-control groups cover:

- `SDMA1_CHICKEN_BITS`: stall, burst, 256-byte combine, overlap, RAW check, T2L, clock-gating override, clock-gating status output, software freeze, and reserved high bits.
- `SDMA1_GB_ADDR_CONFIG` and `SDMA1_GB_ADDR_CONFIG_READ`: pipe count, pipe interleave, compressed fragments, packers, shader engines, and render-backends-per-SE layout fields.
- Fetch/program/status helpers: `SDMA1_RB_RPTR_FETCH`, `SDMA1_RB_RPTR_FETCH_HI`, `SDMA1_SEM_WAIT_FAIL_TIMER_CNTL`, `SDMA1_IB_OFFSET_FETCH`, `SDMA1_PROGRAM`, `SDMA1_STATUS_REG`, `SDMA1_STATUS1_REG`, `SDMA1_CNTL1`, `SDMA1_HBM_PAGE_CONFIG`, and `SDMA1_UCODE_CHECKSUM`.

Scheduling, error, VM, and UTCL1-related groups include:

- Freeze and scheduling/quanta: `SDMA1_FREEZE`, `SDMA1_PROCESS_QUANTUM0`, `SDMA1_PROCESS_QUANTUM1`, `SDMA1_WATCHDOG_CNTL`, `SDMA1_QUEUE_STATUS0`.
- EDC and identity/version: `SDMA1_EDC_CONFIG`, `SDMA1_EDC_COUNTER`, `SDMA1_EDC_COUNTER_CLEAR`, `SDMA1_ID`, and `SDMA1_VERSION`.
- Atomic and virtual-memory path controls: `SDMA1_ATOMIC_CNTL`, `SDMA1_ATOMIC_PREOP_LO`, `SDMA1_ATOMIC_PREOP_HI`, `SDMA1_UTCL1_CNTL`, `SDMA1_UTCL1_WATERMK`, `SDMA1_UTCL1_TIMEOUT`, `SDMA1_UTCL1_PAGE`, read/write UTCL1 status registers, invalidation registers, and XNACK read/write fault reporting registers.
- Ordering and tuning: `SDMA1_RELAX_ORDERING_LUT`, `SDMA1_CHICKEN_BITS_2`, `SDMA1_TLBI_GCR_CNTL`, `SDMA1_TILING_CONFIG`, and `SDMA1_CRD_CNTL`.

Diagnostic/status groups include:

- Multi-register status surfaces: `SDMA1_STATUS2_REG`, `SDMA1_STATUS3_REG`, `SDMA1_STATUS4_REG`, `SDMA1_STATUS5_REG`, and `SDMA1_STATUS6_REG`.
- Address and logging helpers: `SDMA1_PHYSICAL_ADDR_LO`, `SDMA1_PHYSICAL_ADDR_HI`, `SDMA1_ERROR_LOG`, `SDMA1_INT_STATUS`, `SDMA1_HOLE_ADDR_LO`, `SDMA1_HOLE_ADDR_HI`, `SDMA1_SCRATCH_RAM_DATA`, and `SDMA1_SCRATCH_RAM_ADDR`.
- Clocking and microcontroller/fetch-path status: `SDMA1_CLOCK_GATING_STATUS`, `SDMA1_TIMESTAMP_CNTL`, `SDMA1_UCODE1_CHECKSUM`, `SDMA1_CE_CTRL`, and `SDMA1_FED_STATUS`.

The largest section defines an eight-queue SDMA1 schema from `SDMA1_QUEUE0_*` through `SDMA1_QUEUE7_*`. Each queue has largely repeated registers for:

- Ring-buffer control, base, read/write pointers, read-pointer writeback address, and write-pointer polling address.
- Indirect-buffer control, read pointer, offset, base, and size.
- Queue skip, context status, doorbell, doorbell log, doorbell offset, CSA address, scheduling, sub-remaining count, preemption, dummy register, AQL control, minor pointer update, ring-buffer preempt request, mid-command data words `DATA0` through `DATA10`, and mid-command control.

`QUEUE0_CONTEXT_STATUS` includes a `USE_IB` bit in this chunk, while `QUEUE1_CONTEXT_STATUS` through `QUEUE7_CONTEXT_STATUS` follow the same general status shape but do not expose a `USE_IB` macro in the visible definitions. Queue context status also tracks selected/idle/expired/exception/ctxsw/preempt-disable/read-pointer-writeback idle/write-pointer update pending/update-fail count fields.

At the end, the chunk transitions into hypervisor decode register masks:

- `SDMA0_UCODE_ADDR`, `SDMA0_UCODE_DATA`, `SDMA0_BROADCAST_UCODE_ADDR`, `SDMA0_BROADCAST_UCODE_DATA`, and `SDMA0_F32_CNTL` under `gc_sdma0_sdma0hypdec`.
- `SDMA1_UCODE_ADDR` and the first macro of `SDMA1_UCODE_DATA` under `gc_sdma0_sdma1hypdec`.

## Control Flow

There is no executable control flow. The file structure is linear declaration order:

1. Register comment.
2. One or more field `__SHIFT` macros.
3. Matching field `_MASK` macros.
4. Next register comment.

The repeated `SDMA1_QUEUE<N>_*` blocks are data-layout duplication rather than loops. Any effective control flow is external in driver code that chooses when to read, write, mask, or shift these register fields.

## State Model

This chunk does not own mutable C state. It describes hardware state surfaces and control fields that other AMDGPU code may use to manipulate the SDMA1 engine and its queues.

Important represented hardware state includes:

- Engine enablement, interrupt enables, page fault/null/retry signals, preemption, frozen/context-empty indicators, and idle/stall status bits.
- SDMA queue state: ring-buffer enabled status, read/write pointers, doorbell capture, queue status, active queue ID, scheduling IDs, context quantum, queue reset requests, and queue-specific exception/preemption state.
- VM and memory path state: UTCL1 request/page status, XNACK fault/null/timeout details, TLBI/GCR command and credit controls, physical address reporting, memory hole addresses, and relaxed ordering enablement by operation class.
- Reliability and debug state: EDC configuration/counters, FED ECC status, F32 counters/checksums, scratch RAM access, timestamp capture, and public dummy registers.

The macros themselves are compile-time constants. Correctness depends on their bit positions matching GC 11.0.0 hardware documentation and the paired register offset definitions.

## Dependencies and Integration

The chunk depends only on the C preprocessor. There are no included headers in this range and no references to symbols defined by C declarations.

Integration dependencies are implicit:

- Matching register offset definitions are expected elsewhere in the same ASIC register include tree. This `_sh_mask.h` file gives fields, not register addresses.
- Driver code must use these `*_MASK` and `*__SHIFT` values with appropriate 32-bit register access helpers. Multiword address registers such as `*_BASE`, `*_BASE_HI`, `*_ADDR_LO`, and `*_ADDR_HI` require external code to split and align addresses correctly.
- Queue blocks assume a stable per-queue naming scheme. Code generation, hand-written macros, or driver helpers may depend on `QUEUE0` through `QUEUE7` having consistent field names where the hardware exposes them.
- Some names expose hardware concepts used elsewhere, including AQL, VMID, TMZ, XNACK, TLBI, GCR, SR-IOV, RLC, F32, EDC/ECC, doorbells, ring buffers, indirect buffers, and mid-command preemption.

## Risks and Edge Cases

- The chunk boundary cuts through macro groups. `SDMA1_CNTL__TRAP_ENABLE__SHIFT` and `SDMA1_CNTL__SEM_WAIT_INT_ENABLE__SHIFT` are immediately before this chunk, while `SDMA1_UCODE_DATA__VALUE_MASK` is immediately after it. A merged report must not treat the visible partial groups as complete.
- Because this is a generated register mask header, typo-level differences are functional. A single wrong mask, shift, queue index, or field spelling can silently corrupt register programming.
- Queue blocks are highly repetitive. Manual edits risk cross-queue skew, especially if a field exists for queue 0 but not for queues 1-7 or vice versa.
- Reserved masks are present in some registers, such as `SDMA1_CHICKEN_BITS`, `SDMA1_QUEUE_RESET_REQ`, and `SDMA1_CE_CTRL`. Driver code should avoid interpreting reserved bits without hardware-specific guidance.
- Several masks occupy high bits, including `0x80000000L`. Consumers must avoid signed-int assumptions and should use unsigned-width register values where possible.
- Address fields often encode alignment by omitting low bits, for example offsets or addresses shifted by bit 2 or bit 5. External code must preserve those alignment expectations when composing physical addresses or ring/IB pointers.
- Status fields and control fields are mixed in the same chunk. Some macros are intended for write programming, while others are read-only status observations; this header does not encode access direction.

## Unresolved Cross-Chunk References

- The full `SDMA1_CNTL` block begins before line 2575 at lines 2572-2574, where the register comment and the first two shift macros are defined. This chunk contains the rest of the visible `SDMA1_CNTL` shifts and all visible masks.
- The `SDMA1_UCODE_DATA` block continues after line 5130. The visible chunk includes only `SDMA1_UCODE_DATA__VALUE__SHIFT`; the corresponding mask is outside the requested range.
- Earlier chunks likely define preceding SDMA0/SDMA1 public register groups and establish the surrounding include guard and file-level generation context.
- Later chunks likely continue `gc_sdma0_sdma1hypdec` with `SDMA1_BROADCAST_UCODE_ADDR`, `SDMA1_BROADCAST_UCODE_DATA`, `SDMA1_F32_CNTL`, and additional SDMA or graphics register field masks.
- Register address macros are not visible in this chunk and must be resolved from the matching GC 11.0.0 register offset headers when mapping these fields to actual MMIO locations.


### chunk_479ba1bc96f6_0003 lines 5131-7587

# Chunk Research: chunk_479ba1bc96f6_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`
Line range: 5131-7587

## Scope

This chunk is a generated register bitfield mask/shift slice for AMD GC 11.0.0 graphics core registers. It defines preprocessor constants only; there are no C functions, structs, enums, or executable statements.

The requested range starts inside the `gc_sdma0_sdma1hypdec` address block with the final `SDMA1_UCODE_DATA__VALUE_MASK` line, then covers complete blocks for SDMA performance counters, GRBM, CP, PA/GE/WD/IA, SQ, and most of the SHS/SPI texture-front-end transition. It ends inside `TA_CNTL_AUX`, before `TA_CNTL_AUX__ARRAY_ROUND_MODE_MASK` on line 7588 and before the following `TA_CNTL2` register.

Address blocks visible in this range:

- `gc_sdma0_sdma0perfsdec` and `gc_sdma0_sdma1perfsdec`: SDMA performance counter configuration and select registers.
- `gc_sdma0_sdma0perfddec` and `gc_sdma0_sdma1perfddec`: SDMA performance counter result low/high registers.
- `gc_sdma0_sdma0pwrdec` and `gc_sdma0_sdma1pwrdec`: empty address-block markers in this slice.
- `gc_grbmdec`: graphics register bus manager control, busy/status, soft reset, trap, error, scratch, UTCL2 invalidation, fence, and power fields.
- `gc_cpdec`: command processor debug/status/busy/stall counters, queue thresholds/availability, ring read/write pointers, command data, debug data, and privilege violation fields.
- `gc_padec`: primitive assembler / geometry / work distributor / IA UTCL1 / VGT / GE control and status fields.
- `gc_sqdec`: shader queue and shader processor configuration, DSM/error-injection controls, watchpoint controls, indirect indexing/data, and SQ command fields.
- `gc_shsdec`: SX debug plus SPI wave, lifetime, load-balance, GDS credit, export/scoreboard size, active-count, and trap-screen fields.
- `gc_tpdec`: texture data/address control fields through most of `TA_CNTL_AUX`.

## APIs And Data Model

The public API of this chunk is a set of C preprocessor symbols using the generated naming convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a hardware register field.
- `<REGISTER>__<FIELD>_MASK` gives the already-shifted bit mask.

The constants are intended to be paired with register access helpers elsewhere in the AMDGPU driver, such as field packing/extraction macros that combine a value with the `__SHIFT` and `MASK` symbols. Register addresses are not defined here; they are expected to come from the paired GC 11.0.0 offset headers and other generated ASIC register headers.

Major field groups represented here include:

- SDMA1 microcode address/data and F32 thread control bits, including halt, checksum clear, reset, enable, and thread priorities.
- SDMA0/SDMA1 performance counter selection, mode, enable/clear, result selection, trigger, and 64-bit low/high result data fields.
- GRBM idle/busy state, request-pending state, clock/power controls, soft-reset bits, trap matching fields, read/write error reporting, IH credit, UTCL2 invalidation range, invalid-pipe selection, fence ranges, and scratch registers.
- CP CPC/CPF/CPC/MEC status and busy/stall fields, queue and ring status fields, instruction/header dump pointers, ROQ/STQ/MEQ thresholds and availability, command index/data, and privilege violation address reporting.
- PA/GE/WD/IA fields for FIFO depths, latency/QOS, UTCL1 control/status, shader-array configuration, geometry status, primitive config, and pipeline control.
- SQ/SQC/LDS/SP fields for cache configuration, wave priority, FIFO sizes, DSM irritator and error injection, arbitration, interrupt masking, watchpoints, indirect register access, and SQ commands.
- SX/SPI fields for blend/export debug toggles, pixel-shader wave IDs, DSM and EDC counts, per-CU offsets, wave lifetime limits/statuses, load-balance counters, WGP masks, GDS credits, export/scoreboard buffer sizing, CSQ active-wave counts, and trap-screen base/mask/GPR-min registers.
- TD/TA fields for TD busy/scratch state, texture-address credits, sampling/filtering behavior, determinism disables, cubemap clamping, and truncation behavior.

## Control Flow

No control flow is implemented in this chunk. Preprocessor expansion is the only compile-time behavior.

Runtime control flow is created by external code that includes this header and uses these symbols to compose MMIO register writes or decode MMIO register reads. For example, a caller may test a GRBM busy mask during idle polling, program SDMA performance counter select/mode fields before sampling counters, or build SQ/SPI debug commands with the listed command, queue, wave, VMID, and watchpoint fields. Those reads and writes are outside this chunk.

## State And Dependencies

This chunk has no software-owned mutable state. It describes hardware state encoded in GC 11.0.0 MMIO registers.

The constants depend on the generated register specification remaining synchronized across related headers:

- Register address symbols must come from the matching `gc_11_0_0_offset.h`-style generated files.
- Call sites must use the same ASIC generation; these masks should not be mixed with different GC versions unless the register layout is known to be compatible.
- Multiword registers such as SDMA performance counter low/high values and trap-screen low/high base addresses depend on neighboring fields being interpreted together by the caller.
- Repeated register families such as `SDMA0_*`/`SDMA1_*`, `GRBM_STATUS_SE0` through `GRBM_STATUS_SE5`, `SQ_WATCH0` through `SQ_WATCH3`, and `SPI_CSQ_WF_ACTIVE_COUNT_0` through `_3` rely on external code selecting the correct instance.

## Risks

The main risk is generated-data integrity. A wrong mask, shift, register prefix, or instance number can still compile cleanly while causing incorrect hardware programming or misdecoded status. This is especially risky in the repeated SDMA, SE, watchpoint, lifetime-status, and active-count families where many fields differ only by a digit.

Some masks cover high bits, including `0x80000000L`, `0xC0000000L`, and `0xFFFFFFFFL`. Callers should handle these as register-width bit patterns rather than signed arithmetic values, particularly in code paths that cast through narrower integer types.

Several fields control debug, reset, error-injection, trap, clock/power, cache, and determinism behavior. Incorrect writes through these masks could hang queues, disturb wave execution, mask interrupts, trigger soft resets, inject errors, alter texture sampling behavior, or make idle/status polling unreliable.

The chunk boundary itself is a review risk. Line 5131 is the final mask of `SDMA1_UCODE_DATA`, whose register comment and shift definition start before this range. Line 7587 stops before the final mask for `TA_CNTL_AUX__ARRAY_ROUND_MODE`, so parsers or reviewers limited strictly to this chunk will see an incomplete `TA_CNTL_AUX` register definition.

## Unresolved Cross-Chunk References

- The `SDMA1_UCODE_DATA` comment and `VALUE__SHIFT` definition are at lines 5129-5130, immediately before this chunk.
- The `gc_sdma0_sdma1hypdec` address-block marker and earlier `SDMA1_UCODE_ADDR` definitions are outside the requested range.
- `TA_CNTL_AUX__ARRAY_ROUND_MODE_MASK` is on line 7588, immediately after this chunk; `TA_CNTL2` starts at line 7589.
- The include guard, provenance comments, and any generated-file metadata for this header are outside this chunk.
- Register address definitions and call sites that use these masks are in other generated headers and AMDGPU source files, not in this chunk.


### chunk_bec62aa53fbf_0004 lines 7588-9919

# Chunk Research: chunk_bec62aa53fbf_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`
Line range: 7588-9919

## Scope

This chunk is a generated AMD GC 11.0.0 shift/mask header segment. It contains preprocessor constants only: register bitfield `__SHIFT` values and matching `_MASK` values for graphics core hardware registers. There are no C functions, types, includes, branches, loops, or direct MMIO reads/writes in this range.

The visible slice contains 2,195 `#define` lines: 1,102 shift definitions and 1,093 mask definitions. The mismatch is expected from chunk boundaries: the chunk starts with the tail mask for `TA_CNTL_AUX__ARRAY_ROUND_MODE_MASK` and ends inside `GCEA_DSM_CNTL2A` after several shift definitions whose masks continue in the following chunk.

Visible address-block groupings are:

- Tail of texture-addressing control/status fields before the next address-block marker.
- `gc_gdsdec`: GDS status, protection fault, EDC, and DSM/error-injection fields.
- `gc_rbdec`: depth buffer, render backend, graphics backend, color buffer, DCC, cache, FIFO, watermark, arbitration, and clock-gating fields.
- `gc_gceadec`: GCEA DRAM/IO client-to-group mapping, virtual-channel mapping, lazy request accumulation, CAM depth/reorder controls, priority, urgency, masking, quantization, SDP credits/reserves, and throttling.
- `gc_gceadec2`: GCEA misc arbitration, latency sampling, MAM controls, EDC counters, and DSM/error-injection controls.

## APIs and Definitions

The exported API surface is the macro namespace consumed by AMDGPU code and generated register-access helpers:

- `REGISTER__FIELD__SHIFT` defines the least-significant bit position of a field.
- `REGISTER__FIELD_MASK` defines the bit mask for the field in the register value.
- Register comments such as `//DB_DEBUG4` and address-block comments such as `// addressBlock: gc_rbdec` are generated grouping metadata, not C-visible symbols.

Major visible macro families:

- `TA_CNTL2`, `TA_STATUS`, and `TA_SCRATCH` expose texture-addressing point-sampling, coordinate truncation, FIFO empty/busy status, and scratch fields. `TA_CNTL_AUX` is only represented by the final `ARRAY_ROUND_MODE_MASK` from a prior register block.
- `GDS_*` fields cover global data share configuration/status, protection-fault attribution, VM protection faults, EDC counters, order-allocator DED/SED indicators, and DSM single-write/error-injection controls for GDS memories, queues, PHY RAMs, and pipe memories.
- `DB_*` fields cover depth-buffer debug controls, fast depth/stencil behavior, compression and decompression toggles, tile/cache/FIFO depths, stutter thresholds and timeouts, credit limits, watermarks, subtile sample positions, last-of-burst behavior, clock-control overrides, and exception/panic handling.
- `CC_RB_*`, `GB_*`, and `CB_*` fields cover render backend redundancy/disable/daisy-chain state, graphics backend address configuration and backend mapping, color-buffer hardware controls, DCC configuration, cache eviction points, SRAM clock gating, and color-buffer memory-arbiter read/write policy.
- `GCEA_DRAM_*` and `GCEA_IO_*` fields define client ID to group maps, group to virtual-channel maps, request accumulation/lazy behavior, CAM depth/reorder limits, priority aging/fixed/queuing/urgency coefficients, urgency masking per client ID, and quantization thresholds.
- `GCEA_SDP_*` fields define final SDP arbitration limits, read-only virtual-channel flags, error/halt behavior, DRAM/GMI throttles, IO priorities, tag/response/request credits, and VC credit reserves.
- `GCEA_MISC`, `GCEA_LATENCY_SAMPLING`, `GCEA_MAM_CTRL*`, `GCEA_EDC_CNT*`, and `GCEA_DSM_CNTL*` fields define relative arbitration priority, early write-return policy, link-manager thresholds, latency sampler filters, MAM/ARAM/DBIT flush-tracker behavior, EDC SEC/DED/SED counters, and DSM/error-injection settings for DRAM/GMI/IO command/data/page memories.

Empty or marker-only comments are also visible: `CB_DCC_CONFIG2`, `GCEA_DSM_CNTLB`, and the start/end address-block comments contain no field macros in this chunk.

## Control Flow

There is no executable control flow. Driver code elsewhere selects these macros at compile time when constructing register values, extracting hardware status, or applying golden-register programming.

The only ordering visible here is generated register layout order. Within most register comments, all `__SHIFT` macros appear first and the corresponding `_MASK` macros follow. Consumers should not infer runtime sequencing from that order; synchronization, read/modify/write policy, and reset ordering are implemented outside this header.

## State

This chunk models hardware register state as static bitfield metadata:

- Each `__SHIFT` value is a bit offset, usually expressed as a hexadecimal literal from `0x0` through `0x1f`.
- Each `_MASK` value is a 32-bit field mask with an `L` suffix, including full-register masks such as scratch/spare/unused masks and packed multi-field masks.
- Many registers pack repeated small fields across all 32 bits. Examples include client-ID group maps using two bits per CID, urgency masks using one bit per CID, threshold registers using byte-wide group fields, and EDC counters using two-bit count fields.
- Several field names intentionally expose reserved or spare regions (`UNUSED`, `SPARE`, `RESERVED_FIELD`). These still reserve bit positions in the ABI between generated headers and hardware documentation.
- Mutable state is not stored in software here. The represented state lives in GC hardware registers read or written through offset macros from sibling generated headers.

## Dependencies

This header depends on the generated AMD register-header contract:

- Offset symbols for these same registers live in sibling GC 11.0.0 offset headers; this file supplies field positions and masks only.
- AMDGPU register helper macros elsewhere must combine the correct ASIC-specific offset macro with the matching shift/mask macro. A mask from this file used with a different ASIC generation can compile but target incompatible bit positions.
- Higher-level driver tables, including golden settings and fault/status reporting code, depend on stable macro names such as `GDS_PROTECTION_FAULT`, `CB_HW_CONTROL_*`, `DB_DEBUG*`, and `GCEA_*`.
- Field meanings such as EDC SEC/DED/SED, DSM error injection, MAM flushing, RMI credits, cache eviction points, and virtual-channel priorities depend on hardware documentation and adjacent generated register-address files; this chunk does not define valid values, reset defaults, access permissions, or side effects.

## Risks

- Manual edits are high risk because these constants mirror generated hardware register definitions. A wrong shift or mask can silently corrupt unrelated register bits while still compiling cleanly.
- The chunk begins mid-register: `TA_CNTL_AUX__ARRAY_ROUND_MODE_MASK` appears without its matching shift and without the rest of `TA_CNTL_AUX` in this range.
- The chunk ends mid-register: `GCEA_DSM_CNTL2A` includes only the first ten shift definitions in this range; its remaining shifts and masks continue after line 9919.
- Several marker comments have no field definitions in this slice (`CB_DCC_CONFIG2`, `GCEA_DSM_CNTLB`). A merge pass should preserve them as generator/block-boundary signals, not treat them as missing code.
- Repeated register families are easy to misread. DRAM vs IO, RD vs WR, `MAP0` vs `MAP1`, `CNTL` vs `CNTLA`, and `CNTL2` vs `CNTL2A` names encode different hardware paths despite near-identical field layouts.
- Some generated field names include double `MASK` wording, for example urgency-mask fields whose macro names end in `_MASK_MASK`. This is part of the generated naming contract and should not be mechanically simplified.
- Test/error-injection controls (`DSM`, `EDC`, protection-fault, and halt/error bits) may have hardware side effects when written by consumers. This header does not encode which fields are read-only, write-one-to-clear, privileged, or unsafe outside diagnostics.

## Unresolved Cross-Chunk References

- Prior chunk: full `TA_CNTL_AUX` definition, including `ARRAY_ROUND_MODE__SHIFT` and the earlier masks for texture addressing controls before line 7588.
- Prior chunk or generated block metadata: any address-block context immediately before `TA_CNTL2`; this chunk starts before the `gc_gdsdec` marker.
- Following chunk: completion of `GCEA_DSM_CNTL2A`, including the missing fields after `IOWR_DATAMEM_SELECT_INJECT_DELAY__SHIFT` and the matching masks.
- Following chunk: `GCEA_GL2C_XBR_CREDITS` begins immediately after `GCEA_DSM_CNTL2A` and belongs to the same broader generated GCEA region.
- External generated headers: the corresponding GC 11.0.0 offset/header files are required to map these field definitions to actual MMIO register addresses.


### chunk_889764de086f_0005 lines 9920-12292

# Chunk Research: chunk_889764de086f_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`
Line range: 9920-12292

## Scope

This chunk is a middle slice of the generated AMD GC 11.0.0 shift/mask register header. It defines C preprocessor constants for hardware register bitfield shifts and masks. It has no functions, structs, enums, executable statements, include directives, or include-guard boundary in the requested range.

The requested range starts inside `GCEA_DSM_CNTL2A`: earlier shift definitions for that register are outside the chunk, while the tail shifts and all visible masks are present. It then covers complete register groups through `GCVM_INVALIDATE_ENG9_REQ`, ending just before `GCVM_INVALIDATE_ENG10_REQ`. The visible range contains 2,176 `#define` lines: 1,083 `__SHIFT` constants and 1,093 `_MASK` constants. The mask/shift imbalance is expected because the range starts mid-register.

Visible address-block comments identify generated groups for `gc_gceadec3`, `gc_spipdec2`, `gc_rmi_rmidec`, `gc_pmmdec`, `gc_utcl1dec`, `gc_gcvmsharedpfdec`, `gc_gcvml2pfdec`, `gc_gcvmsharedvcdec`, and `gc_gcvml2vcdec`. The first visible lines continue a preceding GCEA address-decoder block without a fresh address-block marker.

## APIs And Data Defined

The API surface is macro-only. Each bitfield is exposed as constants named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Driver code normally uses these with register helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, and raw mask composition to construct or decode MMIO register values.

Major visible register families:

- `GCEA_*`: address-decoder and GL2C/XBR controls including `GCEA_DSM_CNTL2A`, an empty/comment-only `GCEA_DSM_CNTL2B` marker, `GCEA_GL2C_XBR_CREDITS`, `GCEA_GL2C_XBR_MAXBURST`, `GCEA_PROBE_CNTL`, `GCEA_PROBE_MAP`, `GCEA_ERR_STATUS`, `GCEA_MISC2`, `GCEA_RRET_MEM_RESERVE`, `GCEA_EDC_CNT3`, and `GCEA_SDP_ENABLE`. These define error-injection bits, crossbar credit limits, burst sizing, probe routing, error/fatal interrupt status, request blocking, return-memory reservation, EDC counters, and SDP enablement.
- `gc_spipdec2` `SPI_*`: `SPI_PQEV_CTRL` and `SPI_EXP_THROTTLE_CTRL` expose queue/event and export-throttle controls, including pipe selection and WIF threshold fields.
- `gc_rmi_rmidec` `RMI_*` and `CC_RMI_REDUNDANCY`: RMI general controls/status, subblock status, xbar config, probe pop logic, UTC/XNACK controls, demux behavior, UTCL1 controls/status, formatter controls, scoreboard control/status, xbar arbiter settings, clock controls, RB/GLX CID map, spare registers, and redundancy fields.
- `gc_pmmdec` and `GCR_*`: GCR PIO control/data fields plus PMM control and status masks for mode, disable, command, status, clock, reset, target disable, and spare/status fields.
- `gc_utcl1dec` `UTCL1_*`: L1 translation/cache control, address logging, retry/fault/cache-disable style fields, and visible UTCL1 status fields.
- `gc_gcvmsharedpfdec` `GCMC_*` and `GCUTCL2_*`: top-of-DRAM and aperture address fields, framebuffer offset, system aperture defaults, steering, memory power, cacheable DRAM ranges, local system-memory and local framebuffer ranges, aperture control, UTCL2 clock/busy controls, no-allocate framebuffer controls, harvest bypass groups, and group return fault status.
- `gc_gcvml2pfdec` `GCVM_L2_*`, `GCUTC_*`, and `GCVML2_*`: L2 VM control/status, dummy page fault controls and addresses, invalidation control, protection-fault controls/status/addresses/defaults, identity aperture and physical offset fields, context/control extensions, MM group route classes, reserved CID controls, cache parity controls, clock controls, GCR control, walker throttles, PTE cache dump controls, GPUVA/VMID translation-assist request/response fields, bank select masks, and credit-safety registers.
- `gc_gcvmsharedvcdec` `GCMC_VM_*`: framebuffer location, AGP range/base, system aperture low/high, and L1 TLB control fields for the shared virtual-context decode block.
- `gc_gcvml2vcdec` `GCVM_CONTEXT*`, `GCVM_CONTEXTS_DISABLE`, and `GCVM_INVALIDATE_*`: per-VM context controls for contexts 0 through 15, context-disable masks, invalidate-engine semaphores for engines 0 through 17, and invalidate request fields for engines 0 through 9.

## Control Flow

There is no runtime control flow in this chunk. The constants participate in runtime behavior only after inclusion by C sources that read, write, or update GPU registers.

Typical consumer flow is:

1. A GC 11 source includes `gc/gc_11_0_0_offset.h` and this `gc/gc_11_0_0_sh_mask.h`.
2. The consumer selects a register address from the offset header, often through SOC15 register macros.
3. A helper macro uses token-pasted `__SHIFT` and `_MASK` constants from this header to insert or extract a field.
4. The composed value is written to hardware or decoded from a hardware read.

Important repeated control patterns visible in the data include the 16 `GCVM_CONTEXTn_CNTL` register shapes and the `GCVM_INVALIDATE_ENGn_SEM`/`GCVM_INVALIDATE_ENGn_REQ` engine series. Consumer loops often depend on the matching offset header to provide register spacing while this header provides the identical field layout for each instance.

## State And Data Effects

The chunk itself is immutable compile-time data and performs no reads or writes. Consumers use these constants to affect GPU hardware state in address decoding, GL2/XBR arbitration, probe routing, RMI routing/status, PMM/GCR control, UTCL1 and UTCL2 translation behavior, GCVM L2 cache/page-walk behavior, VM context fault policy, and TLB/cache invalidation.

Several fields define diagnostic interpretation rather than programming policy. Examples include `GCEA_ERR_STATUS`, `GCEA_EDC_CNT3`, `RMI_GENERAL_STATUS`, `RMI_SUBBLOCK_STATUS*`, `RMI_SCOREBOARD_STATUS*`, `PMM_STATUS`, `UTCL1_STATUS`, `GCVM_L2_STATUS`, `GCVM_L2_PROTECTION_FAULT_STATUS`, `GCUTCL2_GROUP_RET_FAULT_STATUS`, PTE cache dump read fields, and GPUVA/VMID translation-assist response fields.

Fault and invalidation state is prominent in this chunk. `GCVM_CONTEXT0_CNTL` through `GCVM_CONTEXT15_CNTL` expose enable/disable and interrupt/fault behavior for VM contexts, while `GCVM_INVALIDATE_ENG0_REQ` through `GCVM_INVALIDATE_ENG9_REQ` expose per-VMID invalidation request bits, flush type, L2 PTE/PDE invalidation, L1 PTE invalidation, protection-fault-status clearing, logging, and 4K-only invalidation.

## Dependencies

- The matching register-offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_offset.h`; this chunk supplies field positions, not MMIO addresses.
- Related reset/default data lives in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_default.h`.
- Direct GC 11 include users visible in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v3_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v6_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mes_v11_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/imu_v11_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/soc21.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_display.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v11.c`, `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_v11.c`, `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v11.c`, and `sources/linux/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_plane.c`.
- The macro naming contract depends on register helper definitions outside this chunk. Token-pasting consumers require exact register names, field names, and suffix spelling.
- Adjacent generated GC headers for other ASIC versions share the convention but not necessarily the same values. Similar names in `gc_10_*`, `gc_11_0_3`, or `gc_12_*` headers are not interchangeable without checking the corresponding ASIC generation.

## Risks And Invariants

- Numeric values are hardware ABI data. A wrong shift or mask can silently program the wrong hardware bits while the C code still compiles.
- Each field's `__SHIFT` and `_MASK` must describe the same contiguous bit range. Validation for this chunk must account for the missing early `GCEA_DSM_CNTL2A` shifts before line 9920.
- Macro names are part of the driver API. Renaming or normalizing generated names can break token-pasting helpers and direct mask references.
- Repeated register shapes are intentional. `GCVM_CONTEXT0_CNTL` through `GCVM_CONTEXT15_CNTL`, invalidate-engine semaphores, and invalidate-engine request registers should remain synchronized unless the hardware specification says otherwise.
- Fault, parity, EDC, invalidation, page-walk, cache, VMID, and protection fields are high-risk. Incorrect definitions can cause stale translations, missed protection faults, spurious interrupts, GPU hangs, bad fault addresses, or misleading diagnostics.
- Reserved, spare, and placeholder fields are still generated API. Their semantics cannot be inferred from this header alone and should not be reused without hardware documentation or generator metadata.
- Some generated names naturally end in doubled suffixes such as `_MASK_MASK` when the logical field name includes `MASK`. That pattern should be treated as deliberate generated output.
- The comment-only `//GCEA_DSM_CNTL2B` marker has no visible field macros in this range. Consumers should not infer absence or presence of hardware solely from the comment without the matching offset/default headers.

## Unresolved Cross-Chunk References

- Lines before 9920 contain the beginning of `GCEA_DSM_CNTL2A`, including the early shift definitions for DRAMRD, DRAMWR, IORD, IOWR, and related page/command/data memory error-injection fields.
- Line 12293 starts `GCVM_INVALIDATE_ENG10_REQ`; later chunks continue the invalidate request series beyond engine 9.
- The actual register offsets, base indices, instance spacing, and reset defaults are in sibling generated headers, not in this chunk.
- Field value enumerations are not present here. Meanings for values such as flush type, page-table depth, cache policy, aperture mode, arbiter mode, throttle mode, VM fault action, and RMI/UTCL1 status encodings require consuming driver code or hardware documentation.
- The generator source for this header is not present in the chunk, so reserved ranges, undocumented gaps, and ASIC-specific differences cannot be independently justified from the visible lines alone.


### chunk_cc801b25565e_0006 lines 12293-14940

# Chunk Research: chunk_cc801b25565e_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`
Line range: 12293-14940

## Scope

This chunk is a generated-style slice of the AMD GC 11.0.0 register shift/mask header. It defines C preprocessor constants only: each hardware register field is exposed as a `__SHIFT` macro and a positioned `_MASK` macro. There are no functions, structs, enums, executable statements, mutable objects, includes, or conditionals in this range.

The requested range contains 2,070 `#define` lines: 1,035 shift macros and 1,035 mask macros. It starts at a complete `GCVM_INVALIDATE_ENG10_REQ` block and ends at a complete `SH_RESERVED_REG1` block, immediately before the next address block (`gc_cppdec`) begins.

## APIs And Data Defined

The exported API surface is the generated macro naming convention:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for a field in a 32-bit register value.
- `<REGISTER>__<FIELD>_MASK`: already-positioned bit mask for the same field.

Major register families visible in this chunk:

- `GCVM_INVALIDATE_ENG10_REQ` through `GCVM_INVALIDATE_ENG17_REQ`: per-engine VM invalidate request fields for per-VMID invalidation, flush type, L2 PTE/PDE invalidation, L1 PTE invalidation, protection-fault address status clearing, request logging, and 4K-only invalidation.
- `GCVM_INVALIDATE_ENG0_ACK` through `GCVM_INVALIDATE_ENG17_ACK`: per-engine invalidate acknowledgement and semaphore fields.
- `GCVM_INVALIDATE_ENG0_ADDR_RANGE_*` through `GCVM_INVALIDATE_ENG17_ADDR_RANGE_*`: low/high logical page address range fields used with invalidation requests.
- `GCVM_CONTEXT0` through `GCVM_CONTEXT15` page table base, start, and end address fields, split into `LO32` and `HI32` registers.
- `GCVM_L2_PER_PFVF_PTE_CACHE_FRAGMENT_SIZES` and per-context variants `GCVM_L2_CONTEXT0` through `GCVM_L2_CONTEXT15`: small-page/big-page PTE cache fragment sizing and bank selection.
- `GCVML2_*`, `GCMC_VM_L2_*`, and `GCUTCL2_*` performance counter registers: counter low/high readbacks, select registers, compare modes/values, per-counter config, result controls, enable/clear, trigger, and stop-on-saturate fields.
- `GCMC_VM_FB_SIZE_OFFSET_VF0` through `VF15`: virtual-function frame-buffer size and offset fields for SR-IOV-style partitioning.
- `GCUTCL2_TRANSLATION_BYPASS_BY_VMID`, `GCUTC_GPUVA_VMID_TRANSLATION_ASSIST_CNTL`, and `GCUTC_TRANSLATION_FAULT_CNTL0/1`: translation bypass/GPA-mode VMID masks, translation assist enable, and default physical page attributes for translation faults.
- `GCMC_VM_MARC_*`: 16 repeated MARC base, relocation, length, and PF/VF mapping register groups. Low registers generally carry page-aligned low address fields; relocation low registers also include enable and readonly bits.
- `SPI_SHADER_*_PS`, `SPI_SHADER_*_GS`, `SPI_SHADER_*_HS`, and LS/ES paired program-address blocks: shader program address, checksum, resource, user-data, request-control, user-accumulator, meshlet, and merged-stage fields for pixel, geometry, and hull/local shader paths.
- `COMPUTE_*`: compute dispatch initiation, dispatch dimensions and starts, thread counts, statistics/perf enable, program and packet/scratch addresses, program resources, VMID, resource limits, CU destination/static-thread controls for SE0-SE7, restart coordinates, tracing, dispatch IDs, request control, relaunch/restore fields, user data, and dispatch tunnel/end placeholders.
- `SH_RESERVED_REG0` and `SH_RESERVED_REG1`: full-width reserved shader register data fields.

Address-block comments divide the slice into VM/L2-related definitions, performance counter blocks (`gc_gcvml2perfddec`, `gc_gcvml2prdec`, `gc_gcvml2perfsdec`, `gc_gcvml2pldec`), shared hypervisor/PSP-facing VM blocks, and the shader block (`gc_shdec`).

## Control Flow

There is no runtime control flow in this chunk. The only ordering is the hardware-register database order:

1. Complete GCVM invalidation request/ack/range definitions.
2. Define per-context VM page table address and L2 PTE-cache fragment controls.
3. Define GCVM/GCMC/GCUTCL2 performance counter readout, selection, compare, config, and result-control fields.
4. Define per-VF frame-buffer layout, translation-bypass/assist/fault-default controls, and MARC base/relocation/length/PF-VF mapping fields.
5. Define shader-stage and compute-dispatch field layouts.

Actual sequencing for VM invalidation, page-table programming, perf-counter collection, shader program setup, compute dispatch, polling, interrupts, and locking lives in consumer AMDGPU code. This header only supplies constants used to compose and decode register values.

## State And Data Effects

The chunk has no direct state effects. It performs no hardware access, allocation, synchronization, or mutation.

The constants indirectly represent hardware state domains:

- VM invalidate state: per-engine request bits, acknowledgement bits, semaphores, and address ranges.
- VM context state: per-VMID/context page-table base/start/end and PTE-cache fragment configuration.
- Virtualization and address remap state: VF frame-buffer sizes/offsets, translation bypass/GPA VMID selection, MARC enable/readonly/relocation/length/mapping fields, and default translation-fault physical page attributes.
- Performance monitoring state: counter selection, modes, compare values, high/low readback, global result controls, enables, clears, triggers, and saturation behavior.
- Shader and compute state: program addresses, program resource descriptors, register counts, LDS/scratch/user SGPR controls, exception/trap/image flags, CU enable masks, dispatch geometry, VMID, resource limits, restart/relaunch metadata, and user-data payload registers.

Because these are generated bitfield constants, the behavioral impact is entirely downstream: a wrong shift/mask here can silently corrupt a read/modify/write operation against GC 11.0.0 hardware.

## Dependencies

- The paired offset header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_offset.h` is required to map these field definitions to MMIO register addresses.
- AMDGPU register helpers and generated register-list macros consume the symbols here for field packing/unpacking; this chunk does not show those consumers.
- The definitions are derived from AMD's hardware register database. Local inspection can verify structural consistency, but not the silicon truth of the field assignments.
- The VM, PSP/hypervisor, shader, compute, and performance-counter driver code outside this header provides access semantics such as read-only, write-one-to-clear, shadowed updates, required delays, and polling rules.
- Adjacent chunks of this same header define repeated families that begin before this range and continue after it, so whole-file analysis is needed for complete generated-block coverage.

## Risks And Invariants

- Shift/mask pairs must stay synchronized. The chunk is balanced, but any mismatch would produce wrong field packing while still compiling cleanly.
- Several repeated blocks differ only by engine, VM context, VF, MARC slot, shader stage, or shader engine number. Instance-number copy errors are plausible and hard to detect visually.
- Full-width masks (`0xFFFFFFFFL`) and high-bit masks (`0x80000000L`, `0xFFFF0000L`, etc.) require unsigned-width-safe use in consumers to avoid sign-extension or truncation issues.
- Page-address fields are split across low/high registers and often omit low alignment bits, for example MARC low fields start at bit 12 and GCVM invalidate low ranges carry `S_BIT` plus `LOGI_PAGE_ADDR_RANGE_LO31`. Consumers must preserve the documented address granularity.
- VM invalidation fields interact with hardware ordering. This header exposes request, acknowledgement, semaphore, and range fields but does not encode when software must flush, poll, or wait before reusing page-table state.
- Translation-bypass, GPA-mode, default fault-page, VF frame-buffer, and MARC mapping fields are security-sensitive virtualization controls. Incorrect field composition can expose memory, bypass translation unexpectedly, or misroute PF/VF access.
- Perf-counter control fields include clear, enable, trigger, compare, and saturation behavior. The header does not distinguish pulse-style control bits from persistent config bits.
- Shader resource fields encode ABI-sensitive program properties such as SGPR/VGPR counts, LDS size, scratch enable, exception enable, trap presence, WGP mode, FP mode, and user-SGPR counts. Incorrect packing can break shader launch or fault isolation.
- Reserved fields are still part of the generated interface. Consumers should avoid assigning meaning beyond the generated names and hardware documentation.

## Unresolved Cross-Chunk References

- `GCVM_INVALIDATE_ENG0_REQ` through `GCVM_INVALIDATE_ENG9_REQ` are immediately before this chunk; this range starts with engine 10 request definitions but later includes ACK/range definitions for engines 0-17.
- File-level include guards, license text, and earlier GCVM/L2 register families are outside the requested range.
- The next address block, `gc_cppdec`, begins after line 14940 with CP/CPC graphics-command-processor fields; it is not part of this report.
- Runtime users of these macros are not visible here. Correct programming order for VM invalidation, page-table updates, virtualization setup, performance counters, shader stage setup, and compute dispatch must be recovered from AMDGPU GC/GFX/HSA/KFD consumer code and hardware documentation.
- Offset-to-field alignment against `gc_11_0_0_offset.h` is unresolved in this chunk-only view.


### chunk_90bda7d49aac_0007 lines 14941-17385

# Chunk Research: chunk_90bda7d49aac_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`
Line range: 14941-17385

## Scope And Purpose

This chunk is a generated AMD GPU register field-mask header segment. It contains preprocessor constants only: each register field is exposed as a `*_SHIFT` constant and a matching `*_MASK` constant. There are no functions, structs, enums, inline helpers, or runtime branches in this range.

The chunk spans the end or middle of the `gc_cppdec` address block, all of a small `gc_spipdec` address block, and the beginning of `gc_cpphqddec`. It describes command processor, graphics/compute queue, interrupt, fault, debug, doorbell, DMA-watch, SDMA, SPI arbitration, and HQD/PQ state fields for GFX 11.0.0.

## API Surface

The public API is the macro namespace consumed by AMDGPU register access code. Callers combine these constants with register addresses from sibling headers and with bitfield helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, `FIELD_PREP`, or local AMDGPU equivalents.

Major macro groups in this chunk:

- `CP_CU_MASK_*`, `CP_EOPQ_WAIT_TIME`, `CP_CPC_MGCG_SYNC_CNTL`: CU-mask address/control and command-processor timing/clock-gating sync fields.
- `CPC_INT_*`, `CP_INT_*`, `CP_INT_*_RING*`, `CP_ME*_PIPE*_INT_*`: interrupt info, interrupt enable, and interrupt status bit definitions for graphics rings and compute pipes.
- `CP_GFX_ERROR`, `CPG_UTCL1_*`, `CPC_UTCL1_*`, `CPF_UTCL1_*`, `CP_HPD_UTCL1_*`: UTCL1 fault/error/status fields for command processor front-end blocks and HPD/HQD decode.
- `CP_RB*`, `CP_RING*`, `CP_PROCESS_QUANTUM`, `CP_RB_DOORBELL_*`: ring-buffer base, control, pointer, VMID, priority, quantum, doorbell range, clear, and status fields.
- `CP_ME*_PIPE_PRIORITY*`, `CP_MEC*_PRGRM_CNTR_START`, `CP_*_INTR_ROUTINE_START`: micro-engine pipe priority counters and microcode program/intr routine start fields.
- `CP_MEC*_F32_INTERRUPT`, `CP_MEC*_F32_INT_DIS`, `CP_ME_F32_INTERRUPT`, `CP_PFP_F32_INTERRUPT`: firmware interrupt and interrupt-disable status bits.
- `CP_PWR_CNTL`, `CP_ECC_FIRSTOCCURRENCE*`, `GB_EDC_MODE`, `CC_GC_EDC_CONFIG`: power-clock halt, ECC/EDC reporting, and error-protection control fields.
- `CP_DEBUG`, `CP_CPC_DEBUG`, `CP_PQ_WPTR_POLL_CNTL*`: debug bus, clock-gating override, packet/filter disables, and PQ write-pointer polling controls.
- `CPC_SUSPEND_*`, `CP_SUSPEND_*`, `CP_VMID_*`, `CP_CONTEXT_CNTL`: context, suspend/resume, preempt, and VMID reset/status fields.
- `CPC_DDID_*`, `CP_DDID_*`, `CP_GFX_DDID_*`: DDID base/control and graphics DDID queue counter fields.
- `CP_GFX_HPD_*`, `CP_GFX_MQD_*`, `CP_GFX_HQD_*`, `CP_HQD_*`: graphics and compute queue descriptor state, queue-manager controls, ring pointers, MQD base, PQ base/pointers, persistent state, and doorbell controls.
- `CP_DMA_WATCH[0-3]_*`, `CP_DMA_WATCH_STAT*`: four DMA watchpoint slots and the reporting status fields.
- `CP_CPC_BUSY_HYSTERESIS`, `CP_CPF_BUSY_HYSTERESIS*`, `CP_CPG_BUSY_HYSTERESIS*`, `CP_SOFT_RESET_CNTL`, `CP_SD_CNTL`: busy hysteresis counters, soft-reset bits, and shader-doorbell/system-dispatch enables.
- `CPG_RCIU_CAM_*`, `CP_GPU_TIMESTAMP_OFFSET_*`, `CP_SDMA_DMA_DONE`, `CP_PFP_SDMA_CS`, `CP_ME_SDMA_CS`, `CPF_GCR_CNTL`: CAM programming, timestamp offset, SDMA handshaking, and GCR command fields.
- `SPI_ARB_*`, `SPI_WCL_PIPE_PERCENT_*`, `SPI_USER_ACCUM_VMID_CNTL`, `SPI_GDBG_PER_VMID_CNTL`, `SPI_COMPUTE_*`: SPI arbitration cycles/priority, workload pipe percentage controls, per-VMID debug controls, compute queue reset, and wavefront context-save bits.

## Control Flow

There is no executable control flow. The only ordering is declaration order, grouped by `// addressBlock:` and per-register comments. Build-time inclusion exposes the macros to any translation unit including this header directly or indirectly.

Runtime control flow exists in consumers: driver code will read or write registers, mask values with `*_MASK`, shift values by `*_SHIFT`, and rely on the mask/shift pair matching the hardware register layout. This chunk therefore acts as a data contract between generated ASIC register metadata and C code that programs GFX11 command processor and SPI registers.

## State Represented

The macros describe hardware state fields, not C state. Important state categories visible here include:

- Queue and ring state: RB/HQD base addresses, read/write pointers, buffer size, VMID, active/mapped bits, queue priority, quantum, dequeue request, queue-manager control, and PQ/PQ doorbell fields.
- Interrupt state: ring-level and pipe-level enable/status fields, firmware interrupt summaries, ECC/error bits, generic interrupts, timestamp interrupts, opcode/reserved-bit errors, and privileged access violations.
- Fault and memory-translation state: UTCL1 control/status/error fields, retry/fault/PRT detection, address high bits, VMID/type fields, and DMA watchpoint matching/reporting fields.
- Power/debug/reset state: clock halt bits per ME/pipe, debug bus selection and gating overrides, busy hysteresis counters, SDMA/doorbell clear state, soft reset selectors, and SD control enables.
- SPI state: arbitration schedule, weighted pipe percentages for graphics/HP3D/CS pipes, per-VMID debug/trap/exception settings, compute queue reset, and wavefront context save busy/interrupt bits.

## Dependencies And Integration

This chunk depends on the surrounding header for include guards, generated-file provenance, and any earlier/later register-mask macros. It does not include other headers itself in this range.

Consumers depend on exact macro spelling. The pattern is `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`; generated AMDGPU code commonly uses these names mechanically. The long integer suffix `L` appears on most masks, so consumers should treat these as integer constants suitable for 32-bit register values while allowing normal C integer promotion.

This file is paired conceptually with GFX 11.0.0 register offset/address headers under the same `asic_reg/gc` tree. The masks here are not useful alone; callers need the corresponding register addresses and register accessors.

## Risks And Edge Cases

- A wrong mask or shift silently corrupts hardware programming. There is no type checking, range checking, or runtime validation in this header.
- Many groups are repeated with near-identical fields across rings, pipes, and ME instances. Manual edits are high risk because copy/paste mistakes can affect only one pipe or one ring variant.
- Some field names include legacy or hardware-specific spelling such as `OVERIDE`, `CNTX`, `PRGRM`, `BUFSZ`, and `OBSOLETE`. Renaming them for style would break generated-name consumers.
- Address fields often start at bit 2, 3, 7, or 12 and reserve low bits for alignment. Consumers must not pass byte addresses without applying the documented mask/shift behavior expected by the register programming path.
- Several masks use high bits such as `0x80000000L`; signedness-sensitive code should avoid storing these masks in signed narrow integer types.
- Reserved fields (`RSVD`, `RSVD1`, `RSVD2`, `OBSOLETE`) are still exposed. Consumer writes must preserve reserved bits according to hardware programming requirements, which are not documented in this chunk.
- The chunk ends in the middle of `CP_HQD_PQ_CONTROL`: line 17385 defines `WPTR_CARRY_MASK`, while the remaining masks for fields declared at lines 17369-17383 are outside this chunk.

## Unresolved Cross-Chunk References

- File-level include guards, license, generated metadata, and any shared comments are outside this range.
- `gc_cppdec` starts before line 14941, so earlier command processor mask groups and possibly the start of related register families are in previous chunks.
- `CP_DEBUG` appears after `GB_EDC_MODE` without a nearby `//CP_DEBUG` comment in this visible range; its register comment may be in an earlier line or omitted by generation.
- The `gc_cpphqddec` block begins at line 17244 and continues past line 17385. The rest of `CP_HQD_PQ_CONTROL` and subsequent HQD/PQ/IQ/EOP fields must be researched in the next chunk.
- Any semantic meaning of enumerated field values, reset values, access modes, and register addresses is outside this mask header chunk and must come from generated offset headers, hardware specs, or driver call sites.


### chunk_6006dc464e75_0008 lines 17386-19881

# Chunk Research: chunk_6006dc464e75_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`
Line range: 17386-19881

## Scope

This chunk is a middle slice of the generated GC 11.0.0 register shift/mask header. It is data-only C preprocessor content: there are no structs, enums, functions, inline helpers, executable statements, or include-guard boundaries in this range.

The range starts inside the `CP_HQD_PQ_CONTROL` register definition, after earlier `*_SHIFT` lines and the first two masks were already emitted in the previous chunk. It then covers compute queue descriptor fields, TCP watchpoint fields, GDS/GWS/OA fields, GUS arbitration/QoS fields, and the start of the GFX/DB/PA/CB graphics register fields. The range ends inside `PA_SC_VPORT_SCISSOR_9_BR`, after only `BR_X__SHIFT`; the remaining `BR_Y__SHIFT`, `BR_X_MASK`, and `BR_Y_MASK` are outside this chunk.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `*_SHIFT` constants give the bit position for a register field. `*_MASK` constants give the already-shifted bit mask, usually as a 32-bit hex literal with an `L` suffix.
- The chunk contains 2,158 visible `#define` directives. One register, `PA_SC_VPORT_SCISSOR_9_BR`, is only partially visible because the requested line range stops after its first shift macro.
- These macros are consumed by token-pasting helpers such as `REG_FIELD_SHIFT(reg, field)`, `REG_FIELD_MASK(reg, field)`, `REG_SET_FIELD(...)`, and `REG_GET_FIELD(...)`, where callers pass the register and field names rather than spelling these macros directly.

Major visible register families include:

- CP/HQD queue and MQD fields: `CP_HQD_PQ_CONTROL` continuation masks, IB/IQ control and pointers, dequeue request/status, DMA/AQL/EOP offload, semaphore/message fields, atomic preop values, HQ scheduler/status/control, `CP_MQD_CONTROL`, EOP base/control/pointers/events, context-save and suspend offsets, GDS resource state, HQD error bits, AQL control, PQ write pointers, and DDID counters.
- `gc_tcpdec` watchpoint fields: `TCP_WATCH0` through `TCP_WATCH3` high/low address registers and watchpoint control masks for valid, read/write, atomic, VMID, mask, and address-type fields.
- `gc_gdspdec` fields: `GDS_VMID0-15_BASE`, `GDS_VMID0-15_SIZE`, `GDS_GWS_VMID0-15`, `GDS_OA_VMID0-15`, `GDS_GWS_RESET0`, `GDS_GWS_RESET1`, `GDS_GWS_RESOURCE_RESET`, OA reset masks, CS/GFX context-switch status and counters, PS/GS counters, and `GDS_MEMORY_CLEAN`.
- `gc_gusdec` fields: IO and DRAM combine flush controls, read/write priority aging, coefficients, queueing, fixed priority, urgency, quantum tables, group burst, SDP arbitration, VC priority, credits, tag/VCC/VCD reserves, request control, misc controls, latency sampling, error status, `GUS_MISC2`, SDP enable, L1 channel/SA counters, `GUS_MISC3`, and write-response FIFO control.
- `gc_gfxdec0` fields: DB render/count/depth/stencil/Z/HTILE/RMI registers, texture address broadcast base, coherent destination bases, PA window/screen/generic/viewport scissors, clip rectangles, edge rules, hardware screen offset, and CB target/shader masks.

## Control Flow

There is no runtime control flow in this chunk. The macros affect execution only after other C code includes this header and uses them to pack, update, or decode MMIO register values.

Typical consuming flow is:

1. A GC/GFX 11 source file includes `gc_11_0_0_sh_mask.h` and the matching offset header.
2. Code reads or constructs a 32-bit register value, often using `REG_SET_FIELD`, direct shifts like `value << REGISTER__FIELD__SHIFT`, or direct masks like `REGISTER__FIELD_MASK`.
3. The packed value is written to an MMIO register, MQD image field, queue descriptor, clear-state table, or command processor state.
4. Later code or hardware interprets those bits as queue scheduling state, context save/restore state, GDS/GWS resource ownership, GUS QoS policy, DB render state, scissor/clip state, or color/depth target state.

Because the file only defines constants, wrong data here does not branch directly, but it changes the values written by control paths in GFX, MES, KFD, display, SDMA, SOC21, GFXHUB, and IMU code.

## State And Data Effects

- The chunk has no mutable program state and performs no reads or writes by itself.
- Its constants define bit-level layout for hardware-facing 32-bit values.
- CP/HQD and MQD fields affect compute queue setup, queue full/empty behavior, read/write pointer policy, indirect buffer execution, EOP handling, context save/restore state, suspend state, AQL behavior, dequeue status, and privilege/kernel queue flags.
- GDS/GWS/OA fields affect per-VMID base/size/resource assignments, ordered-append allocation, global wave sync resource reset, and graphics/compute context-switch accounting.
- GUS fields affect GPU unit/system arbitration behavior: priority aging, urgency, queueing, credits, reserves, request controls, error reporting, and latency sampling.
- DB/PA/CB fields affect depth/stencil render behavior, depth bounds, HTILE/Z/stencil base registers, L2 cache policy bits, coherent destination bases, window/screen/generic/viewport scissor rectangles, clip rectangle rules, edge rules, and color target/write masks.
- Consumers rely on the matching `*_SHIFT` and `*_MASK` values being consistent. For example, `REG_SET_FIELD` clears `REGISTER__FIELD_MASK` and then inserts `field_val << REGISTER__FIELD__SHIFT`.

## Dependencies

- Direct include users of this header include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c`, `mes_v11_0.c`, `imu_v11_0.c`, `sdma_v6_0.c`, `soc21.c`, `gfxhub_v3_0.c`, `amdgpu_amdkfd_gfx_v11.c`, `amdgpu_display.c`, `sources/linux/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_plane.c`, `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v11.c`, and `kfd_device_queue_manager_v11.c`.
- The matching offset dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_offset.h`; this chunk defines field positions and masks, not register addresses.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_default.h` is the nearby generated default-value companion for this ASIC generation.
- Generic consumers depend on token-pasting macros from `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu.h`, especially `REG_FIELD_SHIFT`, `REG_FIELD_MASK`, `REG_SET_FIELD`, and `REG_GET_FIELD`.
- KFD MQD setup uses CP/HQD fields from this chunk directly, for example `CP_HQD_PQ_CONTROL__RPTR_BLOCK_SIZE__SHIFT`, `CP_HQD_PQ_CONTROL__UNORD_DISPATCH_MASK`, `CP_HQD_PQ_CONTROL__QUEUE_SIZE_MASK`, `CP_HQD_IB_CONTROL__MIN_IB_AVAIL_SIZE__SHIFT`, and privilege/kernel queue bits.
- MES queue setup uses `REG_SET_FIELD` with CP/HQD fields such as `CP_HQD_EOP_CONTROL`, `CP_MQD_CONTROL`, and `CP_HQD_PQ_CONTROL`.
- Graphics clear-state tables reference PA scissor register names and values adjacent to the scissor fields defined here, while actual offsets and packet programming are resolved outside this chunk.

## Risks And Invariants

- Numeric fidelity is the central invariant. Any changed shift or mask can silently pack a field into the wrong bits while preserving successful compilation.
- Shift and mask pairs must agree. A mismatched pair causes `REG_SET_FIELD` to clear one bit range and write another, or causes `REG_GET_FIELD` to decode the wrong bits.
- Token-pasting consumers require exact register and field spelling. Renaming fields, changing instance numbers, or altering the `__FIELD__SHIFT` / `__FIELD_MASK` convention breaks callers even when the numeric value is unchanged.
- The first visible register is intentionally incomplete in this chunk: `CP_HQD_PQ_CONTROL` starts with masks at line 17386, while its comment, all shifts, `QUEUE_SIZE_MASK`, and `WPTR_CARRY_MASK` are in the previous chunk.
- The final visible register is also incomplete: `PA_SC_VPORT_SCISSOR_9_BR__BR_X__SHIFT` is visible at line 19881, but its remaining shift/mask lines continue after the requested range.
- Many repeated register families are generated patterns. VMID instances, GWS resources, watchpoint instances, L1 channel/SA counters, clip rectangles, and viewport scissors must preserve their numbering and field widths; off-by-one instance edits would compile but target the wrong hardware state.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` rely on callers treating these as 32-bit register values. Signedness mistakes in local code can be subtle if values are widened before masking.
- Some masks represent multi-bit fields, not booleans. Callers must shift and bound field values before insertion; this header does not enforce valid ranges.
- This is a generated ASIC contract. Manual edits are high risk unless backed by the authoritative register database or a documented hardware correction.

## Unresolved Cross-Chunk References

- Lines before 17386 contain the start of `CP_HQD_PQ_CONTROL`, including the register comment, all shift values, and the first masks.
- Lines after 19881 contain the rest of `PA_SC_VPORT_SCISSOR_9_BR`, later viewport scissor instances, additional GC/GFX register fields, and the file's closing include guard.
- The actual MMIO addresses for all visible registers are in `gc_11_0_0_offset.h`, outside this chunk.
- Runtime behavior is in the consuming GFX, MES, KFD, display, SDMA, SOC21, GFXHUB, and IMU code paths; this chunk only supplies bitfield constants.
- Hardware-level meanings beyond field names, legal value ranges, reset values, and side effects require the generated defaults file, the offset file, driver programming sequences, or the external ASIC register specification.


### chunk_eaf71d3a8543_0009 lines 19882-22331

# Chunk Research: chunk_eaf71d3a8543_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`
Line range: 19882-22331

## Scope

This chunk is a mid-file slice of the generated GFX11 `gc_11_0_0_sh_mask.h` register field header. It contains 2,165 visible `#define` entries grouped under 285 register comments. The content is data-only C preprocessor API: each register field has a `__SHIFT` constant and a matching `_MASK` constant, with no functions, structs, enums, include directives, or executable statements.

The range starts inside the `PA_SC_VPORT_SCISSOR_9_BR` group and ends inside `PA_SU_OVER_RASTERIZATION_CNTL`. Complete visible groups cover viewport scissors 10-15, viewport depth bounds 0-15, rasterizer/tile steering/VRS state, command processor context identifiers, CB/DB blend, stencil and depth controls, clipper viewport transforms and user clip planes, SPI pixel-shader interpolation/export controls, SX blend optimization, VGT draw control, and PA clip/setup/rasterization controls.

## APIs And Data Defined

- The exported API is a large set of macros named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Single-field data registers use full-width masks, for example `PA_SC_VPORT_ZMIN_n__VPORT_ZMIN_MASK`, `PA_CL_VPORT_*__VPORT_*_MASK`, `PA_CL_UCP_*__DATA_REGISTER_MASK`, `CB_BLEND_*__BLEND_*_MASK`, `VGT_MULTI_PRIM_IB_RESET_INDX__RESET_INDX_MASK`, and scratch/base/data registers.
- Viewport scissor groups define 15-bit coordinate fields: top-left groups include `TL_X`, `TL_Y`, and `WINDOW_OFFSET_DISABLE`; bottom-right groups include `BR_X` and `BR_Y`.
- Raster and screen-control groups define routing and geometry fields such as `PA_SC_RASTER_CONFIG`, `PA_SC_RASTER_CONFIG_1`, `PA_SC_SCREEN_EXTENT_CONTROL`, `PA_SC_TILE_STEERING_OVERRIDE`, and `PA_RATE_CNTL`.
- VRS groups define override, feedback surface, base address extension, size, and cache-policy fields: `PA_SC_VRS_OVERRIDE_CNTL`, `PA_SC_VRS_RATE_FEEDBACK_*`, `PA_SC_VRS_RATE_CACHE_CNTL`, and `PA_SC_VRS_RATE_*`.
- Color/depth backend groups define cache, blending, stencil, depth, EQAA, shader depth behavior, and color write state: `CB_RMI_GL2_CACHE_CONTROL`, `CB_FDCC_CONTROL`, `CB_COVERAGE_OUT_CONTROL`, `DB_STENCIL_CONTROL`, `DB_STENCILREFMASK`, `DB_DEPTH_CONTROL`, `DB_EQAA`, `CB_COLOR_CONTROL`, and `DB_SHADER_CONTROL`.
- Clipper groups define 16 viewport transform slots with X/Y/Z scale and offset registers, six user clip planes with X/Y/Z/W components, programmable near-clip Z, point size/radius registers, `PA_CL_CLIP_CNTL`, `PA_CL_VTE_CNTL`, `PA_CL_VS_OUT_CNTL`, `PA_CL_NANINF_CNTL`, and `PA_CL_NGG_CNTL`.
- SPI groups define 32 `SPI_PS_INPUT_CNTL_n` attribute-control registers plus aggregate interpolation/export state such as `SPI_VS_OUT_CONFIG`, `SPI_PS_INPUT_ENA`, `SPI_PS_INPUT_ADDR`, `SPI_INTERP_CONTROL_0`, `SPI_PS_IN_CONTROL`, `SPI_BARYC_CNTL`, scratch base registers, and shader export format registers.
- SX and CB blend groups define per-MRT downconvert, optimization, epsilon, blend-operation, and blend-control fields for MRT0-MRT7.
- VGT and GE groups define draw initiator, DMA base, event address, and max output per subgroup fields.

## Control Flow

There is no runtime control flow in this chunk. All entries are compile-time constants.

The consuming flow is indirect:

1. GFX11/KFD/display source includes `gc/gc_11_0_0_sh_mask.h` with the matching offset headers.
2. Register programming code builds a 32-bit register value by shifting a field value by `<REGISTER>__<FIELD>__SHIFT` and masking it with `<REGISTER>__<FIELD>_MASK`.
3. The value is written through MMIO or packet/register update helpers using register offsets from companion generated headers.

Incorrect values here therefore alter later control flow only by causing consumers to set, clear, or test the wrong hardware bitfields.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware state layout for GFX11 graphics registers. Consumers use them to encode state for viewport clipping/scissoring, depth and stencil tests, VRS, interpolation, shader exports, color blending, rasterizer setup, primitive filtering, NGG reuse behavior, and draw initiator fields.
- Repeated instance groups are an important state model: viewports 0-15, user clip planes 0-5, pixel-shader inputs 0-31, MRTs 0-7, and blend controls 0-7 share field layouts but expose distinct macro names.
- The `SPI_PS_INPUT_CNTL_n` layout changes after input 19: entries 0-19 include point-sprite texture fields, while 20-31 omit `PT_SPRITE_TEX` and `PT_SPRITE_TEX_ATTR1`. Consumers must not assume every input-control register has the exact same visible fields.
- Mask constants include the `L` suffix and are intended as 32-bit register masks. They should be treated as generated numeric constants, not as typed abstractions.

## Dependencies

- Direct include consumers found in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v11.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mes_v11_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/imu_v11_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v6_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v3_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/soc21.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_display.c`, KFD queue/MQD management files, and `sources/linux/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_plane.c`.
- Companion offset/address definitions are outside this chunk, especially `gc_11_0_0_offset.h` and related generated GC/GFX11 register headers.
- Register write/read helpers and packet builders are outside this header. This chunk only supplies field encodings; it does not identify register addresses or perform IO.
- The file-level include guard and license are outside this range, so this chunk is not a standalone header.
- Semantics for enum-like field values, such as blend functions, compare functions, export formats, cache policies, VRS rates, and raster modes, must come from hardware documentation or consuming code; this chunk only gives bit positions.

## Risks And Invariants

- The main invariant is generated-register fidelity. A one-bit shift or mask change can silently program a different hardware field while still compiling.
- Macro names are part of the API. Token-pasting and hand-written register code depend on exact register and field spelling.
- Shift/mask pairs must remain synchronized. For example, a field shifted to bit `0x10` should have a mask covering the corresponding high bits; changing only one side is hazardous.
- Repeated blocks invite copy/paste mistakes. Viewport, MRT, blend, and `SPI_PS_INPUT_CNTL_n` groups must preserve their numeric suffixes and field differences.
- Boundary chunks are incomplete: this slice starts after the first `PA_SC_VPORT_SCISSOR_9_BR__BR_X__SHIFT` line and ends before the rest of `PA_SU_OVER_RASTERIZATION_CNTL`.
- Full-width `0xFFFFFFFFL` masks are intentional for data payload registers and should not be narrowed by generic cleanup.
- Adjacent ASIC generations have similar but not identical field layouts. Backporting or comparing against older `gfx_8_*_sh_mask.h` style headers can mislead because GFX11 adds or removes fields such as GFX11-specific VRS and shader-control bits.

## Unresolved Cross-Chunk References

- Lines before 19882 contain the opening of `PA_SC_VPORT_SCISSOR_9_BR` and all earlier scissor/top-left groups; line 19882 begins with `BR_Y__SHIFT`, so the complete group must be merged with the previous chunk.
- Lines after 22331 contain the remaining `PA_SU_OVER_RASTERIZATION_CNTL` fields and masks, followed by later PA/SPI/DB/CB register groups and the eventual closing include guard.
- Register offsets, base indexes, and absolute MMIO addresses are unresolved from this chunk alone.
- Field value meanings are unresolved for enum-like fields such as blend factors/functions, compare functions, export formats, VRS rates, point-sprite overrides, and raster/primitive modes.
- Runtime safety depends on consumers in GFX11, KFD, display, SDMA, and GFXHUB code paths that are outside the requested range.


### chunk_501642a22854_0010 lines 22332-24728

# Chunk Research: chunk_501642a22854_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`
Line range: 22332-24728

## Scope

This chunk is a generated-style AMD GC 11.0.0 shader/register mask header slice. It contains preprocessor constants only: register-field `__SHIFT` positions and pre-shifted `_MASK` values. There are no C functions, structs, enums, runtime branches, or storage definitions in this range.

The requested range contains 2,177 `#define` lines and 210 comment markers across 206 register groups. It starts inside the `PA_SU_OVER_RASTERIZATION_CNTL` group after its comment marker and first two shift macros, and ends inside `CP_DEBUG_2` before the final high-bit masks.

## API Surface

The exported API is the macro namespace consumed by AMDGPU register programming code:

- `<REGISTER>__<FIELD>__SHIFT` gives the starting bit for a field.
- `<REGISTER>__<FIELD>_MASK` gives the field mask already positioned in the register word.

Major register families visible in this chunk:

- Rasterizer and setup state: `PA_STEREO_CNTL`, `PA_STATE_STEREO_X`, `PA_CL_VRS_CNTL`, point/line size controls, line stipple, `PA_SC_MODE_CNTL_0/1`, polygon offset controls, centroid priority registers, antialiasing sample locations and masks, conservative rasterization, shader-control, NGG mode, binner controls, VRS surface controls, and several `PA_SC_ENHANCE*`/`PA_PH_ENHANCE` tuning registers.
- Geometry and draw front-end state: HOS tessellation min/max, DMA index type/size/instance counts, primitive ID controls, event initiator, draw payload controls, ESGS ring item size, vertex reuse, stream-out opaque draw fields, GS max vertices, NGG subgroup control, tessellation distribution, shader-stage enablement, LS/HS configuration, TF parameters, and GS instance count.
- Depth/stencil support: `DB_HTILE_SURFACE`, stencil-results compare states, preload control, and alpha-to-mask fields.
- Color target descriptors: complete repeated `CB_COLOR0` through `CB_COLOR7` groups for base, view, info, attributes, FDCC control, DCC base, base extension, DCC base extension, `ATTRIB2`, and `ATTRIB3`. These cover render-target base addresses, array/mip view selection, format/number type/component swap, blend optimization flags, fragment/DCC compression settings, dimensions, swizzle/resource type, and DCC pipe alignment.
- Privileged and virtual-function address blocks: `gc_pfvf_cpdec` defines reserved config registers plus `CP_MEC_CNTL` and `CP_ME_CNTL`; `gc_pfvf_grbmdec` defines `GRBM_GFX_CNTL` and `GRBM_NOWHERE`; `gc_pfvf_padec` contains privileged PA/SC/PH tuning and status controls; `gc_pfvf_sqdec` contains SQ debug/status and shader memory/trap address fields; `gc_pfonly_cpdec` begins `CP_DEBUG_2`.

Common field shapes include 1-bit feature flags, 2- to 5-bit enum selectors, packed sample-coordinate nibbles, 8- to 16-bit counters or dimensions, 24- to 32-bit thresholds/payloads, full-width values using `0xFFFFFFFFL`, and high-bit masks such as `0x80000000L`.

## Control Flow

There is no executable control flow. The only flow is compile-time substitution:

1. Driver code includes this generated mask header through the AMD GPU ASIC register include stack.
2. Callers combine values with the matching `__SHIFT` and `_MASK` symbols when encoding or decoding 32-bit register words.
3. The resulting register values are written to GPU context/MMIO registers whose addresses are defined in companion offset headers.

Hardware sequencing is implied by the register semantics but is not implemented here. Fields named for resets, halts, event controls, cache invalidation, VRS flush behavior, binner events, DCC/FDCC compression, shader stages, and trap addresses are command/control points for code outside this header.

## State Model

This header owns no mutable C state. It names bitfields in GPU hardware or context state:

- PA/SC rasterization state for VRS, AA, sample locations, centroid selection, conservative rasterization, binner/binning behavior, out-of-order processing, FIFO sizing, clock-gating/tuning flags, and trap-screen write locks.
- VGT/GE front-end state for tessellation, shader-stage topology, primitive ID reset/enables, GS and NGG parameters, stream-out opaque draw accounting, and DMA index fetch encoding.
- DB state for HTILE layout/alignment, stencil result comparison, depth preload windows, and alpha-to-mask conversion.
- CB render-target state for eight color outputs, including base addresses, view windows, formats, blend options, compression controls, dimensions, resource type, swizzle mode, and DCC metadata alignment.
- CP/GRBM/SQ privileged state for command processor resets/halts/cache invalidation, graphics broadcast selection, SQ debug/status levels, shader memory base/configuration, and shader trap/TMA/TBA addresses.

The authoritative state lives in GPU registers or context images. These macros are symbolic bitfield descriptions only.

## Dependencies

Direct dependencies are limited to the C preprocessor and consumers that reference these exact generated names. This chunk depends on consistency with:

- companion GC 11.0.0 register address headers that define offsets for these field masks;
- AMDGPU/DRM register access helpers that expect paired `__SHIFT` and `_MASK` symbols;
- generated hardware register databases or ASIC specifications that define legal bit positions and field widths;
- graphics pipeline setup code for rasterization, tessellation, NGG, depth/stencil, color-buffer, VRS, and binner programming;
- command processor, GRBM, and SQ debug/control paths that use the privileged and virtual-function address-block fields.

No kernel APIs, standard-library APIs, or local helper functions are invoked in this chunk.

## Risks

- Boundary incompleteness: line 22332 starts mid-register after `PA_SU_OVER_RASTERIZATION_CNTL__DISCARD_0_AREA_TRIANGLES__SHIFT` and `...LINES__SHIFT`; line 24728 ends before the remaining `CP_DEBUG_2` masks for `DC_DISABLE_BROADCAST`, `NOT_EOP_HW_DETECT_DISABLE`, and `PFP_DDID_HW_DETECT_DISABLE`.
- Silent hardware ABI risk: an incorrect shift or mask compiles normally but can program unrelated bits in graphics, depth/stencil, color-buffer, command-processor, or shader debug registers.
- Repetition risk: `CB_COLOR0` through `CB_COLOR7`, AA sample-location groups, and binner event/perf controls repeat layouts. Generator or copy mistakes are hard to find by visual inspection.
- Signedness/width risk: constants use the `L` suffix and include full-width/high-bit masks; consumers should keep arithmetic in unsigned 32-bit register types before writing hardware registers.
- Privilege/virtualization risk: this slice crosses from ordinary graphics context fields into `gc_pfvf_*` and `gc_pfonly_*` address blocks. Consumers must respect PF/VF access rules; this header provides names but no enforcement.
- Sequencing risk: reset, halt, cache invalidation, VRS flush, compression, event, binner, and shader-stage fields require legal programming order in callers. The header does not validate ordering or field combinations.

## Unresolved Cross-Chunk References

- The previous chunk must provide the `PA_SU_OVER_RASTERIZATION_CNTL` comment marker and first two shift macros at lines 22329-22331.
- The next chunk must provide the rest of `CP_DEBUG_2`, starting with `CP_DEBUG_2__DC_DISABLE_BROADCAST_MASK` at line 24729, and later register groups in `gc_pfonly_cpdec`.
- Whole-file analysis should correlate these field masks with the GC 11.0.0 register offset header, because this file names fields but not register addresses.
- Consumer behavior for PA/SC setup, CB/DB surface programming, VGT/NGG/tessellation setup, command processor resets/halts, SQ trap/debug state, and PF/VF access control must be resolved in implementation files that include these macros.


### chunk_1e12743db960_0011 lines 24729-27328

# Chunk Research: chunk_1e12743db960_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`
Line range: 24729-27328

## Scope

This chunk is a middle slice of the generated AMD GC 11.0.0 shader-mask header. It defines C preprocessor constants for register field shifts and masks, not executable code. The visible range begins with the last two masks for `CP_DEBUG_2`, then covers complete field definitions for several PF-only and graphics-user register address blocks, and ends on the `PA_SC_SCREEN_EXTENT_MIN_1` register comment before that register's fields appear in the next chunk.

The chunk contains 2,131 visible `#define` lines, 436 register-comment markers, and 11 address-block markers. The address blocks visible here are:

- `gc_pfonly_cpphqddec`
- `gc_pfonly_didtdec`
- `gc_pfonly_spidec`
- `gc_pfonly_tcpdec`
- `gc_pfonly_gdsdec`
- `gc_pfonly_utcl1dec`
- `gc_pfonly_pmmdec`
- `gc_sedcdec`
- `gc_pfonly_gccacdec`
- `gc_pfonly2_spidec`
- `gc_gfxudec`

## APIs And Data Defined

The exported API is a set of preprocessor constants named in the generated pattern `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Consumers include the matching GC 11.0.0 offset header, then use these macros to construct or decode MMIO register values. The macros are compile-time data; there are no functions, structs, enums, or inline helpers in this slice.

Important field groups include:

- Command processor and queue control fields: `CP_FETCHER_SOURCE`, `CP_HPD_MES_ROQ_OFFSETS`, `CP_HPD_ROQ_OFFSETS`, `CP_HPD_STATUS0`, EOP/fence/statistics registers, scratch-register atomics, append/preop/MC read-write helpers, DMA controls for ME and PFP, IB/ST command buffer sizing, indirect draw/dispatch/index addresses, sample status, coherency controls, and `CP_ME_COHER_*` registers.
- DIDT and EDC throttling fields: `DIDT_EDC_CTRL`, `DIDT_EDC_THROTTLE_CTRL`, EDC thresholds, stall-pattern registers, status/overflow/rolling-power-delta registers, and indirect DIDT index/data registers.
- SPI/debug and shader-resource fields: `SPI_GDBG_WAVE_CNTL`, `SPI_GDBG_TRAP_CONFIG`, `SPI_GDBG_WAVE_CNTL3`, `SPI_ARB_CNTL_0`, `SPI_FEATURE_CTRL`, `SPI_SHADER_RSRC_LIMIT_CTRL`, `SPI_COMPUTE_WF_CTX_SAVE_STATUS`, and the `SPI_RESOURCE_RESERVE_CU_0` through `_15` plus `SPI_RESOURCE_RESERVE_EN_CU_0` through `_15` families.
- TCP, GDS, UTCL1, PMM, SEDC, and GCR fields: invalidate/status/control/debug macros, enhanced GDS behavior, UTCL1 control/FIFO/GCRD credit fields, GCR command/status/spare fields, PMM control fields, and SEDC GL1/GL2 override fields.
- GC/SE clock, power, EDC, CAC, and throttle fields: `GC_CAC_CTRL_*`, aggregate lower/upper and gfxclk-cycle counters, `GC_EDC_*`, `GC_THROTTLE_*`, PCC/PWRBRK/DIDT stall pattern controls, performance counters, CAC indirect index/data registers, and many `GC_CAC_WEIGHT_*` and `SE_CAC_WEIGHT_*` power-weight registers.
- Graphics-user drawing and indexing fields: `GRBM_GFX_INDEX`, `VGT_PRIMITIVE_TYPE`, `VGT_INDEX_TYPE`, GE min/max/index/instance registers, tessellation-factor ring and memory base fields, `GE_CNTL`, stereo and user VGPR fields, geometry-shader fast-launch dimensions, GS output primitive type, line stipple state, and screen extent register starts.

Several macros define full-width masks such as `0xFFFFFFFFL` for raw address, data, threshold, counter, or base registers. Others define packed subfields where shift and mask pairs must be used together, for example `CP_ME_COHER_CNTL__*`, `GC_EDC_CTRL__*`, `SPI_COMPUTE_WF_CTX_SAVE_STATUS__*`, `RLC_GPM_PERF_COUNT_*__*`, and `GE_CNTL__*`.

## Control Flow

There is no local runtime control flow. Inclusion of this header changes compilation by making token-pasted register field names available to C code in AMDGPU, KFD, MES, SDMA, GFXHUB, display, and related GC 11 paths.

The typical consuming flow is:

1. A GC 11 implementation source includes `gc/gc_11_0_0_offset.h` and `gc/gc_11_0_0_sh_mask.h`.
2. The source reads or writes a register identified by the offset header.
3. It composes a value with one or more `*_MASK` constants and shift constants, often through AMDGPU register helpers or macros such as field-set/field-get/update helpers.
4. The resulting value controls hardware state in the command processor, shader pipe, cache/TCP/UTCL1 path, GDS, graphics register broadcast indexing, power/CAC/EDC throttling, DMA engines, or draw/index setup.

Because the chunk is pure macro data, it influences control flow only indirectly: wrong field positions can make later driver branches observe incorrect status bits, wait on the wrong completion state, program an invalid queue/DMA/coherency mode, or target the wrong shader-engine/SA/instance selection through `GRBM_GFX_INDEX`.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. The constants describe bit layout for mutable GPU register state controlled elsewhere.

State categories represented by this range include:

- CP queue, DMA, EOP, fence, scratch, semaphore, wait, sample, and coherency state.
- MES/HPD queue offset and status state for hardware queue dispatch.
- DIDT, EDC, PCC, PWRBRK, CAC, throttle, hysteresis, and performance-counter state used by power and clock-management paths.
- SPI debug, wave-stall, trap, shader-resource-limit, context-save, and compute-unit reservation state.
- TCP, GDS, UTCL1, PMM, GCR, and SEDC control/status/debug state.
- RLC GPM performance counter selection and enable state.
- GRBM broadcast/indexing state used to select shader engines, shader arrays, or instances.
- VGT/GE/PA state for primitive type, index type, draw index ranges, tessellation-factor memory, primitive grouping, user VGPR enablement, stereo, GS fast launch, line stipple, and screen extent setup.

The most important data invariant is that every field's mask matches its shift and field width for the GC 11.0.0 register map. Generated consumers frequently rely on exact macro names and do not validate these constants at runtime.

## Dependencies

The direct companion header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_offset.h`, which supplies register offsets for the same register names. Some GC 11 paths also include `gc_11_0_0_default.h` for reset/default values.

Visible include consumers in this repository include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/mes_v11_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v11.c`
- `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v11.c`
- `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_device_queue_manager_v11.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v3_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v6_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/imu_v11_0.c`
- display integration files such as `amdgpu_dm_plane.c` and `amdgpu_display.c`

The macros are also structurally dependent on AMDGPU's generated-register conventions: offset macros identify the register, sh/mask macros identify fields, and register access helpers perform the actual MMIO read/modify/write operations. Similar macro names appear in other GPU-generation headers, but GC 11.0.0 values are version-specific and should not be assumed interchangeable.

## Risks And Invariants

- This is generated hardware contract data. A one-bit mask or shift error can compile cleanly while causing incorrect MMIO programming.
- Many registers are security- or privilege-sensitive PF-only blocks. Misuse of PF-only fields in VF or user-facing paths can lead to unsupported access patterns.
- Full-width masks must be treated as data fields, not as signs that a value is always safe to write without sequencing. The required ordering and allowed values live in consuming code and hardware documentation outside this chunk.
- Repeated indexed families such as `SPI_RESOURCE_RESERVE_CU_*`, `SPI_RESOURCE_RESERVE_EN_CU_*`, CAC weight groups, SE aggregate counters, scratch registers, and CP high/low address pairs are intentionally regular. Mechanical edits risk off-by-one instance names or copied masks that still compile.
- Packed address fields in high-address registers, such as `CP_APPEND_ADDR_HI`, `CP_ME_MC_WADDR_HI`, semaphore address high registers, and DMA command-address high registers, use nonuniform field layouts. Treating all high-address registers as equivalent would be unsafe.
- `GRBM_GFX_INDEX` controls broadcast and instance selection; incorrect masks or shifts can redirect later register writes to the wrong SE, SA, or instance.
- The chunk starts and ends at partial logical boundaries. A validator scoped only to these lines will see incomplete register groups for `CP_DEBUG_2` at the start and `PA_SC_SCREEN_EXTENT_MIN_1` at the end.
- Because these are macros, duplicate names across included ASIC-generation headers can collide if incompatible generation headers are included in the same translation unit without the expected AMDGPU include discipline.

## Unresolved Cross-Chunk References

- Lines before 24729 contain the beginning of `CP_DEBUG_2`, including the shifts and earlier masks for the register whose final two masks appear at this chunk's start.
- Chunk 0010 also likely contains earlier CP debug/register definitions that provide context for the initial `CP_DEBUG_2` tail.
- Lines after 27328 contain the fields for `PA_SC_SCREEN_EXTENT_MIN_1`, the paired `PA_SC_SCREEN_EXTENT_MAX_1`, subsequent PA/SC/graphics register masks, and the eventual closing of the generated header.
- The matching offset definitions, default values, and all actual register access sites are outside this chunk, so absolute addresses, reset behavior, sequencing, and runtime safety cannot be proven from this slice alone.
- The generated source database for GC 11.0.0 register definitions is not present in this chunk; gaps, reserved fields, and field-width choices must be treated as authoritative generated output unless checked against that external source.


### chunk_9d2af1cd2fa5_0012 lines 27329-30062

# Chunk Research: chunk_9d2af1cd2fa5_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`
Line range: 27329-30062

## Scope

This chunk is a generated-style slice of the AMD GC 11.0.0 shift/mask register header. It contains C preprocessor constants only: no functions, structs, enums, include directives, executable statements, or preprocessor conditionals are visible in this range.

The visible range contains 2,084 `#define` lines, split evenly between 1,042 `__SHIFT` macros and 1,042 `_MASK` macros. There are 632 visible register comment headers plus generated `addressBlock` comments for `gc_cprs64dec`, `gc_gl1dec`, `gc_chdec`, `gc_gl2dec`, `gc_gl1hdec`, and `gc_perfddec`.

The chunk starts inside the `PA_SC_SCREEN_EXTENT_MIN_1` register group: the comment header for that group is immediately before line 27329, while both field shift and mask definitions are inside this chunk. The chunk ends cleanly after `GE2_DIST_PERFCOUNTER1_HI`; later `GE2_DIST_PERFCOUNTER2_*` definitions continue after line 30062.

## APIs And Data Defined

The exported API surface is the generated macro namespace:

- `<REGISTER>__<FIELD>__SHIFT`: bit position for a field in a 32-bit GC register.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the same field in the register value.

Consumers combine these macros with matching register offset/base-index macros from the GC 11.0.0 offset headers and AMDGPU register helper macros to compose MMIO read, write, poll, and read-modify-write values.

Major visible register families before the first address-block marker:

- PA screen/trap fields: `PA_SC_SCREEN_EXTENT_MIN_1`, `PA_SC_SCREEN_EXTENT_MAX_1`, `PA_SC_P3D_TRAP_SCREEN_*`, `PA_SC_HP3D_TRAP_SCREEN_*`, and `PA_SC_TRAP_SCREEN_*`. These define packed X/Y extents, trap-screen coordinates, occurrence/count counters, and HV pre-shader enable/force bits.
- SQ/SQC tracing and cache control: `SQ_THREAD_TRACE_USERDATA_0` through `_7` expose 32-bit user data fields, and `SQC_CACHES` defines instruction/data target bits, invalidate request, and completion status.
- Texture/DB/GDS early state: `TA_CS_BC_BASE_ADDR(_HI)`, `DB_OCCLUSION_COUNT0..3_LOW/HI`, GDS read/write address/data/burst registers, `GDS_WRITE_COMPLETE`, and GDS atomic operation registers. These include full-width data/count fields plus atomic control fields such as `AINC`, `DMODE`, base/size/offset, operation code, source/readback data, and completion bits.
- GDS synchronization and ordered-append resources: `GDS_GWS_RESOURCE_CNTL`, `GDS_GWS_RESOURCE`, `GDS_GWS_RESOURCE_CNT`, `GDS_OA_CNTL`, `GDS_OA_COUNTER`, `GDS_OA_ADDRESS`, `GDS_OA_INCDEC`, and `GDS_OA_RING_SIZE`. The resource fields describe flags, counters, type/dedicated/release-all bits, head queue metadata, valid/flag/halted state, indexed resource selection, DS address fields, crawler metadata, no-alloc, enable, and increment/decrement controls.
- Streamout and geometry-shader GDS counters: `GDS_STRMOUT_DWORDS_WRITTEN_0..3`, `GDS_GS_0..3`, and streamout primitives-needed/written low/high pairs for streams 0 through 3.
- SPI configuration: `SPI_CONFIG_CNTL`, `SPI_CONFIG_CNTL_1`, `SPI_CONFIG_CNTL_2`, `SPI_WAVE_LIMIT_CNTL`, `SPI_GS_THROTTLE_CNTL1`, `SPI_GS_THROTTLE_CNTL2`, `SPI_ATTRIBUTE_RING_BASE`, and `SPI_ATTRIBUTE_RING_SIZE`. Fields cover priority ordering, SQG event enables, arbitration LRU controls, vertex/primitive/group timeout controls, power-save disables, context-save wait overhead, per-stage wait-disable bits, wave granularity, GS throttling thresholds/penalties, and attribute-ring memory size/cache policy.

The `gc_cprs64dec` address block defines command-processor RS64/MES/MEC/GFX fields:

- MES program/control state: `CP_MES_PRGRM_CNTR_START`, interrupt routine/mtvec registers, `CP_MES_CNTL`, pipe priority counts, per-pipe priorities, header dump, interrupt enable/pending/status registers, scratch index/data, instruction pointer, machine status/exception/cause/bad-address/IP/cycle/time/instret/ID registers, IC/DC cache operation controls, process quantum controls, doorbell controls 1-6, GP0-GP9 low/high pairs, local data/instruction/scratch base/mask/aperture fields, performance event selection, and interrupt data 16-31.
- MES DC aperture tables: `CP_MES_DC_APERTURE0..15_BASE`, `_MASK`, and `_CNTL` groups. Each control group carries VMID and bypass-mode fields.
- MEC RS64 equivalents: `CP_MEC_RS64_PRGRM_CNTR_START`, mtvec/ISA/control/interrupt registers, MIE/MIP, DC base/op controls, timer compare, GP0-GP9 pairs, local base/mask/aperture fields, perfcount/pending interrupt, interrupt data 16-31, and `CP_MEC_DC_APERTURE0..15_*` definitions.
- CPC/GFX RS64 controls: `CP_CPC_IC_OP_CNTL`, `CP_GFX_CNTL`, GFX RS64 interrupt/enable registers, DC base/op controls, local data/instruction/scratch aperture fields, perfcount controls, MIP and MTIMECMP pairs for two GFX RS64 instances, GP register sets, instruction pointers, pending interrupts, and two banks of `CP_GFX_RS64_DC_APERTURE0..15_BASE/MASK/CNTL` definitions ending with `CP_GFX_RS64_INTERRUPT1`.

The cache/fabric address blocks define:

- `gc_gl1dec`: GL1 burst mask/status, foreground-clock-gating override fields, `GL1C_STATUS`, GL1C UTCL0 control/status/retry fields. These cover FIFO busy/full indicators, GL2 VC stalls, pending request counts, tag stalls/busy/evict/request state, GPUVM/response/fault/client/VMID invalidation controls, forced miss/in-order behavior, cache/FIFO depth reduction, snoop/burst/big-page controls, and fault/retry/PRT status.
- `gc_chdec`: channel arbitration, burst, credits, client-free delay, repeater FGCG override, VC5 enable, `CHC_CTRL`/`CHC_STATUS`, and `CHCG_CTRL`/`CHCG_STATUS`. These fields describe memory-pipe count, UC IO write path, perf-counter override, burst gathering disables, GL2 request/data credits, buffer depth, repeater clock gating, status counters, busy/stall indicators, and channel fabric debug/status.
- `gc_gl2dec`: L2/GL2 controls including `GL2C_CTRL`, `GL2C_CTRL2`, address-match mask/size, writeback/invalidate and soft reset controls, cache-management controls/stall, `GL2C_CTRL3`, load-balance counter controls/data/selectors, `GL2C_CTRL4`, discard-stall controls, and GL2A address-match/priority/response-throttle fields. The larger control registers include many policy, arbitration, metadata, clock-gating, flush, invalidate, stall, NACK, writeback, and performance/debug bits.
- `gc_gl1hdec`: GL1H arbitration, GL1 request credits, burst mask/control, and busy/illegal-request status.
- `gc_perfddec`: performance counter low/high data fields for CPG, CPC, CPF, GRBM, per-SE GRBM counters SE0-SE6, GE1 counters 0-3, and the first two GE2 distribution counter pairs visible through `GE2_DIST_PERFCOUNTER1_HI`. Latency-stat data fields for CPF/CPG/CPC are also present.

## Control Flow

There is no runtime control flow in this chunk. It is a flat generated macro list.

The only meaningful order is register-map order:

1. Continue a prior address block with PA/SQ/SQC/TA/DB/GDS/SPI register field definitions.
2. Enter `gc_cprs64dec` and define MES, MEC, CPC, and GFX RS64 command-processor bitfields.
3. Enter GL1, channel, GL2, GL1H, and performance-counter address blocks.
4. End within the performance-counter block after `GE2_DIST_PERFCOUNTER1_HI`.

Runtime sequencing, such as invalidating caches, resetting MES/MEC/GFX pipes, programming apertures, enabling doorbells, polling busy/status bits, or sampling performance counters, is implemented by consuming AMDGPU driver code outside this header.

## State And Data Effects

The chunk has no direct state effects. It does not read or write MMIO, allocate memory, mutate driver structures, take locks, or issue hardware commands.

The constants describe hardware state that other code may manipulate:

- PA/SQ/GDS/SPI state for screen extents/traps, shader thread trace user data, SQC cache invalidation, occlusion counts, GDS read/write/atomic operations, GWS/OA resources, streamout counters, and SPI shader/attribute-ring policy.
- RS64 command-processor state for program counters, interrupt vectors, machine-status/exception registers, local apertures, scratch registers, doorbells, GP registers, cache invalidation/priming, process quantum timers, interrupt data, and per-aperture VMID/bypass mapping.
- GL1/CH/GL2 cache-fabric state for arbitration, credits, burst behavior, clock gating, GPUVM/UTCL0 controls, status/stall reporting, invalidation/writeback/reset controls, address matching, response throttling, and performance/debug counters.
- Performance-counter readback state for command processor, GRBM, shader-engine, GE1, and GE2 distribution counters.

Most fields are packed into 32-bit registers. Many registers are full-width data/counter fields with `0xFFFFFFFFL` masks; others combine several single-bit control/status fields and multi-bit values. Consumers must preserve unrelated bits when modifying a field and must use the matching shift/mask pair for the exact ASIC generation.

## Dependencies

- The matching GC 11.0.0 register offset/base-index header, typically `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_offset.h`, is required to map these field layouts to concrete register addresses.
- AMDGPU register helper layers depend on the generated naming convention and token-paste `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` names when building read/write masks.
- The semantic meaning of access direction, reset values, legal enum values, reserved-bit handling, self-clearing behavior, and polling requirements depends on AMD's hardware register database and on consuming AMDGPU code. This shift/mask header alone exposes bit positions, not full register semantics.
- RS64/MES/MEC/GFX fields depend on command-processor firmware and driver initialization flows that program program counters, interrupts, doorbells, apertures, and cache controls.
- GL1/CH/GL2 fields depend on GC cache/fabric initialization, flush/invalidate, VM fault/debug, and performance-monitoring code outside this chunk.

## Risks And Invariants

- Generated-register fidelity is the main invariant. A wrong literal can still compile but make the driver program or interpret the wrong hardware bit.
- Shift/mask pairs must remain synchronized. This chunk is balanced at 1,042 shifts and 1,042 masks, but local completeness checks still need to account for the starting boundary inside `PA_SC_SCREEN_EXTENT_MIN_1`.
- Many fields are status or completion bits adjacent to request/control bits, such as cache invalidate/complete, doorbell enable/hit, busy/stall status, and interrupt pending/status fields. Consumer code must distinguish read-only, write-one-to-clear, self-clearing, and writable fields from documentation or established helpers.
- Reserved or `UNUSED` masks are not software-owned scratch space. Their presence preserves generated bit coverage and should not encourage writes without hardware guidance.
- Low/high register pairs represent wider values split across 32-bit registers. Examples include occlusion counts, primitive counters, program counters, addresses, timer/cycle counters, GP register pairs, and performance counters; consumers need correct ordering and coherency handling when reading or writing paired values.
- Repeated MES/MEC/GFX aperture and GP-register layouts are easy to confuse. Instance prefixes and suffixes such as `CP_MES_`, `CP_MEC_`, `CP_GFX_RS64_*0`, and `CP_GFX_RS64_*1` are part of the hardware identity.
- Cache and fabric controls can have global performance or correctness effects. Misprogramming GL1/CH/GL2 clock-gating, writeback, NACK, address-match, invalidation, or throttle fields can cause hangs, stale data, bad debug results, or misleading performance counters.
- Many masks use the high bit (`0x80000000L`) or full width (`0xFFFFFFFFL`). Consumers must use unsigned-safe register types and avoid sign-sensitive arithmetic on these literals.

## Unresolved Cross-Chunk References

- The `PA_SC_SCREEN_EXTENT_MIN_1` comment header is immediately before line 27329, so the first register group is missing its local comment within this chunk.
- The address-block context for the initial PA/SQ/SQC/TA/DB/GDS/SPI definitions is before line 27329; this chunk first shows an explicit address-block marker at `gc_cprs64dec` on line 27794.
- `GE2_DIST_PERFCOUNTER2_LO` and following GE2 distribution performance counters continue after line 30062, so the visible `gc_perfddec` block is incomplete.
- The matching register offset macros and base-index definitions are outside this chunk in the GC 11.0.0 offset headers.
- Consumer code is needed to resolve which fields are read-only, write-only, write-one-to-clear, self-clearing, firmware-owned, or safe for direct driver writes.
- Hardware documentation or generated register metadata outside this file is needed for reset values, enum meanings, ordering constraints, aperture semantics, cache-invalidation completion rules, performance-counter selection/programming, and legal values for fields named `CHICKEN_BITS`, `RESERVED`, or `UNUSED`.


### chunk_a0ff13b3026a_0013 lines 30063-32612

# Chunk Research: chunk_a0ff13b3026a_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`
Line range: 30063-32612

## Scope

This chunk is a middle slice of the generated GC 11.0.0 shift/mask header. It contains C preprocessor bitfield definitions for graphics-core performance counter, perfmon, draw-window, and shader thread-trace registers.

The range is data-only preprocessor content. It contains no structs, enums, functions, inline helpers, or executable statements. The first part defines low/high result fields for many `*_PERFCOUNTER*_LO` and `*_HI` registers. The later part enters the `gc_perfsdec` address block and defines selector/control bitfields for CP/CPF/CPC/CPG, GRBM, GE, PA, SPI, PC, SQ/SQG, GCEA/GUS, SX, GDS, TA/TD/TCP, and the beginning of GL2C.

The chunk ends inside the `GL2C_PERFCOUNTER1_SELECT` definition: line 32612 includes `GL2C_PERFCOUNTER1_SELECT__PERF_SEL_MASK`, while the remaining masks for `PERF_SEL1`, `CNTR_MODE`, `PERF_MODE1`, and `PERF_MODE` are on following lines outside this requested range.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The visible range contains 2,132 `#define` directives across 415 register prefixes and 416 register/comment entries. There are 1,068 `__SHIFT` definitions and 1,064 `_MASK` definitions; the four-macro difference is caused by the chunk ending mid-register at `GL2C_PERFCOUNTER1_SELECT`.
- Result registers use full-width counter fields in repeated low/high pairs, usually `PERFCOUNTER_LO` or `PERFCOUNTER_HI` at shift `0x0` with mask `0xFFFFFFFFL`.
- Some aggregate result registers split a high word into a 16-bit counter and a 16-bit compare value, for example `GCEA_PERFCOUNTER_HI` and `GUS_PERFCOUNTER_HI` define `COUNTER_HI` at bits 0-15 and `COMPARE_VALUE` at bits 16-31.
- Common selector registers use a repeated four-counter encoding: `PERF_SEL` bits 0-9, `PERF_SEL1` bits 10-19, `CNTR_MODE` bits 20-23, `PERF_MODE1` bits 24-27, and `PERF_MODE` bits 28-31. Companion `SELECT1` registers commonly hold `PERF_SEL2`, `PERF_SEL3`, `PERF_MODE3`, and `PERF_MODE2`.
- Some blocks use narrower event selector fields. GRBM selectors use a 6-bit `PERF_SEL`; SQ/SQG selectors use 9-bit selector masks; RMI-like and some other selectors use block-specific selector widths elsewhere in the file.
- CP/CPF/CPC/CPG selector definitions use `SPM_MODE` and `CNTR_MODE` fields. The chunk also defines `CP_PERFMON_CNTL` fields for perfmon state, SPM perfmon state, enable mode, and sample enable.
- TCP-specific filtering fields define request/data filters: `TCP_PERFCOUNTER_FILTER`, `TCP_PERFCOUNTER_FILTER2`, and `TCP_PERFCOUNTER_FILTER_EN` cover buffer, flat, dimension, data/number format, software mode, sample count, opcode type, cache policy bits, compression enable, and request mode.
- GRBM selector fields expose global and per-shader-engine busy/clean masks. Global `GRBM_PERFCOUNTER0_SELECT` and `GRBM_PERFCOUNTER1_SELECT` include DB, CB, TA, SX, SPI, SC, PA, GRBM, CP, GDS, BCI, RLC, TCP, GE, UTCL2, EA, and RMI mask bits. Per-SE `GRBM_SE0_PERFCOUNTER_SELECT` through `GRBM_SE6_PERFCOUNTER_SELECT` expose SE-local DB/CB/TA/SX/SPI/SC/PA/BCI/RMI/UTCL1/TCP/GL1CC/GL1H/PC/SEDC mask bits.
- SQ/SQG control definitions include shader-stage enable bits (`PS_EN`, `GS_EN`, `HS_EN`, `CS_EN`), ME/pipe disable bits, VMID enable masks, force enable bits, sample-finish status, and shader thread-trace buffer/control/status/token fields.
- CP draw-window definitions expose object/counter fields, low/high window boundaries, and control bits for disabling low/high draw-window checks and selecting mode.

Major visible register families include:

- Performance counter result pairs for GE2, PA_SU, PA_SC, SPI, PC, SQ, SQG, SX, GCEA, GDS, TA, TD, TCP, GL2C, GL2A, GL1C, CHC, CHCG, CB, DB, RLC, RMI, GCR, PA_PH, UTCL1, GL1A, GL1H, CHA, and GUS.
- CP/CPF/CPC/CPG perfmon selectors, latency stat selectors, TC perf counter window selectors, draw object/window controls, and `CP_PERFMON_CNTL`.
- GRBM global and shader-engine perf counter selectors, including high selector masks for additional GL/SDMA/CH/PH/PMM/GUS busy sources.
- GE1 and GE2 perf counter selectors, including GE2 distribution and shader-engine selector groups.
- PA_SU, PA_SC, SPI, PC, SQ, SQG, SX, GDS, GCEA, TA, TD, TCP, and GL2C perf counter selector/control groups.
- SQ thread trace buffer base/size, trace control, execution mask, token mask, write pointer, status, and draw/marker/dropped counters.

## Control Flow

There is no runtime control flow in this chunk. The macros are consumed by C code through compile-time macro expansion when programming GC 11.0.0 registers.

The typical consuming flow is:

1. A GC 11.0.0 implementation file includes `gc_11_0_0_offset.h` for register offsets and `gc_11_0_0_sh_mask.h` for fields.
2. Register helper macros select a register address with the offset macro.
3. Field helper macros combine `__SHIFT` and `_MASK` definitions to pack, clear, extract, or update individual hardware fields.
4. The resulting value is passed to MMIO helpers such as `RREG32`, `WREG32`, or SOC15 register read/write/update wrappers.

This chunk affects control flow indirectly. If a selector, control, or status bit is wrong, downstream perf counter setup, GRBM busy-source selection, SQ/SQG sampling, TCP filtering, draw-window gating, or thread tracing can program the wrong hardware field while the C code still compiles.

## State And Data Effects

- The chunk itself has no mutable program state and performs no reads or writes.
- Its constants are compile-time data used to manipulate GC hardware register state.
- Hardware state affected by consumers includes graphics performance counter result registers, event selector registers, SPM/perfmon state, TCP perf filtering, GRBM busy-source masks, shader-engine-local busy masks, shader-stage performance enablement, VMID-scoped SQ/SQG sampling, SQ thread-trace buffer/control/status registers, GCEA range/trigger controls, and draw-window counters.
- Low/high result macros describe readback state. Selector/control/filter macros describe programming state. Status macros describe polling/diagnostic state such as SQ thread-trace finish, write-error, busy, buffer-full, and packet-loss status.
- Field names and suffixes are part of the macro API. Consumers often form names by token pasting or use common helper patterns that expect exact `__SHIFT` and `_MASK` suffixes.

## Dependencies

- Direct include users of this generated mask header include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c`, `amdgpu_amdkfd_gfx_v11.c`, `mes_v11_0.c`, `imu_v11_0.c`, `sdma_v6_0.c`, `gfxhub_v3_0.c`, `soc21.c`, `amdgpu_display.c`, KFD v11 queue/MQD code, and `display/amdgpu_dm/amdgpu_dm_plane.c`.
- The matching offset dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_offset.h`; this chunk only defines bit positions and masks, not register addresses.
- Runtime register access depends on AMDGPU/SOC15 helpers and macros such as `RREG32`, `WREG32`, `SOC15_REG_OFFSET`, `SOC15_REG_ENTRY_STR`, `REG_SET_FIELD`, `REG_GET_FIELD`, and related generated-register access wrappers.
- Higher-level behavior depends on the gfx v11, KFD, MES, IMU, SDMA, gfxhub, display, and debug/perf code that programs or reads these fields.
- Neighbor chunks in this same header define earlier and later GC fields, including the beginning of some families before line 30063 and the continuation of GL2C and later blocks after line 32612.

## Risks And Invariants

- Numeric fidelity is the central invariant. A one-bit shift or mask error can silently program or decode the wrong hardware field.
- Shift/mask pairs must stay synchronized. For each field, the mask must cover the field width at the declared shift. This is especially important for repeated selector layouts where many blocks look identical but some have narrower `PERF_SEL` masks.
- The repeated perf counter selector pattern is useful but not universal. Assuming every block has four selector fields or 10-bit selector masks would be wrong for GRBM, SQ/SQG, single-selector registers, and block-specific filter/control registers.
- The `*_LO` and `*_HI` result pairs are split 32-bit halves of larger counter values. Consumers that read 64-bit counters must still handle hardware ordering/latching outside this header.
- GRBM global selectors and per-SE selectors have different busy-source bit positions. Copying global masks into per-SE code, or vice versa, would compile but select the wrong busy source.
- TCP filter and filter-enable registers are tightly coupled. Updating `TCP_PERFCOUNTER_FILTER` fields without the matching `TCP_PERFCOUNTER_FILTER_EN` bits may leave intended filter criteria inactive.
- SQ and SQG control blocks look nearly identical. Code or audits must preserve whether a macro targets `SQ_` or `SQG_`, because those are different hardware blocks.
- Thread-trace buffer fields expose address, size, watermarks, modes, token inclusion/exclusion, write pointer, and status. Wrong field packing can corrupt trace capture, lose packets, point capture at the wrong buffer, or misread completion/error status.
- The file is generated. Manual edits are high risk unless tied to a documented hardware-register correction and kept consistent with offset headers and related ASIC variants.

## Unresolved Cross-Chunk References

- Lines before 30063 likely contain the start of the perf counter result-register region, including earlier GE2 distribution counters and other preceding blocks. This chunk starts at `GE2_DIST_PERFCOUNTER2_LO`, so the local GE2 result set is not complete.
- Lines after 32612 contain the rest of `GL2C_PERFCOUNTER1_SELECT`: visible shifts for `PERF_SEL1`, `CNTR_MODE`, `PERF_MODE1`, and `PERF_MODE` need the matching masks in the next chunk.
- The remainder of `gc_11_0_0_sh_mask.h` after this range contains later GL2C definitions and additional GC register fields, plus the closing include guard.
- Register offsets and base addressing require `gc_11_0_0_offset.h`; they cannot be resolved from this mask-only chunk.
- The generated source database for GC 11.0.0 registers is not visible here, so the authoritative reason for event selector widths, reserved gaps, and block-specific field differences remains external.
- Runtime semantics such as valid event IDs, counter-latching sequence, SPM mode meanings, thread-trace buffer ownership, and supported shader-engine count are defined by hardware documentation and consuming driver code outside this chunk.


### chunk_34a8f003c601_0014 lines 32613-35148

# Chunk Research: chunk_34a8f003c601_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`
Line range: 32613-35148

## Scope

This chunk is a middle slice of the generated GC 11.0.0 shift/mask header. It contains C preprocessor constants for register bitfields: `REGISTER__FIELD__SHIFT` constants and matching `REGISTER__FIELD_MASK` constants.

The range is data-only. It contains no functions, structs, enums, executable statements, or runtime branches. The visible register families cover late graphics/cache performance counter selectors, RLC streaming performance monitor and accumulator controls, RMI/GCR/PA/UTCL1/GUS perf counters, GRTAVFS/RTAVFS access windows, CP hypervisor and microcode/base registers, and a large RLC block for timers, interrupts, clock counts, power gating, doorbells, SERDES, SRM, UTCL1 status/error reporting, pace timers, CP invalidation status, and SPP shader profiling.

The requested range starts inside the `GL2C_PERFCOUNTER1_SELECT` register definition: only its final four mask macros are visible here, while its shift macros are in the previous chunk. The range ends at the comment line `//RLC_SPP_INFLIGHT_RD_ADDR`; the field definitions for that register begin in the next chunk.

## APIs And Data Defined

- The public API surface is a large set of generated `#define` macros with names shaped as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- Lines 32613-35148 contain 2,138 `#define` directives: 1,067 shift constants and 1,071 mask constants. The mask-heavy difference is expected because the chunk begins with mask lines from a register started in the previous chunk.
- Shift values are bit positions such as `0x0`, `0xa`, `0x10`, `0x18`, and `0x1f`; mask values are 32-bit field masks, usually with an `L` suffix.
- The macros are the bitfield companion API for register offsets in `gc_11_0_0_offset.h`. Consumers combine an offset macro such as `regRLC_PG_CNTL` with masks such as `RLC_PG_CNTL__GFX_POWER_GATING_ENABLE_MASK` or shift constants such as `RLC_PG_CNTL__SMU_HANDSHAKE_DISABLE__SHIFT`.

Major visible register groups include:

- Performance counter selectors for graphics/cache blocks: `GL2C`, `GL2A`, `GL1C`, `CHC`, `CHCG`, `CB`, `DB`, `RMI`, `GCR`, `PA_PH`, `UTCL1`, `GL1A`, `GL1H`, `CHA`, and `GUS`.
- Repeated perf counter selection fields: `PERF_SEL`, `PERF_SEL1`, `PERF_SEL2`, `PERF_SEL3`, `CNTR_MODE`, and `PERF_MODE*` fields. Most selector fields are 10 bits, while mode fields commonly occupy upper nibbles.
- `CB_PERFCOUNTER_FILTER` fields for filtering color-buffer perf events by operation, format, clear, MRT, sample count, and fragment count.
- RLC SPM setup and ring state: `RLC_SPM_PERFMON_CNTL`, ring base/size/read/write pointers, segment sizing, global/SE mux select address/data registers, and SPM pause/status.
- RLC SPM accumulator state and control: dataram/SWA dataram/ctrlram address and data windows, address offsets, `RLC_SPM_ACCUM_STATUS`, `RLC_SPM_ACCUM_CTRL`, `RLC_SPM_ACCUM_MODE`, thresholds, sample count, write count, and 32-bit counter regions.
- RLC RSPM request/return windows for global and SE paths: request data, request op, return data, return op, command, and command acknowledgement fields.
- GPU IOV perf counter access: `RLC_GPU_IOV_PERF_CNT_CNTL`, write/read address fields including block/index selectors, and read/write data registers.
- GRTAVFS and RTAVFS access blocks: register address, write/read data, register control/status, target frequency/voltage, soft reset, PSM control, and clock control for global and SE variants.
- CP hypervisor/microcode and instruction/data cache base fields: PFP/ME/MEC ucode address/data, ME/MEC RAM access windows, PFP/ME/CPC/MES instruction cache base controls, MES data/instruction bounds, GFX RS64 data-cache bases, and MEC data-cache/MIB/MDB bounds.
- RLC core control and status: `RLC_CNTL`, `RLC_F32_UCODE_VERSION`, `RLC_STAT`, reference-clock timestamps, GPU clock count/capture registers, `RLC_UCODE_CNTL`, and jump-table restore.
- RLC GPM timers and interrupts: timer interval registers 0-4, `RLC_GPM_TIMER_CTRL`, `RLC_GPM_TIMER_STAT`, legacy interrupt status/clear/disable, thread interrupt status/disable/force, and `RLC_INT_STAT`.
- RLC clock and power management: `RLC_MGCG_CTRL`, `RLC_PG_CNTL`, `RLC_PG_DELAY*`, `RLC_CGTT_MGCG_OVERRIDE`, `RLC_CGCG_CGLS_CTRL`, `RLC_CGCG_RAMP_CTRL`, 3D-specific CGCG/CGLS and ramp controls, dynamic/static power-gating status and request masks, max powered-up WGP control, and auto power-gating control.
- RLC doorbell interfaces: `RLC_RLCG_DOORBELL_*` and `RLC_RLCV_DOORBELL_*` range, control, status, and 64-bit data low/high registers for doorbells 0-3.
- RLC SERDES and SRM controls: SERDES read index/data, mask, command/control, data, busy/status fields, SRM control/status, and indexed control address/data windows 0-7.
- RLC UTCL1 controls and error/status registers: GPM thread 0-2 UTCL1 controls, SPM UTCL1 control, status/error registers for SPM and GPM threads, and broader UTCL1 status.
- SPP profiling start: `RLC_SPP_CTRL`, `RLC_SPP_SHADER_PROFILE_EN`, `RLC_SPP_SSF_CAPTURE_EN`, and SSF threshold registers for PS, GS, HS, CSG, and CS profiling.

## Control Flow

There is no runtime control flow in this chunk. All content is preprocessor data.

The indirect consuming flow is:

1. GC 11.0.0 driver code includes `gc_11_0_0_offset.h` and this matching `gc_11_0_0_sh_mask.h`.
2. Code computes a register address using generated offset macros, often through SOC15 register helpers.
3. Code reads a 32-bit register value, masks out a field with `REGISTER__FIELD_MASK`, shifts with `REGISTER__FIELD__SHIFT`, or builds a new field value by shifting then masking.
4. The resulting value controls hardware state such as performance counter muxing, RLC firmware/control state, power gating, clock gating, interrupts, doorbells, or profiling capture.

The chunk therefore affects control flow only indirectly. Incorrect masks or shifts can make otherwise-correct driver logic test or update the wrong bits, causing wrong branch decisions in polling paths, incorrect feature enablement, failed waits, missed interrupts, or unintended hardware configuration.

## State And Data Effects

- The chunk itself has no mutable state and performs no hardware access.
- Its macros describe bit layout for 32-bit MMIO registers in the GC 11.0.0 hardware register contract.
- State reached through consumers includes perf counter selection, counter filtering, SPM ring buffers and accumulator state, RLC busy/idle/thread status, GPM timer state, interrupt status and clearing, microcode access windows, CP/MES/MEC cache base and bounds, power-gating and clock-gating controls, doorbell configuration and payload registers, SERDES command/status, SRM indexed access, UTCL1 error/status reporting, CP stat invalidation reporting, SMU clock requests, and SPP shader profiling.
- Many registers use paired control/status semantics visible in the names, such as timer control versus timer status, interrupt status versus clear/disable/force, doorbell control versus status/data, and accumulator control versus status.
- Reserved fields are explicitly represented by masks. Consumers should preserve reserved bits with read-modify-write sequences unless hardware documentation or surrounding code says otherwise.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_offset.h` supplies the companion register offset macros for these field masks and shifts.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_default.h` is the matching generated default-value header for this register generation.
- Direct include sites for this header include `amdgpu/gfx_v11_0.c`, `amdgpu/mes_v11_0.c`, `amdgpu/amdgpu_amdkfd_gfx_v11.c`, `amdgpu/gfxhub_v3_0.c`, `amdgpu/sdma_v6_0.c`, `amdgpu/soc21.c`, `amdgpu/imu_v11_0.c`, `amdkfd/kfd_mqd_manager_v11.c`, `amdkfd/kfd_device_queue_manager_v11.c`, `display/amdgpu_dm/amdgpu_dm_plane.c`, and `amdgpu/amdgpu_display.c`.
- Runtime access depends on AMDGPU/SOC15 helper macros and functions such as register offset construction, `RREG32*`, `WREG32*`, and read-modify-write helpers in the surrounding driver code.
- The visible `addressBlock` comments identify generated hardware blocks: `gc_grtavfs_grtavfs_dec`, `gc_grtavfs_se_grtavfs_dec`, `gc_grtavfsdec`, `gc_cphypdec`, and `gc_rlcdec`.
- External hardware documentation or the register generator is the authority for whether each field is read-only, write-one-to-clear, sticky, reserved, or has side effects. This header only provides bit positions and masks.

## Risks And Invariants

- Numeric fidelity is the central invariant. A one-bit error in either a shift or mask can silently corrupt MMIO programming while preserving compilation.
- Macro names are part of the API. Token-pasting and direct references require exact register, field, and suffix spelling.
- Shift/mask pairs must stay synchronized. A correct mask with a stale shift, or the reverse, will pack/unpack the wrong value.
- Reserved fields should not be casually written. Several masks cover large reserved ranges; consumers must preserve or program them according to the hardware contract.
- Repeated perf counter blocks are intentionally regular but not identical. Some counters have only one selector, while others expose packed selector pairs and secondary `SELECT1` registers. Mechanical edits can easily copy a wider field layout onto a narrower register.
- Control/status/clear register families have side-effect risk. For example, interrupt clear fields, timer clear fields, doorbell valid bits, accumulator strobes, and power-gating controls may not behave like ordinary storage bits.
- The RLC power and clock gating fields are high impact. Wrong values in `RLC_PG_CNTL`, `RLC_CGTT_MGCG_OVERRIDE`, `RLC_CGCG_CGLS_CTRL`, or ramp/delay fields can affect GPU power-state transitions and hangs.
- Doorbell range and control fields encode address windows and enable modes. Incorrect masks or shifts can route commands to the wrong queue/interface or leave valid doorbell data unread.
- Generated headers often share register names across ASIC generations with changed layouts. Cross-generation comparisons are useful for review but should not override this file's GC 11.0.0 contract.
- This chunk is not a standalone header. It depends on earlier and later lines for the include guard and for complete register definitions at the boundaries.

## Unresolved Cross-Chunk References

- `GL2C_PERFCOUNTER1_SELECT` starts before line 32613. This chunk contains only its final mask definitions; its comment and shift definitions are in the previous chunk.
- `RLC_SPP_INFLIGHT_RD_ADDR` is introduced by a comment at line 35148, but its `ADDR` shift and mask definitions are in the next chunk.
- The remainder of the SPP profiling block, including inflight read data, profile info, global shader ID, and related fields, is outside this range.
- The include guard opening, license, and earlier GC/graphics register masks are outside this chunk; the closing `#endif` is also outside this chunk.
- Register offsets, default values, and runtime access code are not defined here. They must be resolved from the companion generated headers and consuming AMDGPU/KFD/display source files.
- Field access semantics such as read-only, write-one-to-clear, sticky status, privilege restrictions, and sequencing requirements are not encoded in these macros and require external hardware/register documentation or consuming driver logic.


### chunk_d6ea322b1477_0015 lines 35149-37579

# Chunk Research: chunk_d6ea322b1477_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`  
Line range: 35149-37579

## Scope

This chunk is a generated AMD GC 11.0.0 register bitfield mask header segment. It exports preprocessor constants only: each visible hardware register field is represented by `__SHIFT` and `MASK` macros. There are no C functions, structs, enums, inline helpers, or runtime branches in this range.

The chunk starts in the middle of the broader RLC SPP register group at `RLC_SPP_INFLIGHT_RD_ADDR` and ends partway through `ICG_GL1C_CLK_CTRL`; the remaining `ICG_GL1C_CLK_CTRL` mask macros continue after line 37579.

## APIs and Exports

The public API surface is 2,164 `#define` macros consumed by driver code that composes, masks, reads, or decodes MMIO register values. The naming contract is consistent:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the pre-shifted field mask.
- Full-width data registers use `0xFFFFFFFFL` masks; partial fields use narrower masks with reserved-bit coverage where the hardware spec exposes reserved regions.

Major register groups in this chunk:

- `RLC_SPP_*`: SPP inflight-read data, profiling, global shader ID, busy/status, PVT level counters, stall state, PBB pipe override info, reset bits, CAM access, and SPP memory sleep override controls.
- `RLC_RLCP_DOORBELL_*` and `RLC_XT_DOORBELL_*`: doorbell range, mode, ID enable, validity, and four low/high data pairs for RLCP and XT paths.
- Residency counters: `RLC_POWER_RESIDENCY_*`, `RLC_CLK_RESIDENCY_*`, `RLC_DS_RESIDENCY_*`, `RLC_ULV_RESIDENCY_*`, `RLC_PCC_RESIDENCY_*`, and `RLC_GENERAL_RESIDENCY_*` expose reset, enable, ack, overflow, event, and reference counter fields.
- Interrupt-handler client status: `RLC_GFX_IH_CLIENT_CTRL`, `RLC_GFX_IH_ARBITER_STAT`, `RLC_GFX_IH_CLIENT_SE_STAT_L/H`, `RLC_GFX_IH_CLIENT_SDMA_STAT`, and `RLC_GFX_IH_CLIENT_OTHER_STAT` describe masks, clear bits, per-client buffer level/loading/overflow/protocol error bits, and arbiter grant state.
- RLC embedded-core and interrupt-vector control: `RLC_LX6_CNTL`, `RLC_XT_CORE_STATUS`, `RLC_XT_CORE_INTERRUPT`, `RLC_XT_CORE_FAULT_INFO`, `RLC_XT_CORE_ALT_RESET_VEC`, `RLC_XT_INT_VEC_FORCE`, `RLC_XT_INT_VEC_CLEAR`, mux selection, and GPU clock count registers.
- RLC/SMU/SRM/IMU command and bootload path: `SMU_RLC_RESPONSE`, `RLC_RLCV_SAFE_MODE`, `RLC_SMU_SAFE_MODE`, `RLC_RLCV_COMMAND`, `RLC_SMU_MESSAGE*`, `RLC_SRM_GPM_COMMAND`, `RLC_SMU_COMMAND`, `RLC_SMU_ARGUMENT_*`, `RLC_IMU_BOOTLOAD_*`, `RLC_IMU_MISC`, and `RLC_IMU_RESET_VECTOR`.
- `gc_rlcsdec` address block, starting at line 35958: `RLC_RLCS_*` macros for exception registers, CGCG/DS controls, GPM status, virtualization/IOV status, page-gating changes, IH semaphores, WGP status, CP/SPM/SDMA interrupts, bootload status, power brake, GRBM idle/busy, general scratch registers, bootload ID status registers, IMU messaging/telemetry/RAM handshakes, UTCL2 controls, and RLC/IMU status.
- `gc_pfvfdec_rlc` address block, starting at line 36850: PF/VF visible RLC safe mode, SPM sample/MC/interrupt info, CSIB address/length, CP scheduler/eof/spare interrupts.
- `gc_pwrdec` address block, starting at line 36974: power and clock-gating masks for TCC, GS/NGG, PA, SC, SQG, SQ ALU/TEX/LDS, SP, TA, DB, CB, CP/CPF/CPC/RLC, GCEA, GL1, CHI, and the beginning of GL1C clock control.

## Control Flow

There is no executable control flow in this chunk. The effective flow is declarative and follows the hardware register-address-block order emitted by AMD's register-generation tooling:

1. Continue an RLC SPP-related block from the previous chunk.
2. Define RLCP, residency-counter, IH, XT core, XT doorbell, RLC/SMU/IMU, and memory-sleep bitfields.
3. Switch to `gc_rlcsdec` at line 35958 and define RLCS decoder/control/status register fields until `RLC_RLCS_DEC_END` at line 36847.
4. Switch to `gc_pfvfdec_rlc` at line 36850 and define PF/VF-facing RLC masks through spare interrupt registers.
5. Switch to `gc_pwrdec` at line 36974 and define clock-gating/power-control masks; the chunk stops during `ICG_GL1C_CLK_CTRL`.

Any runtime behavior comes from consumers that include this header and use these masks with MMIO accessors or register update helpers elsewhere in the AMDGPU driver.

## State Semantics

The macros describe hardware state rather than software-owned state:

- Busy and lifecycle state: `RLC_SPP_STATUS`, `RLC_GPM_STAT`, `RLC_RLCS_GPM_STAT`, `RLC_RLCS_GPM_STAT_2`, `RLC_RLCS_BOOTLOAD_STATUS`, `RLC_RLCS_RLC_IMU_STATUS`, and `RLC_RLCS_IMU_RLC_STATUS` expose bits for busy, power, clock, light-sleep, bootload, GFXOFF allowance, RLC-alive, and error conditions.
- Counters and telemetry: PVT level counters, residency event/reference counters, GPU clock count MSB/LSB, SDMA interrupt histories, IMU telemetry current/voltage/temperature fields, and EOF/spare counters are encoded as bit ranges.
- Control and command state: safe-mode command/message/response fields, SMU/SRM command/argument registers, reset bits, doorbell modes and valid bits, auto-ack controls, interrupt clear/ack controls, and power-brake hysteresis fields can be written by driver or firmware flows depending on the register.
- Clock/power gating state: `CGTT_*`, `ICG_*`, `*_MGCG_OVERRIDE`, and related masks represent soft override, stall override, hysteresis, on-delay, and force-on fields used to tune or disable clock gating for graphics blocks.
- Reserved fields are explicitly masked in many registers. Consumer code must preserve or write documented values for these bits according to the register access pattern used outside this header.

## Dependencies

This header depends on the rest of the generated GC 11.0.0 register header set:

- Address/offset macros for the same registers are expected in companion files such as `gc_11_0_0_offset.h` or related ASIC register headers; this file only supplies bit shifts and masks.
- Consumer code normally depends on Linux AMDGPU MMIO helpers and register-update macros to combine these masks with actual register addresses.
- The values are tied to GC 11.0.0 hardware. Reusing them for a different ASIC revision risks programming the wrong fields even if register names appear similar.
- The chunk's address-block markers (`gc_rlcsdec`, `gc_pfvfdec_rlc`, `gc_pwrdec`) are comments, not C symbols, but they preserve the hardware block grouping used by generated register documentation and by human readers.

## Risks

- The chunk begins and ends inside logical register groups. `RLC_SPP_INFLIGHT_RD_ADDR` starts immediately before the requested range, and `ICG_GL1C_CLK_CTRL` continues after the requested range; a merged per-file report must join neighboring chunk findings before claiming complete coverage.
- Because these are untyped preprocessor constants, incorrect consumers can combine a mask with the wrong register without compile-time protection.
- Several similarly named registers exist in multiple domains, for example `RLC_SAFE_MODE`, `RLC_RLCV_SAFE_MODE`, `RLC_SMU_SAFE_MODE`, RLCP versus XT doorbell registers, and common status fields in both `RLC_GPM_STAT` and `RLC_RLCS_GPM_STAT`. Copy/paste use of the wrong prefix would be hard to detect statically.
- Some field names appear generated directly from hardware specs, including spelling/case irregularities such as `DYMANIC_WGP_STATUS_CHANGED` and `CMP_power_status`. Code search and generated comparisons must preserve exact macro names.
- Reserved masks occupy broad bit ranges in many control registers. Read-modify-write logic in consumers must avoid unintentionally changing reserved bits.
- The clock-gating override masks in `gc_pwrdec` can affect power/performance/stability if used incorrectly; this header itself does not encode valid programming sequences or reset defaults.

## Unresolved Cross-Chunk References

- Previous chunk context is needed for the start of `RLC_SPP_INFLIGHT_RD_ADDR` and earlier SPP threshold/register definitions.
- Next chunk context is needed to finish `ICG_GL1C_CLK_CTRL`; line 37579 defines only `GLOBAL_CLK_OVERRIDE_MASK`, with the remaining masks following after the requested range.
- Whole-file context is needed to identify include guards, generated-file provenance comments, companion offset headers, and any earlier/later address blocks outside this slice.
- Runtime semantics for safe-mode handshakes, SMU/RLC command sequencing, IMU bootload/RAM handshakes, residency counter programming, IH client handling, and clock-gating override policy must be resolved from AMDGPU driver source files that include this header.


### chunk_bf615a1d3469_0016 lines 37580-40159

# Chunk Research: chunk_bf615a1d3469_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`  
Line range: 37580-40159

## Scope

This chunk is part of a generated AMD GC 11.0.0 register bitfield mask header. It exposes preprocessor constants for register field shifts and masks. There are no C functions, structs, enums, storage objects, include directives, or executable control flow in this range. The public surface is the macro namespace consumed by AMDGPU register access code elsewhere.

The chunk starts inside the `ICG_GL1C_CLK_CTRL` definition: only the trailing mask macros for that register are visible here. It ends inside `HW_LUT_UPDATE_STATUS`: the visible portion includes shifts and masks through `UPDATE_TABLE_4_ERROR_STEP`, but not the table 5 masks.

## APIs And Macro Groups

The API pattern is consistent:

- `<REGISTER>__<FIELD>__SHIFT` gives a bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the already shifted mask value.
- Full-width data/status registers usually expose a single field at shift `0x0` with mask `0xFFFFFFFFL`.
- Register group comments such as `//RLC_GPU_IOV_CFG_REG1` and `// addressBlock: ...` partition generated hardware address blocks.

Major macro groups visible in this chunk:

- Clock gating and clock override masks for `ICG_GL1C_CLK_CTRL`, `ICG_GL1A_CTRL`, `ICG_CHA_CTRL`, `GUS_ICG_CTRL`, `CGTT_PH_CLK_CTRL0..3`, `GFX_ICG_GL2C_CTRL`, `GFX_ICG_GL2C_CTRL1`, `ICG_LDS_CLK_CTRL`, `ICG_CHC_CLK_CTRL`, and `ICG_CHCG_CLK_CTRL`.
- `gc_hypdec` registers covering graphics pipe priority, GRBM save/restore select/data registers, IOV virtual function enable/config/status registers, RLC timers, doorbell status set/clear, VF masks, hypervisor semaphores, RLC clock controls, PACE interrupt/timer state, RLC/SMU responses, microcode address/data ports, scratch ports, RLC IRAM/DRAM access ports, GL2/GL1/CH pipe steering, user-visible shader/primitive/RB/RMI/TCC/rate configuration, and SDMA0..7 status/busy mirrors.
- `gc_pspdec` registers covering CP/MES/MEC/GFX RS64 debug-memory index address/data ports, PSP debug registers, GRBM security/CAM registers, and an RLC firewall violation address field.
- `gc_gfx_imu_gfx_imudec` registers covering IMU C2P message registers 0..47, access control, MP1/RLC mutexes, RLC command/data/status exchange, GFXOFF and clock/power status, SOC request address/data, VF/QOS control, telemetry, scratch registers, timestamp/GTS offsets, IMU interrupt masks/levels/edges/priorities/status, IH controls, SMUIO VID change control, IMU clock/bypass controls, doorbell/fence controls, RLC throttle/reset/override controls, DPM counters, RLC RAM index/address/data, program counter, core reset/stall/status, power/reset/isolation controls, timer0..2 controls/compare/value registers, fuse control, data RAM access, and GFX IH gasket control.
- `gc_gfx_imu_gfx_imu_pspdec` exposes IMU instruction RAM address/data access macros.
- `gccacind` exposes GC CAC identity/control and many CAC accumulator registers for CP, EA, UTCL2 router/VML2/walker, GDS, GE, PMM, GL2C, PH, SDMA, CHC, GUS, and RLC blocks.
- LUT and counter registers at the end define release/stall/power-break transition pattern tables, fixed pattern performance counters 1..10, and the beginning of `HW_LUT_UPDATE_STATUS`.

## Control Flow

There is no runtime control flow in this header slice. Compile-time consumers combine these constants with register read/modify/write helpers, typically by shifting a value by the `__SHIFT` macro and masking with the corresponding `_MASK` macro. The only ordering implied by the file is declaration order from the register generator and address-block comments; it does not impose execution order.

## State Model

This chunk models hardware register state, not software-owned memory:

- Clock override fields represent software-visible controls for internal clock gating overrides and delay/hysteresis parameters.
- RLC/GPU IOV fields represent virtualization state: VF masks/enables, busy/status words, scheduler block metadata, doorbell status, function IDs, interrupt force/disable/status, and firmware/microcode access windows.
- Pipe steering and user configuration fields describe hardware topology and disable/redundancy state for pipes, shader arrays, RB backends, RMI, TCC, and shader rate.
- IMU fields represent mailbox messages, interrupt controller state, RLC/IMU handshakes, GFXOFF permissions, telemetry FIFO/sample state, SOC access requests, reset/isolation controls, timers, RAM access windows, and fault/status bits.
- CAC accumulator fields are mostly full-width counters or status accumulators for many GC sub-blocks.
- LUT fields encode transition pattern entries for stall/release/power-break state machines, plus fixed-pattern performance counters and LUT update completion/error status.

Because these are raw bit definitions, semantic state transitions are implemented by hardware and by code outside this header.

## Dependencies

This chunk depends on the surrounding generated register header contract:

- Register address constants are not in this chunk; consumers must pair these shift/mask macros with matching register-offset macros from related `gc_11_0_0_offset.h` or equivalent generated headers.
- Common AMDGPU register helper macros and functions outside this file are expected to consume the masks, such as field extraction, field preparation, and MMIO read/write helpers.
- The correctness of every macro depends on the AMD GC 11.0.0 hardware specification and the generator that emitted this header.
- Address-block boundaries (`gc_hypdec`, `gc_pspdec`, `gc_gfx_imu_gfx_imudec`, `gc_gfx_imu_gfx_imu_pspdec`, `gccacind`) imply dependencies on different hardware decode windows, but this chunk does not define those base addresses.

## Risks

- The chunk begins and ends mid-register. A reviewer looking only at this slice can miss the `ICG_GL1C_CLK_CTRL` shifts before line 37580 and the remaining `HW_LUT_UPDATE_STATUS` masks after line 40159.
- Generated macro names are part of the source API. Renaming, deduplicating, or normalizing case such as `Sch_Block_ID`, `Cpl_RESETn`, or `INTR_n` would break consumers that include this header.
- Several groups are arrays expressed as repeated scalar macros (`GFX_IMU_C2PMSG_0..47`, SDMA status 0..7, timer0..2, CAC accumulators, fixed pattern counters). Manual edits risk off-by-one indexing, copied mask errors, or missing registers.
- Many fields are full-width `0xFFFFFFFFL`; using signed integer types or narrower temporaries in consumer code can produce sign/width bugs on extraction or comparison.
- Reserved and TBD fields are exposed as masks. Consumer code should avoid assigning new semantics to them without hardware documentation.
- Some control fields imply write-one or handshake behavior, such as interrupt clear/force/status, reset, mutex, busy, change-toggle/done-toggle, and RAM-valid fields. The header does not encode access direction, side effects, or sequencing requirements.

## Unresolved Cross-Chunk References

- Lines before 37580 contain the missing beginning of `ICG_GL1C_CLK_CTRL`, including its comment and shift definitions for the masks visible at the start of this chunk.
- Lines after 40159 likely contain the remaining `HW_LUT_UPDATE_STATUS` masks for table 5 and possibly following registers. The visible shifts include table 5 fields, but their masks are not present in this chunk.
- Register offsets, base addresses, and access policies are outside this mask header chunk and must be correlated with generated offset/header files and AMDGPU driver code.
- The higher-level flows that program GFX clock gating, RLC IOV scheduling, IMU firmware/mailbox handling, CAC accounting, and LUT update sequencing are not visible here; only their bitfield vocabulary is present.


### chunk_3c6bf49f4b77_0017 lines 40160-41664

# Chunk Research: chunk_3c6bf49f4b77_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`
Line range: 40160-41664

## Scope

This chunk is the final slice of the generated GFX11/GC 11.0.0 shift-and-mask header. It starts at the tail of `HW_LUT_UPDATE_STATUS`, defines the small `secacind` CAC block, the large `grtavfsind` RTAVFS block, the final `sqind` shader-queue wave/debug block, and closes the header with the file-level `#endif`.

The range is data-only C preprocessor content. It contains no structs, enums, functions, inline helpers, or executable statements. Its public surface is register-field metadata: `__SHIFT` macros identify bit positions and `_MASK` macros identify the corresponding field masks for use with GC register-access helpers and generated register tables.

## APIs And Data Defined

- The chunk contains 1,239 `#define` directives: 618 shift macros and 621 mask macros. The mask count is higher because the first three lines are trailing `HW_LUT_UPDATE_STATUS__UPDATE_TABLE_5_*_MASK` definitions whose matching shifts are in the prior chunk.
- The inherited `HW_LUT_UPDATE_STATUS` tail provides masks for update-table-5 done/error/error-step status bits.
- `secacind` defines `SE_CAC_ID` fields for CAC block/signal selection and `SE_CAC_CNTL` for a 16-bit CAC threshold.
- `grtavfsind` defines `RTAVFS_REG0` through `RTAVFS_REG194`, covering real-time AVFS zone timing, enable bitmaps, voltage/frequency tables, gain/divider controls, PI-loop controls, PSM measurement controls, CPO start/stop windows, CPO enable bitmaps, CPO average dividers, zone-in-use/error status, per-CPO ripple counters, frequency-count overrides, voltage-code status, loop-control/debug stop points, scaled/final CPO results, FSM state, and ripple-count readback.
- The RTAVFS block has several regular generated arrays. `RTAVFS_REG0`-`REG4` provide zone start/stop counters; `REG5`-`REG14` provide two 32-bit enable masks per zone; `REG20`-`REG24` provide per-zone CPO average dividers; `REG54`-`REG117` provide start/stop windows for CPO0-CPO63; `REG122`-`REG185` provide readback ripple counters for CPO0-CPO63.
- `sqind` defines shader queue wave/debug field masks: local busy/debug status, wave active/valid bitmaps, wave mode and status words, trap status, VGPR/LDS allocation, instruction-buffer counters, wave PC, scratch pointers, hardware IDs, POPS packer state, scheduler mode, instruction-buffer status 2, shader-cycle counter, TTMP registers, `M0`, and `EXEC` low/high masks.
- The final `#endif` closes the include guard opened at the top of the file, outside this chunk.

## Control Flow

There is no runtime control flow in this chunk. Consumers include this header together with the matching `gc_11_0_0_offset.h` and use token-pasted macro names to extract or update individual register fields.

Typical consuming flow:

1. GC/GFX/KFD code includes `gc_11_0_0_offset.h` and `gc_11_0_0_sh_mask.h`.
2. A register helper reads a 32-bit MMIO or indexed register value using an offset macro from the companion offset header.
3. The helper applies a field mask and shift from this header to test, extract, clear, or insert a bitfield.
4. The resulting value drives hardware programming, debug capture, scheduler state inspection, trap handling, or power/voltage management behavior.

The chunk therefore affects control flow indirectly. Incorrect bit positions or masks can make later code branch on the wrong busy/status bit, program the wrong RTAVFS control field, misread wave allocation/status state, or write reserved bits.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware register layout and become compile-time data for MMIO field manipulation.
- Hardware state reached through consumers includes RTAVFS voltage/frequency control state, CPO/ripple-counter measurement state, CAC thresholding, SQ wave status/trap/debug state, wave resource allocation metadata, hardware queue/pipe/VM identifiers, scratch/TTMP debug registers, and `EXEC`/`M0` wave context registers.
- Many RTAVFS fields are stateful hardware controls or counters. The same generated pattern distinguishes control bits such as enable/override/run-loop flags from readback fields such as ripple counts, FSM state, voltage-code status, and wave debug status.
- Reserved masks are part of the state contract. Consumers must preserve or avoid reserved fields when doing read-modify-write updates.

## Dependencies

- Direct include users visible in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c`, `amdgpu_amdkfd_gfx_v11.c`, `mes_v11_0.c`, `imu_v11_0.c`, `soc21.c`, `gfxhub_v3_0.c`, `sdma_v6_0.c`, `amdgpu_display.c`, `display/amdgpu_dm/amdgpu_dm_plane.c`, and KFD queue/MQD managers.
- The companion offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_offset.h`; it supplies the register addresses or indexed-register IDs for the field definitions in this file.
- Some consumers also include `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_default.h` for reset/default values.
- Register access depends on AMDGPU/KFD helper infrastructure such as MMIO read/write helpers, indexed-register helpers, and generated `REG_GET_FIELD`/`REG_SET_FIELD`-style macros that combine `reg__field_MASK` and `reg__field__SHIFT`.
- Closely related generated GC headers for other ASIC revisions provide comparison points, but this file is the specific GC 11.0.0 field-layout contract.

## Risks And Invariants

- Numeric fidelity is the central invariant. A one-bit error in a mask or shift can compile cleanly while corrupting register programming or debug interpretation.
- Shift and mask macros must remain paired by exact generated names. Token-pasting helpers depend on the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` spelling.
- This chunk begins in the middle of the `HW_LUT_UPDATE_STATUS` register group. The matching table-5 shift macros are outside this line range, so chunk-local pair checks must treat the first three masks as expected cross-chunk continuations.
- The RTAVFS block is highly repetitive. Copy/paste or generator mistakes in the CPO index embedded in `RTAVFSCPO<n>_*` names can silently point code at the wrong oscillator/counter field even when the masks look regular.
- Several fields intentionally span the full 32-bit word, such as enable bitmaps, TTMP data, scratch data, `M0`, and `EXEC` halves. Width-based linting must not treat every `0xFFFFFFFFL` mask as suspicious.
- Reserved fields are explicitly represented and sometimes occupy most of the word. Consumers should avoid writing arbitrary values into those bits unless the hardware programming sequence documents it.
- The `sqind` wave fields are debug/context-sensitive. Misinterpreting `SQ_WAVE_STATUS`, trap status, allocation fields, or hardware IDs can affect hang dumps, preemption/context-save diagnostics, and KFD debugging.
- The header closes at line 41664. Any generated edit that drops or duplicates this closing `#endif` can break all translation units that include the GC 11.0.0 generated register headers.

## Unresolved Cross-Chunk References

- The preceding chunk contains the start of `HW_LUT_UPDATE_STATUS`, including the missing shifts for the table-5 masks visible at lines 40160-40162.
- The include guard opening, license, and earlier GC register blocks are outside this chunk.
- Absolute register addresses and indexed-register IDs are not present here; they require `gc_11_0_0_offset.h`.
- Reset/default values for relevant fields, when available, require `gc_11_0_0_default.h`.
- Runtime semantics require the consumer code paths in GFX11, MES, KFD, SDMA, GFXHUB, display, and SOC setup files. This chunk only defines field positions and masks.
- The hardware register database or generator that explains RTAVFS register numbering, reserved-bit policy, and ASIC-specific differences is not visible in this source range.

