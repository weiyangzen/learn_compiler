# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_2c590431c941_0001: lines 1-2592
- chunk_3678f98b77bc_0002: lines 2593-5178
- chunk_586f4cf79eba_0003: lines 5179-7651
- chunk_170ac66a80b6_0004: lines 7652-10061
- chunk_1b02e13d5675_0005: lines 10062-12400
- chunk_dd37b62b2187_0006: lines 12401-14902
- chunk_d6a5321c5bd8_0007: lines 14903-17378
- chunk_a12febc292c2_0008: lines 17379-19908
- chunk_61600a1ab1cd_0009: lines 19909-22389
- chunk_4ef3f2deaf7b_0010: lines 22390-24813
- chunk_4427237c9a3f_0011: lines 24814-27466
- chunk_975973d785cd_0012: lines 27467-30105
- chunk_d052ecad6a72_0013: lines 30106-32570
- chunk_73670345c025_0014: lines 32571-35049
- chunk_4630a4750cc4_0015: lines 35050-37460
- chunk_d5c0153418b9_0016: lines 37461-39894
- chunk_2d58671b4fea_0017: lines 39895-42484
- chunk_25896903f627_0018: lines 42485-45170
- chunk_19ee1eaaa7ff_0019: lines 45171-47876
- chunk_b6cfe1c3475c_0020: lines 47877-49396

## Synthesized Findings

### chunk_2c590431c941_0001 lines 1-2592

# Chunk Research: chunk_2c590431c941_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_sh_mask.h`
Line range: 1-2592

## Scope and Role

This chunk is the opening segment of a generated AMD GC 10.3.0 register bitfield header. It covers the license/header guard and the start of the `gc_sdma0_sdma0dec` address block, defining preprocessor constants for SDMA0 register field shifts and masks.

There are no functions, types, storage definitions, or runtime branches in this range. The exported surface is entirely macro API: each register field is represented by a `REGISTER__FIELD__SHIFT` constant and a matching `REGISTER__FIELD_MASK` constant. Consumers combine these constants with MMIO register offsets from companion headers to compose, extract, and validate SDMA register values.

The visible chunk covers global SDMA0 decode/control/status registers, UTCL1 and XNACK/page/invalidation controls, clock/power/error/status registers, and queue-specific register families for `GFX`, `PAGE`, and `RLC0` through the beginning of `RLC6`. The line range ends inside the `SDMA0_RLC6_WATERMARK` definition group, so the final register family is incomplete in this chunk.

## Visible APIs

- Header guard API: `_gc_10_3_0_SH_MASK_HEADER` encloses this generated macro header.
- Macro naming contract: visible definitions follow `SDMA0_<REGISTER>__<FIELD>__SHIFT` and `SDMA0_<REGISTER>__<FIELD>_MASK`. This is the stable API consumed by AMDGPU register programming code and generated register helper macros.
- Full-width data fields are exposed for registers such as `SDMA0_DEC_START`, `SDMA0_GLOBAL_TIMESTAMP_LO/HI`, `SDMA0_PROGRAM`, `SDMA0_UCODE_CHECKSUM`, dummy registers, scratch data, interrupt status, and address low/high payload registers.
- SDMA0 global control macros include power management, clock control, command/control interrupts, chicken bits, address configuration, page/gateway controls, EDC/ECC controls, atomic controls, TLB/GCR command sizing and credits, tiling config, timestamp capture, queue reset requests, and status/idle reporting.
- UTCL1-related APIs define read/write status FIFO bits, watermarks, invalidation request controls, XNACK address/vector reporting, timeout limits, page request attributes, and relaxed-ordering LUT fields.
- Queue register APIs are repeated across `SDMA0_GFX_*`, `SDMA0_PAGE_*`, and `SDMA0_RLC0_*` through `SDMA0_RLC6_*` prefixes. Each queue family has ring buffer, indirect buffer, doorbell, context status, watermark, CSA address, preempt, AQL, minor pointer update, and mid-command data/control bitfield masks.

## Register Families and State Represented

- Decode and timestamp state: `DEC_START`, global timestamp low/high, and `PROGRAM` expose simple 32-bit values used to start or inspect SDMA decode/microcode-visible state.
- Power and clock state: `PG_CNTL`, `PG_CTX_*`, `POWER_CNTL`, `CLK_CTRL`, and `CLOCK_GATING_REG` describe power-gating command/status, context address/VMID, memory override, dynamic clock gating overrides, soft overrides, and clock-gate status bits.
- SDMA engine control: `SDMA0_CNTL`, `CHICKEN_BITS`, `CHICKEN_BITS_2`, `RD_BURST_CNTL`, `HBM_PAGE_CONFIG`, `RELAX_ORDERING_LUT`, and `CRD_CNTL` expose execution, preemption, page interrupts, context switching, copy efficiency, burst/watermark, relaxed ordering, and credit-tuning fields.
- Idle and fault status: `STATUS_REG`, `STATUS1_REG`, `STATUS2_REG`, `STATUS3_REG`, `STATUS4_REG`, and `STATUS5_REG` expose fine-grained SDMA pipeline idle/full/stall/fault indicators, command op status, active queue ID, SR-IOV activity flags, outstanding operations, and queue-enable status.
- Error and reliability state: `EDC_CONFIG`, `EDC_COUNTER`, `EDC_COUNTER_CLEAR`, `ERROR_LOG`, `EA_DBIT_ADDR_*`, and related status fields describe ECC/EDC enablement, single/double error reporting, clearing, and fault address/index visibility.
- Address and translation state: `GB_ADDR_CONFIG`, `GB_ADDR_CONFIG_READ`, physical address low/high, UTCL1 control/status, UTCL1 invalidation registers, XNACK registers, page attributes, hole address registers, TLB/GCR control, and tiling config define SDMA's view of GPU memory layout and translation behavior.
- Queue state: `GFX`, `PAGE`, and `RLCn` queue families define per-queue ring buffer base/read/write pointers, writeback addresses, write-pointer polling, IB pointers/base/size, skip counts, context status, doorbells, doorbell logs, watermarks, CSA addresses, preempt control, AQL settings, and mid-command snapshot storage.

## Control Flow and Usage Pattern

- This header has no executable control flow. Its practical control flow is compile-time inclusion by AMDGPU driver code that writes or reads SDMA registers.
- The usual write pattern is: mask an input field value to the field width, shift it by `__SHIFT`, clear the destination register bits with the inverse `MASK`, then OR the shifted value into the register value before an MMIO write.
- The usual read pattern is: read the register, apply `FIELD_MASK`, then shift right by `FIELD__SHIFT` to obtain the decoded field value.
- Multi-register address programming is visible in repeated low/high address pairs. Some low address masks imply alignment constraints: for example several ring-buffer writeback, CSA, and doorbell offset low fields start at bit 2, while indirect buffer base low fields start at bit 5.
- Queue programming follows a repeated sequence implied by the macro groups: configure ring buffer base and size, configure read-pointer writeback and polling addresses, configure IB base/size/control, enable doorbell/AQL/preemption settings, and observe context/status/watermark fields.
- Status and fault handling is read-heavy: status masks expose idle, FIFO full/empty, page fault/null, XNACK timeout, outstanding request, and queue selection bits for polling, diagnostics, and recovery logic.

## Dependencies

- This header depends only on the C preprocessor and integer literal semantics. It intentionally contains no includes in this chunk.
- Meaningful use depends on companion AMD register address headers for GC 10.3.0, typically files that define the register offsets corresponding to these mask/shift names.
- Runtime consumers depend on AMDGPU MMIO helpers and register composition helpers elsewhere in the driver, such as code that reads/writes SDMA registers and uses generated `REG_SET_FIELD`-style macros.
- The macro values are hardware ABI data. Correctness depends on the upstream generated register database matching the GC 10.3.0 SDMA0 hardware block.
- Later chunks of the same file are required for the rest of SDMA0 queue families and likely additional address blocks. This chunk alone does not define the full header.

## Risks and Invariants

- The mask/shift pairs must remain paired exactly. A stale shift with a newer mask, or a mask copied from a sibling queue/register with a different layout, would silently program the wrong hardware bits.
- Many masks use high bits such as `0x80000000L` and full-width `0xFFFFFFFFL`. The `L` suffix can be signed on 32-bit long targets; consumers should operate with the driver's expected unsigned register types to avoid sign-extension surprises in intermediate expressions.
- Several fields are reserved but still named and masked. Treating reserved fields as freely programmable may violate hardware requirements; consumers should preserve reserved bits unless hardware documentation says otherwise.
- Repeated queue families are highly regular but not type-checked. A caller can accidentally combine an `SDMA0_RLC3_*` mask with an `SDMA0_RLC4_*` register offset and still compile.
- Address fields encode alignment by omitting low bits from masks. Writing unaligned addresses will truncate or drop low bits when standard mask/shift helpers are used.
- Full-width masks provide no range checking. Callers composing values into registers with multiple fields need to clear and mask explicitly; raw OR operations can leak bits across neighboring fields.
- Status registers include write-sensitive-looking names near control fields. Without the companion register access semantics, this chunk alone cannot distinguish read-only, write-1-to-clear, sticky, or destructive-read bits.
- The chunk ends inside `SDMA0_RLC6_WATERMARK`, so any analysis or generated tooling that assumes every `//REGISTER` marker has a complete shift/mask set within this chunk would misclassify the boundary.

## Unresolved Cross-Chunk References

- `SDMA0_RLC6_WATERMARK` starts before line 2592 and continues after the requested line range. The complete `RLC6` queue family, including later doorbell/CSA/preempt/AQL/mid-command registers, must be resolved in the next chunk.
- The rest of `gc_10_3_0_sh_mask.h` likely contains additional SDMA0 queues, SDMA1 or other GC block masks, and the closing header guard. Those are outside this chunk.
- Companion register offset definitions are not visible here, so this chunk cannot map masks to absolute MMIO addresses or register index spaces.
- The generated source of truth for these masks is not visible. Any regeneration rules, hardware version deltas, or validation scripts must be researched elsewhere.
- Runtime call sites are outside this file. This chunk shows what fields exist, but not which driver paths initialize SDMA queues, handle page faults/XNACKs, set clock gating, or perform reset/recovery.


### chunk_3678f98b77bc_0002 lines 2593-5178

# Chunk Research: chunk_3678f98b77bc_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_sh_mask.h`
Line range: 2593-5178

## Scope

This chunk is a generated AMD GC 10.3.0 register shift/mask header slice. It contains only preprocessor constants and register grouping comments: 2,125 `#define`s in the requested range, split into 1,064 `__SHIFT` constants and 1,061 `_MASK` constants. There are no functions, types, executable statements, include directives, or local conditionals.

The range starts inside `SDMA0_RLC6_CONTEXT_STATUS`, so only the final three mask definitions for that register are visible before the next group starts at `SDMA0_RLC6_DOORBELL`. It then completes the tail of SDMA0 RLC6, all visible SDMA0 RLC7 queue field metadata, the `gc_sdma1_sdma1dec` address-block marker, SDMA1 global/control/status/UTCL1 metadata, SDMA1 GFX and PAGE queue metadata, and SDMA1 RLC0 through RLC4 queue metadata. The range ends inside `SDMA1_RLC5_RB_CNTL`, after the first six shift definitions for that register; its remaining shifts and masks continue after line 5178.

## APIs And Data Contract

The API surface is the macro namespace consumed by AMDGPU register helper code. Each hardware field is exposed as paired constants:

- `REGISTER__FIELD__SHIFT`: the low bit of `FIELD` within `REGISTER`.
- `REGISTER__FIELD_MASK`: the already-positioned bit mask for `FIELD`.

Representative families in this chunk include `SDMA1_CNTL__AUTO_CTXSW_ENABLE__SHIFT`/`_MASK`, `SDMA1_STATUS_REG__MC_WR_IDLE__SHIFT`/`_MASK`, `SDMA1_UTCL1_INV0__GPUVM_INV_MODE__SHIFT`/`_MASK`, and repeated queue fields such as `SDMA1_RLC3_RB_CNTL__RB_ENABLE__SHIFT`/`_MASK`.

Consumers are expected to use token-pasting helpers such as AMD `REG_SET`, `REG_GET`, `REG_FIELD_VALUE`, or similar macros that derive shift and mask names from a register token and a field token. This makes the textual naming contract as important as the numeric values: changing a macro name breaks helper expansion, while changing a value can silently pack or decode the wrong hardware bits.

## Register Families Covered

The first visible section finishes SDMA0 RLC6 and then defines SDMA0 RLC7 queue metadata:

- `SDMA0_RLC6_*` tail fields cover context status masks, doorbell enable/capture state, write-pointer update status, doorbell log data, outstanding read/write watermarks, doorbell offset, context-save-area address, IB preempt/subremain state, write-pointer polling address, AQL control, minor pointer update, and mid-command data/control fields.
- `SDMA0_RLC7_*` is a complete queue-register pattern covering ring-buffer control/base/read/write pointers, write-pointer polling, read-pointer writeback address, IB control/base/size/offset, skip count, context status, doorbell, status/log, watermarks, CSA address, preempt, AQL, minor pointer update, and mid-command state.

The central SDMA1 decoder/control section starts at the `gc_sdma1_sdma1dec` marker and covers:

- SDMA1 decoder start and global timestamp registers.
- Power, clock, and general SDMA control registers including context switching, command execution, trap enable, halt/freeze, power-gating, and clock-gating bits.
- Addressing and memory layout metadata such as global byte address configuration, tiling configuration, physical address low/high fields, hole address fields, and HBM page configuration.
- Status and diagnostic registers: `STATUS_REG`, `STATUS1_REG`, `STATUS2_REG`, `STATUS3_REG`, `STATUS4_REG`, `STATUS5_REG`, AQL status, error log, EDC counters, scratch RAM, timestamp control, queue-reset request, and dummy/public debug registers.
- Atomic, burst, credit, and relaxed-ordering controls.

The UTCL1 section defines SDMA1 translation-cache and invalidation metadata:

- `SDMA1_UTCL1_CNTL` and `SDMA1_UTCL1_WATERMK` configure redo behavior, response mode, invalidation forcing, request credits, and request/invalidation/XNACK watermarks.
- `SDMA1_UTCL1_RD_STATUS` and `SDMA1_UTCL1_WR_STATUS` expose FIFO empty/full state, page fault/null state, L2 idle state, merge state, XNACK timeout, DCC page status, atomic/write-specific status, and related status flags.
- `SDMA1_UTCL1_INV0/1/2` describe GPUVM/CPF invalidation request controls, invalidation address low, VMID vector, pending count, invalidation mode, tag, and heavy/from-CPF status.
- `SDMA1_UTCL1_RD_XNACK*`, `WR_XNACK*`, `TIMEOUT`, and `PAGE` expose XNACK address/vector/VMID fields, read/write XNACK limits, VM hold controls, request type, and page address fields.

The later queue sections repeat the same SDMA queue register schema for `SDMA1_GFX`, `SDMA1_PAGE`, and `SDMA1_RLC0` through `SDMA1_RLC4`, then begin `SDMA1_RLC5_RB_CNTL`. Each complete queue family includes ring-buffer control, base, read/write pointers, write-pointer polling, IB control/base/size/offset, context status, doorbell, status/log, watermarks, CSA address, preemption, AQL control, minor pointer update, and mid-command data/control fields.

## Control Flow

There is no local control flow. Runtime behavior emerges when other driver code includes this header and uses these constants to read, write, or modify SDMA hardware registers.

Typical external flow is:

1. Driver code chooses an SDMA engine and queue/register block, such as SDMA1 GFX, PAGE, or RLC queue state.
2. A register helper expands a register/field token into the corresponding `__SHIFT` and `_MASK` macros from this file.
3. The helper composes a register value or extracts a field by applying the mask and shift.
4. Hardware state changes or status is observed through MMIO/indirect register access defined outside this chunk.

This chunk does not encode ordering constraints, polling loops, timeout policy, reset sequencing, interrupt handling, or lock ownership. Those rules must live in SDMA driver code or hardware programming guides.

## State And Semantics

The state modeled here is hardware register layout, not software storage. The macros define bit positions for SDMA ring buffers, indirect buffers, doorbells, write-pointer polling, AQL packets, mid-command preemption restore data, context switching, power/clock controls, UTCL1 translation/invalidation state, EDC/error counters, and queue reset/status reporting.

Several field patterns imply stateful hardware side effects when written by consumers:

- `RB_ENABLE`, `RB_SIZE`, `RB_SWAP_ENABLE`, `RB_PRIV`, `RB_VMID`, and `RPTR_WRITEBACK_*` configure queue ring-buffer operation and read-pointer writeback.
- `IB_ENABLE`, `IB_SWAP_ENABLE`, `SWITCH_INSIDE_IB`, `CMD_VMID`, `IB_BASE_*`, `IB_SIZE`, `IB_RPTR`, and `IB_OFFSET` describe indirect-buffer execution state.
- `DOORBELL__ENABLE`, `DOORBELL__CAPTURED`, `DOORBELL_OFFSET`, and `STATUS__WPTR_UPDATE_*` participate in host-to-GPU queue update signaling.
- `CONTEXT_STATUS` and `PREEMPT` fields expose or request context switch, idle, exception, preempted, and preempt-disable state.
- `FREEZE`, `F32_CNTL`, `POWER_CNTL`, `CLK_CTRL`, and `CLOCK_GATING_REG` fields affect execution, firmware processor control, and power/clock behavior.
- `UTCL1_*` fields affect GPU virtual-memory invalidation, redo/XNACK handling, page-fault reporting, request watermarks, and VMID-scoped invalidation.
- `EDC_*`, `ERROR_LOG`, `STATUS*`, and `QUEUE_RESET_REQ` fields are diagnostic or recovery-related and may be sticky, self-clearing, or write-one-to-clear depending on definitions outside this header.

The mask values are already shifted. Consumers must not shift the mask again, and they must ensure input values are range-limited before shifting into the masked position. This header does not provide validation.

## Dependencies

This chunk depends on the surrounding generated header for the include guard, license, and earlier/later portions of split register groups. It also depends on paired GC 10.3.0 register address headers that define the actual register offsets or indices; this file only defines field positions and masks.

Visible or likely consumers include AMDGPU SDMA, queue-management, reset, VM/TLB invalidation, and diagnostic code that includes GC 10.3.0 ASIC register headers. The macro naming convention is tied to common AMD register helper infrastructure that token-pastes register and field names into `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.

The SDMA1 queue families mirror earlier SDMA0 queue families, so cross-engine code may assume equivalent field names after substituting `SDMA0`/`SDMA1` and queue prefixes such as `GFX`, `PAGE`, and `RLCn`. That equivalence is generated here but the code that relies on it is outside the chunk.

## Risks And Edge Cases

- The first lines are a partial register group. `SDMA0_RLC6_CONTEXT_STATUS` shift definitions and earlier masks are in the previous chunk, so a chunk-local merge cannot reconstruct that full register entry.
- The final lines are also partial. `SDMA1_RLC5_RB_CNTL` begins at line 5172 but only six shift definitions are included before the range ends; remaining shifts and all masks are in the next chunk.
- Generated shift/mask pairs have no local consistency checks. A wrong shift, mask, or field name can compile successfully while causing incorrect MMIO bit packing.
- Several fields control queue enablement, preemption, VM invalidation, clock/power gating, and reset behavior. Misuse in consumer code can hang an SDMA queue, lose write-pointer updates, break VM invalidation ordering, or hide fault status.
- Reserved and diagnostic fields are exposed as plain masks. The header does not say whether reserved bits must be preserved, written as zero, or ignored.
- Status fields such as idle, fault, timeout, queue reset, EDC counter, and error-log bits may have read-clear or write-one-to-clear behavior not encoded here. Correct access semantics require external register documentation or existing driver access patterns.
- Repeated queue schemas are easy to confuse. Accidentally mixing `SDMA1_GFX_*`, `SDMA1_PAGE_*`, and `SDMA1_RLCn_*` macros can target a structurally similar but semantically different queue.
- Address fields often mask alignment bits, for example low address fields shifted by 2 or 5. Consumers must supply addresses with the required hardware alignment.

## Unresolved Cross-Chunk References

- The previous chunk is needed to complete `SDMA0_RLC6_CONTEXT_STATUS`, including its register comment and shift definitions for `SELECTED`, `IDLE`, `EXPIRED`, `EXCEPTION`, `CTXSW_ABLE`, `CTXSW_READY`, `PREEMPTED`, and `PREEMPT_DISABLE`.
- The next chunk is needed to complete `SDMA1_RLC5_RB_CNTL`, including later shift definitions and all masks for that register.
- Address definitions for every register named here are outside this shift/mask chunk, likely in the paired GC 10.3.0 offset/header files.
- Runtime users of these fields are outside the chunk. Sequencing for SDMA queue setup, doorbell programming, VM invalidation, reset, freeze/preempt handling, and EDC/error recovery cannot be proven from this header slice alone.
- The generator or hardware register specification that produced this file is not visible, so semantic interpretation beyond names, shifts, and masks remains externally defined.


### chunk_586f4cf79eba_0003 lines 5179-7651

# Chunk Research: chunk_586f4cf79eba_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_sh_mask.h`  
Line range: 5179-7651

## Scope

This chunk is a generated AMD GC 10.3.0 register shift/mask header slice. It contains C preprocessor constants only: `#define` macros for bit-field shifts and masks, with register-comment separators and address-block comments. There are no functions, structs, enums, includes, runtime branches, locks, allocations, or mutable software state in this range.

The range starts inside `SDMA1_RLC5_RB_CNTL`, after the first shifts for that register were defined in the previous chunk. It then completes most of the `SDMA1_RLC5` register group, covers the full repeated `SDMA1_RLC6` and `SDMA1_RLC7` RLC ring/IB/context groups, transitions into `gc_grbmdec`, covers a large `gc_cpdec` command-processor diagnostics/control block, and ends in `gc_padec` during `PA_SC_BINNER_EVENT_CNTL_3`. The final register is cut off before its last three masks.

Within lines 5179-7651, the slice contains 2,161 `#define` directives: 1,079 `__SHIFT` macros and 1,082 `_MASK` macros.

## APIs And Data Defined

The API surface is the generated macro namespace:

- `<REGISTER>__<FIELD>__SHIFT` gives the least-significant bit position for a field.
- `<REGISTER>__<FIELD>_MASK` gives the bit mask for the field.
- Consumers pair these symbols with matching register offsets from `gc_10_3_0_offset.h`, typically through AMDGPU register helper macros and read/modify/write sequences.

Major groups visible in this chunk:

- `SDMA1_RLC5_*`, `SDMA1_RLC6_*`, and `SDMA1_RLC7_*`: ring buffer control/base/read pointer/write pointer, write-pointer polling, read-pointer writeback address, indirect-buffer control/base/offset/size, skip count, context status, doorbell state/log/offset, watermark, CSA address, IB sub-remaining size, preemption, dummy register, AQL control, minor pointer update, and `MIDCMD_DATA0` through `MIDCMD_DATA10` plus `MIDCMD_CNTL`.
- `GRBM_*` under `gc_grbmdec`: read timeout and read-error reporting, skew control, global and per-shader-engine busy/clean status, soft reset bits, graphics clock enable and idle wait controls, read/write error attribution, interrupt control, trap registers, DSM bypass, chip revision, queue targeting via `GRBM_GFX_CNTL`, IH credit, power halt controls, UTCL2 invalidation ranges, fence ranges, scratch registers, and async VF violation data.
- `CP_*` under `gc_cpdec`: CPC/CPF status, busy, and stalled-state diagnostics; command processor busy/stat summaries; MEC/ME control and halt/step/reset/instruction-cache invalidation fields; context status; ROQ/STQ/MEQ/CEQ thresholds, availability, and read/write pointer status; command-index/data access; header/instruction-pointer dumps; GRBM free counts; scratch index/data; privilege violation address and debug interrupt assertion bits.
- `VGT_*`, `IA_*`, `WD_*`, `GE_*`, `CC_GC_*`, `GC_USER_*`, and `GFX_PIPE_CONTROL` under `gc_padec`: cache invalidation behavior, ring sizes, tessellation/offchip parameters, transform-feedback base, FIFO depths, vertex reuse, latency controls, UTCL1 status/control, work distributor busy/QoS/configuration, shader-array disable/configuration, graphics pipeline control, primitive type/control, DMA LS/HS config, streamout delay, and WD buffer resources.
- `PA_*` tail of `gc_padec`: clipper/screen/raster-related status and enhancement fields, scan converter FIFO depth, trap-screen non-privileged write locks, forced end-of-vector counters, and binner event control maps for event-to-binning behavior.

## Control Flow

There is no runtime control flow in this chunk. The operational pattern is compile-time macro expansion:

1. Driver code includes `gc_10_3_0_offset.h` and `gc_10_3_0_sh_mask.h`.
2. Code selects an `mm*` register offset and uses `__SHIFT`/`_MASK` constants to build or decode a 32-bit register value.
3. Runtime AMDGPU helpers issue MMIO reads/writes or indexed register accesses outside this header.

The control semantics implied by field names, such as halting ME/MEC engines, resetting pipes, invalidating caches, polling write pointers, acknowledging doorbells, or triggering binner event behavior, are not implemented here. This header only defines bit positions.

## State And Data Effects

This file slice has no direct state effects: it does not read memory, write memory, perform MMIO, allocate objects, or define variables. It describes hardware state that other code may manipulate.

Important hardware-state categories modeled here:

- SDMA RLC queue state: ring enable/size/VMID/privilege, base addresses, read/write pointers, writeback and polling addresses, indirect-buffer control, doorbell capture/logging, context idle/expired/exception/preempted status, AQL packet sizing, mid-command saved data, and preemption control.
- GRBM global graphics state: overall and per-SE busy/clean flags, request-pending flags from SDMA/RLC/CP/TA/TCP/SPI/SC/PA/DB/CB paths, soft-reset targets, clock/power controls, read/write error source attribution, trap data, scratch registers, and virtualization violation fields.
- CP command pipeline state: MEC/CPC/CPF busy and stall attribution, queue availability/thresholds, ROQ/STQ/MEQ/CEQ pointer status, ME/MEC halt/step/reset controls, instruction-cache invalidation, context counts, command-index/data windows, and privilege/debug interrupt reporting.
- PA/VGT/WD/GE geometry and raster state: cache invalidation policy, tessellation/offchip buffer settings, draw/primitive DMA control, FIFO depths, UTCL1 fault/retry/PRT state, shader-array disable/configuration, work-distributor busy flags, and PA clipper/binner/scanner event controls.

Most fields are 32-bit register subfields. Some are single-bit flags, while others are multi-bit counters, selectors, sizes, IDs, thresholds, addresses, or packed event-control values. The header does not encode reset values, legal enumerations, read/write permissions, write-one-to-clear behavior, timing constraints, or reserved-bit preservation rules.

## Dependencies

- Matching register offsets are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h`; examples include `mmSDMA1_RLC5_RB_CNTL` at `0x08e8`, `mmSDMA1_RLC6_RB_CNTL` at `0x0940`, `mmSDMA1_RLC7_RB_CNTL` at `0x0998`, `mmGRBM_STATUS2` at `0x0da2`, `mmCP_CPC_STATUS` at `0x0e24`, `mmVGT_CACHE_INVALIDATION` at `0x0fc0`, and `mmPA_SC_BINNER_EVENT_CNTL_0` at `0x106c`.
- Reset/default values, where available, are expected in the sibling `gc_10_3_0_default.h` header rather than this shift/mask header.
- Direct include sites found in this tree are `amdgpu_amdkfd_gfx_v10_3.c`, `amdgpu_sdma.c`, `gfxhub_v2_1.c`, `sdma_v5_2.c`, and `pm/swsmu/smu11/vangogh_ppt.c`.
- Runtime behavior depends on AMDGPU register access helpers and IP-specific code in SDMA, GFXHUB, AMDKFD, and SMU paths. This chunk does not show those callers' sequencing.
- Sibling generated headers for other GC/IP versions contain homologous names but are separate hardware contracts; masks should not be copied across versions without confirming the target offset/mask set.

## Risks And Invariants

- Numeric fidelity is the main invariant. A single wrong shift or mask can program the wrong queue, reset bit, cache-invalidation mode, busy/status bit, privilege-violation field, or binner event selector.
- Chunk boundaries are not register-aligned. `SDMA1_RLC5_RB_CNTL` begins before line 5179, and `PA_SC_BINNER_EVENT_CNTL_3` continues after line 7651.
- Prefixes carry hardware meaning. `SDMA1_RLC5`, `SDMA1_RLC6`, and `SDMA1_RLC7` are repeated queue contexts; `GRBM`, `CP_CPC`, `CP_CPF`, `VGT`, `WD`, `GE`, and `PA_SC` target different blocks and should not be normalized together.
- Reserved fields such as `RESERVED_0`, `RESERVED_9`, `RESERVED_35`, and `RESERVED_50` are still generated API tokens. Runtime code should normally preserve reserved bits unless an authoritative sequence states otherwise.
- Some generated names contain hardware spelling quirks, such as `SEMAPOHRE`. These are part of the public macro contract and should not be spelling-corrected casually.
- Several fields imply side effects by name, including `SOFT_RESET`, `HALT`, `STEP`, `INVALIDATE_ICACHE`, `IB_PREEMPT`, `CACHE_FLUSH`, `RESET_*`, and `*_INT_ENABLE`. The side effects occur only when downstream code writes the associated registers.
- Status and control registers are interleaved. Consumers must distinguish read-only status fields, writable control fields, sticky error fields, and self-clearing controls from external documentation or consuming code; the header provides no access metadata.
- Multiple fields represent addresses or aligned offsets with low bits omitted, for example SDMA/IB/CSA/poll addresses and GRBM trap/invalidation ranges. Callers must shift and align values according to the masks, not treat all `ADDR` or `OFFSET` fields as raw byte addresses.

## Unresolved Cross-Chunk References

- Previous chunk: the first `SDMA1_RLC5_RB_CNTL` fields are outside this range, including at least `RB_ENABLE`, `RB_SIZE`, `RB_SWAP_ENABLE`, `RPTR_WRITEBACK_ENABLE`, `RPTR_WRITEBACK_SWAP_ENABLE`, and `RPTR_WRITEBACK_TIMER` shifts.
- Previous chunk: earlier `SDMA1_RLC0` through `SDMA1_RLC4` groups establish the repeated pattern that `SDMA1_RLC5` continues.
- Next chunk: `PA_SC_BINNER_EVENT_CNTL_3__ENABLE_NGG_PIPELINE_MASK`, `PA_SC_BINNER_EVENT_CNTL_3__ENABLE_LEGACY_PIPELINE_MASK`, and `PA_SC_BINNER_EVENT_CNTL_3__DRAW_DONE_MASK` are immediately after this range and are needed to complete the final register.
- Next chunk: later PA/SC binner timeout, performance, and enhancement registers continue the raster/binner control sequence.
- Offset definitions, reset/default values, valid enumerated values, read/write permissions, and the actual SDMA/GRBM/CP/PA programming sequences are outside this chunk.


### chunk_170ac66a80b6_0004 lines 7652-10061

# Chunk Research: chunk_170ac66a80b6_0004

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_sh_mask.h`
Line range: 7652-10061

## Scope

This chunk is a generated AMD GC 10.3.0 register field mask/shift header region. It contains preprocessor constants only: `#define` symbols for bit shifts and bit masks, grouped by register comments and address-block comments. There are no C functions, structs, enums, storage definitions, or executable statements in this range.

The chunk starts inside the tail of `PA_SC_BINNER_EVENT_CNTL_3` and ends inside `CB_HW_CONTROL_4`. Full register interpretation therefore depends on neighboring chunks for the missing leading and trailing fields.

## APIs and Exposed Symbols

The public API surface is the macro namespace exported by this header. Each register field normally has two symbols:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for packing or extracting a field.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the field in a 32-bit register value.

Major groups visible in this chunk:

- PA/SC and PH binner/scanner controls: `PA_SC_BINNER_TIMEOUT_COUNTER`, `PA_SC_BINNER_PERF_CNTL_0..3`, `PA_SC_ENHANCE`, `PA_SC_ENHANCE_1`, `PA_SC_ENHANCE_2`, `PA_SC_ENHANCE_3`, `PA_SC_BINNER_CNTL_OVERRIDE`, `PA_SC_PBB_OVERRIDE_FLAG`, `PA_PH_INTERFACE_FIFO_SIZE`, `PA_PH_ENHANCE`, `PA_SC_BC_WAVE_BREAK`, `PA_SC_FIFO_SIZE`, `PA_SC_IF_FIFO_SIZE`, `PA_SC_PKR_WAVE_TABLE_CNTL`, `PA_SIDEBAND_REQUEST_DELAYS`, `PA_SC_DSM_CNTL`, and `PA_SC_TILE_STEERING_CREST_OVERRIDE`.
- `addressBlock: gc_sqdec`: shader queue and scalar cache registers including `SQ_CONFIG`, `SQC_CONFIG`, `LDS_CONFIG`, `SQ_DSM_CNTL`, `SQ_DSM_CNTL2`, `SQG_UTCL0_CNTL1/2`, `SQG_UTCL0_STATUS`, `SQ_INTERRUPT_*`, `SQ_WATCH0..3_*`, `SQ_THREAD_TRACE_*`, `SQ_IND_*`, `SQ_CMD`, `SQ_TIME_*`, `SQ_LB_*`, `SQ_EDC_*`, `SQ_WREXEC_*`, and `SQC_ICACHE/DCACHE_UTCL0_*`.
- `addressBlock: gc_shsdec`: shader export/interpolator and SPI controls including `SX_DEBUG_1`, `SPI_PS_MAX_WAVE_ID`, `SPI_START_PHASE`, `SPI_GFX_CNTL`, `SPI_DSM_CNTL*`, `SPI_CONFIG_CNTL*`, `SPI_WAVE_LIMIT_CNTL`, `SPI_WF_LIFETIME_*`, `SPI_LB_*`, `SPI_GDS_CREDITS`, `SPI_SX_*`, `SPI_CSQ_WF_ACTIVE_*`, and `SPI_P0/P1_TRAP_SCREEN_*`.
- `addressBlock: gc_tpdec`: texture/TA/TD registers including `TD_STATUS`, `TD_DSM_CNTL*`, `TD_SCRATCH`, `TA_CNTL`, `TA_RESERVED_010C`, `TA_STATUS`, and `TA_SCRATCH`.
- `addressBlock: gc_gdsdec`: global data share configuration, status, protection-fault, EDC, DSM, and watchdog registers including `GDS_CONFIG`, `GDS_CNTL_STATUS`, `GDS_ENHANCE`, `GDS_PROTECTION_FAULT`, `GDS_VM_PROTECTION_FAULT`, `GDS_EDC_*`, `GDS_DSM_CNTL*`, and `GDS_WD_GDS_CSB`.
- `addressBlock: gc_rbdec`: depth/color backend and graphics-bus controls including `DB_DEBUG*`, `DB_*_STUTTER_CONTROL`, `DB_CREDIT_LIMIT`, `DB_WATERMARKS`, `DB_SUBTILE_CONTROL`, `DB_FIFO_DEPTH*`, `DB_LAST_OF_BURST_CONFIG`, `DB_RING_CONTROL`, `DB_RMI_BC_GL2_CACHE_CONTROL`, `DB_EXCEPTION_CONTROL`, `DB_DFSM_*`, `DB_FGCG_*`, `CC_RB_REDUNDANCY`, `CC_RB_BACKEND_DISABLE`, `GB_ADDR_CONFIG`, `GB_BACKEND_MAP`, `GB_GPU_ID`, `CC_RB_DAISY_CHAIN`, `GB_ADDR_CONFIG_READ`, and partial `CB_HW_CONTROL_4`.

## Control Flow

There is no runtime control flow in this chunk. The C preprocessor exposes constant definitions to downstream driver code. Effective control flow is indirect: other compilation units include this header, select register fields by macro name, and use shifts/masks to compose MMIO register values or decode register reads.

The only ordering signal is the file organization:

- PA/SC register definitions continue from a preceding chunk.
- The chunk then transitions through `gc_sqdec`, `gc_shsdec`, `gc_tpdec`, `gc_gdsdec`, and `gc_rbdec` address-block comments.
- The range ends before the complete `CB_HW_CONTROL_4` definition is visible.

## State and Data Model

No mutable state is allocated here. State represented by the macros is hardware register state in the AMD GPU graphics core. The macro values describe 32-bit register fields such as:

- enable/disable feature bits for clock gating, arbitration, wave breaking, cache behavior, stutter behavior, and debug behaviors;
- counters and thresholds for binner performance, wave lifetime, load-balancer counters, EDC counts, FIFO depths, watermarks, and watchdogs;
- fault/status fields for UTCL0, GDS protection faults, VM protection faults, TA status, and depth backend debug status;
- address and mask fields for watchpoints, thread-trace buffers, shader trap-screen base/mask registers, GB/RB topology, and backend mapping.

All constants are integer literal masks or shifts. Masks use an `L` suffix and are intended for bitwise operations against register-sized values.

## Dependencies

Direct dependencies are minimal because this chunk is macro-only:

- It depends on inclusion by C/C++ source or header files that need GC 10.3.0 register field definitions.
- It must stay synchronized with companion generated register offset headers, especially the corresponding `gc_10_3_0_offset.h` or similar files that define register addresses.
- It depends on stable naming conventions shared by AMDGPU helper macros and register-access code: callers typically combine offset symbols with these `__SHIFT` and `_MASK` symbols.
- Semantic correctness depends on AMD GC 10.3.0 hardware documentation or the generator source used to produce this header.

## Risks

- Because the file is generated-style data, manual edits risk silently corrupting hardware programming. A wrong mask or shift can make downstream register writes touch unrelated bits.
- The chunk has many reserved or unused fields (`RSVD`, `RESERVED`, `UNUSED`, spare fields). Driver code should avoid relying on these unless hardware documentation explicitly allows it.
- Several registers expose debug, DSM/error-injection, EDC, cache/TLB invalidation, and clock-gating controls. Misuse by downstream code can affect stability, fault handling, performance, or diagnostics.
- Some masks cover full 32-bit ranges, for example threshold/counter/data fields. Callers must use appropriately sized unsigned operations to avoid sign-extension or truncation surprises.
- Repeated register families such as `SQ_WATCH0..3`, `SPI_WF_LIFETIME_*`, `DB_DEBUG*`, and UTCL0 cache controls invite copy/paste errors in callers because fields are structurally similar but semantically tied to different hardware blocks.
- The start and end boundaries split register definitions, so chunk-local analysis cannot validate completeness for `PA_SC_BINNER_EVENT_CNTL_3` or `CB_HW_CONTROL_4`.

## Unresolved Cross-Chunk References

- Lines before 7652 contain the `PA_SC_BINNER_EVENT_CNTL_3` comment and earlier fields. This chunk only includes the final masks for `ENABLE_NGG_PIPELINE`, `ENABLE_LEGACY_PIPELINE`, and `DRAW_DONE`.
- Line 10062, just outside this chunk, contains `CB_HW_CONTROL_4__FC_QSB_FIFO_DEPTH_MASK`; the matching shift is visible at line 10044, but its mask is outside the requested range.
- Register offsets and actual read/write sites are not present in this chunk. Consumers must be found in other AMDGPU source files and companion offset headers.
- Address-block comments identify `gc_sqdec`, `gc_shsdec`, `gc_tpdec`, `gc_gdsdec`, and `gc_rbdec`, but this chunk does not define the block base addresses.
- Hardware reset defaults, access permissions, side effects, and valid enum values are not encoded by these macros and must come from hardware documentation or generator metadata.


### chunk_1b02e13d5675_0005 lines 10062-12400

# Chunk Research: chunk_1b02e13d5675_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_sh_mask.h`
Line range: 10062-12400

## Scope

This chunk is a generated-style bitfield macro slice from the AMD GC 10.3.0 shader/mask register header. It contains only C preprocessor constants for register field shifts and masks; it has no functions, structs, enums, inline helpers, or executable statements.

The range starts mid-register with `CB_HW_CONTROL_4__FC_QSB_FIFO_DEPTH_MASK` at line 10062. The matching `CB_HW_CONTROL_4__FC_QSB_FIFO_DEPTH__SHIFT` and the rest of `CB_HW_CONTROL_4` are immediately before this chunk. It then covers color-buffer control, GCEA, SPI probe/throttle, RMI, PMM/GCR, UTCL1, GCVM L2, and GCVM context-control bitfields. The range ends inside `GCVM_CONTEXT15_CNTL` after `WRITE_PROTECTION_FAULT_ENABLE_DEFAULT_MASK`; the `EXECUTE_PROTECTION_FAULT_*` masks and the next `GCVM_CONTEXTS_DISABLE` block are outside this requested range.

## APIs And Data Defined

- The public API surface is the macro naming convention `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- These macros are consumed by token-pasting helper APIs such as `REG_FIELD_SHIFT(reg, field)`, `REG_FIELD_MASK(reg, field)`, `REG_SET_FIELD(...)`, and `REG_GET_FIELD(...)` from `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu.h`.
- This chunk defines 2,191 visible `#define` lines: 1,096 shift macros and 1,095 mask macros. The imbalance is caused by chunk boundaries: one `CB_HW_CONTROL_4` mask is included without its preceding shift, while the final `GCVM_CONTEXT15_CNTL` fields include shifts whose final masks continue after line 12400.
- Register names here are field-level companions to the matching GC 10.3.0 offset header, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h`.

Major visible register families:

- Color buffer and render-backend controls: `CB_HW_CONTROL_3`, `CB_HW_CONTROL`, `CB_HW_CONTROL_1`, `CB_HW_CONTROL_2`, `CB_DCC_CONFIG`, `CB_HW_MEM_ARBITER_RD`, `CB_HW_MEM_ARBITER_WR`, `CB_RMI_BC_GL2_CACHE_CONTROL`, stutter latency registers, cache eviction points, and RB redundancy/backend-disable fields.
- GCEA and SPI controls: `GCEA_MISC`, latency sampling, DSM control variants, GL2C XBR credits and max burst, probe controls/maps, error status, `GCEA_MISC2`, `SPI_PQEV_CTRL`, `SPI_EXP_THROTTLE_CTRL`, and `GCEA_RRET_MEM_RESERVE`.
- RMI path controls and status: `RMI_GENERAL_CNTL`, `RMI_GENERAL_CNTL1`, `RMI_GENERAL_STATUS`, subblock status registers, xbar config, probe pop logic, UTCL1/XNACK controls, demux, formatter, scoreboard, clock control, CID mapping, spare fields, and RMI redundancy.
- PMM/GCR and UTCL1 controls: `GCR_GENERAL_CNTL`, `GCR_CMD_STATUS`, `GCR_SPARE`, `PMM_GENERAL_CNTL`, PIO control/data, `UTCL1_CTRL`, `UTCL1_ALOG`, invalidation disable, target disable, and `UTCL1_STATUS`.
- GCVM L2 and fault controls: `GCVM_L2_CNTL*`, dummy-page fault fields, invalidation control, protection fault control/status/address/default-address fields, identity aperture and physical-offset fields, MM group real-time class bits, reserved-CID bank selection, parity controls, GCR control, walker throttle fields, and PTE cache dump controls.
- GCVM context controls: repeated `GCVM_CONTEXT0_CNTL` through the visible portion of `GCVM_CONTEXT15_CNTL`, each describing enable, page-table depth/block size, retry behavior, and per-fault interrupt/default handling fields.

## Control Flow

There is no runtime control flow in this header chunk. Control flow is indirect and compile-time:

1. GC 10.3.0 code includes `gc_10_3_0_offset.h` for register addresses and this `gc_10_3_0_sh_mask.h` file for field layout.
2. Driver code calls helper macros such as `REG_SET_FIELD(tmp, GCVM_L2_CNTL, ENABLE_L2_CACHE, 1)`.
3. Token pasting resolves that call to constants such as `GCVM_L2_CNTL__ENABLE_L2_CACHE_MASK` and `GCVM_L2_CNTL__ENABLE_L2_CACHE__SHIFT`.
4. The helper clears and sets the requested bitfield in a 32-bit register value, which later becomes an MMIO write through the matching `mm...` offset macro.

Concrete consumers visible in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v2_1.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v10_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v5_2.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_sdma.c`, and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/vangogh_ppt.c`.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants define how consumers pack and unpack hardware register fields in 32-bit values.
- Consumer-side state affected by these definitions includes color-buffer cache/control behavior, DCC/CMASK/FMASK policies, render-backend arbitration, RMI/xbar/scoreboard status and control, UTCL1 translation controls, GCR/PMM control, GCVM L2 cache behavior, GCVM invalidation, fault handling, page-table context enablement, and VM protection fault reporting.
- Read-only/status-style fields such as RMI status, UTCL1 status, GCVM L2 status, and protection fault status are decoded through `_MASK` and `__SHIFT` pairs; write/control fields are encoded through the same pairs.
- Repeated `GCVM_CONTEXTn_CNTL` blocks share an almost identical layout. Consumers can reasonably initialize contexts in loops or copy patterns, but the C preprocessor symbols remain distinct per context number.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h` supplies the matching `mm...` register offsets for the register names whose fields are described here.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_default.h` supplies generated default values for the same ASIC family and is included alongside this header by GC/GFXHUB code.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu.h` defines the `REG_FIELD_SHIFT`, `REG_FIELD_MASK`, `REG_SET_FIELD`, and `REG_GET_FIELD` token-pasting macros that depend on the exact names in this file.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15_common.h` and SOC15 register access helpers combine field packing with actual MMIO register reads/writes.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v2_1.c` is a key semantic consumer for the GCVM fields in this chunk, including L2 setup, context setup, invalidation, and protection fault handling.
- Nearby generated headers for adjacent ASICs, such as `gc_10_1_0_sh_mask.h`, provide similar but not necessarily identical field contracts. They are useful for comparison but are not substitutes for this GC 10.3.0 contract.

## Risks And Invariants

- Exact macro spelling is an ABI-like contract inside the driver source: token-pasting helpers fail at compile time if `REGISTER__FIELD_MASK` or `REGISTER__FIELD__SHIFT` names drift.
- Shift and mask values must match. A wrong shift with a correct mask, or a correct shift with a wrong mask, silently corrupts field packing/unpacking.
- Field widths matter. Multi-bit fields such as `VMID_BYPASS_ENABLE`, `XNACK_FIFO_NUM_USED`, `CLIENT_ID_NO_RETRY_FAULT_INTERRUPT`, `BANK_SELECT`, `GROUP_n_RT_CLASS`, and `PAGE_TABLE_BLOCK_SIZE` must preserve their exact masks or driver-provided values may be truncated or placed into adjacent fields.
- Some field names intentionally contain the word `MASK`, producing macro names like `RMI_GENERAL_CNTL__SKID_FIFO_0_OVERFLOW_ERROR_MASK_MASK`. A cleanup or generator-normalization pass must not treat the doubled suffix as accidental.
- The repeated `GCVM_CONTEXT0_CNTL` through `GCVM_CONTEXT15_CNTL` layouts should remain consistent unless the hardware spec explicitly changes one context. Copy/paste errors in any one numbered block would compile but misconfigure only that VM context.
- Boundary-local validation will produce false positives unless it accounts for split registers: line 10062 is only the final mask of `CB_HW_CONTROL_4`, and line 12400 is not the end of `GCVM_CONTEXT15_CNTL`.
- These macros are generated hardware facts. Manual edits that look harmless, such as reordering fields, renaming `_CNTLA`/`_CNTLB` variants, or removing sparse bit positions, can break downstream register-table code or diagnostics.

## Unresolved Cross-Chunk References

- The preceding chunk contains the start of `CB_HW_CONTROL_4`, including the shift definition for `CB_HW_CONTROL_4__FC_QSB_FIFO_DEPTH`.
- The following chunk contains the remainder of `GCVM_CONTEXT15_CNTL`, including the `EXECUTE_PROTECTION_FAULT_ENABLE_INTERRUPT_MASK` and `EXECUTE_PROTECTION_FAULT_ENABLE_DEFAULT_MASK` fields, plus later GCVM context-disable definitions.
- This chunk does not include the file's include guard, license header, closing `#endif`, or surrounding generated-register metadata outside the visible address-block comments.
- Offsets for the visible registers are outside this chunk in `gc_10_3_0_offset.h`; without that file the absolute MMIO targets cannot be resolved.
- Default/reset values are outside this chunk in `gc_10_3_0_default.h`; this range only states field layout, not initial hardware state.
- The actual control sequences that program these fields are outside the chunk, especially in GFXHUB, SDMA, KFD, SMU, and SOC15 support files.


### chunk_dd37b62b2187_0006 lines 12401-14902

# Chunk Research: chunk_dd37b62b2187_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_sh_mask.h`
Line range: 12401-14902

## Scope

This chunk is a middle slice of the generated GC 10.3.0 shift/mask header for AMD GPU registers. It is preprocessor-only data: no functions, structs, enums, inline helpers, or executable C statements are defined here.

The range starts inside the tail of `GCVM_CONTEXT15_CNTL`, containing only the final execute-fault masks for that register, then covers register field definitions for GCVM context disabling, VM invalidation engines, GCVM page table address programming, shared GCMC VM aperture controls, GCEA arbitration controls, TCP/TCI cache status controls, and the beginning of shader-stage SPI program/user-data fields. It ends after only the first `SPI_SHADER_REQ_CTRL_VS__SOFT_GROUPING_EN__SHIFT` definition, so the rest of `SPI_SHADER_REQ_CTRL_VS` is outside this chunk.

## APIs And Data Defined

- The public API is a large set of `#define` constants named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- These constants are consumed by AMDGPU register helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, and generated register offset macros from the matching offset header.
- `GCVM_CONTEXTS_DISABLE` exposes one disable bit per VM context 0-15.
- `GCVM_INVALIDATE_ENG0..17_SEM`, `GCVM_INVALIDATE_ENG0..17_REQ`, `GCVM_INVALIDATE_ENG0..17_ACK`, and per-engine address-range registers define the VM TLB/cache invalidation interface. Request fields include per-VMID invalidate bits, flush type, L2 PTE/PDE invalidation, L1 PTE invalidation, protection-fault-status clearing, request logging, and 4K-page-only invalidation.
- `GCVM_CONTEXT0..15_PAGE_TABLE_BASE_ADDR`, `START_ADDR`, and `END_ADDR` expose the low/high halves of page-directory entries and logical page-number ranges for each VM context.
- `GCVM_L2_PER_PFVF_PTE_CACHE_FRAGMENT_SIZES` plus per-context variants define small-page and big-page L2 PTE cache fragment sizes and bank selection.
- `gc_gcvmsharedpfdec` and `gc_gcvmsharedvcdec` blocks cover GCMC VM MMIO/PCI/DRAM apertures, framebuffer and AGP ranges, system aperture defaults, L1 TLB mode bits, local HBM address locking, XGMI local framebuffer sizing, PF/VF reset/active-function fields, and no-allocate controls.
- `gc_gceadec` covers GCEA client arbitration: DRAM and IO client-ID-to-group maps for read/write paths, group-to-VC maps, lazy request accumulation, CAM depth/reorder controls, burst limits, priority aging/queueing/fixed/urgency coefficients, urgency masking for CID0-31, and quantum thresholds.
- `gc_tcdec` covers TCP/TCI cache controls and status: TCP invalidate start bit, busy bits for TCP subunits, EDC counters, TCI busy status, FIFO/RAM depth fields, and L1 invalidation/TCA credit controls.
- `gc_shdec` begins shader-program fields for pixel and vertex stages. Visible PS and VS fields include CU enable masks, checksums, program base address low/high pieces, resource register fields for VGPR/SGPR allocation, priority, float mode, scratch/trap/exception settings, user SGPR count, LDS/stream-out or collision controls, shared VGPR count, 32 user-data registers per stage, shader request control, and PS/VS accumulation contribution fields.

## Control Flow

There is no direct runtime control flow in this chunk. The macros influence control flow indirectly when driver code builds register values and polls hardware status:

1. A GC 10.3.x source includes the matching offset and shift/mask headers.
2. Code reads or initializes a 32-bit register value.
3. `REG_SET_FIELD(value, REGISTER, FIELD, field_value)` or similar token-pasting helpers use the `__SHIFT` and `_MASK` constants from this chunk.
4. The computed register value is written through SOC15 MMIO helpers, or a read value is decoded with the same field definitions.

Important consuming flows include GPU VM invalidation, graphics hub L1 TLB setup, page-table context programming, PF/VF virtualization resets, memory aperture setup, cache invalidation/status polling, and shader program resource programming.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- The constants encode hardware register bit layouts. Consumers mutate GPU hardware state by writing values assembled with these masks and shifts.
- GCVM fields affect VM context enable/disable state, page table base/start/end state, TLB/PTE/PDE invalidation requests, acknowledge polling, and optional protection-fault-status clearing/logging.
- GCMC shared VM fields affect system aperture behavior, AGP/framebuffer ranges, memory type behavior, direct system access, local HBM locks/ranges, XGMI local framebuffer partitioning, PF/VF active/reset state, and no-allocate policy.
- GCEA fields affect request grouping, virtual-channel assignment, combining/lazy flush behavior, arbitration priority, aging, urgency, and quantum thresholds for DRAM and IO read/write traffic.
- TCP/TCI fields affect cache invalidation control and expose busy/error-counter state used by cache or debug flows.
- SPI shader fields affect shader stage execution resources: program address, register allocation, exception/trap handling, scratch and LDS behavior, user SGPR/user-data payloads, CU enablement, wave limits, and scheduler/request throttling.

## Dependencies

- The matching register offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h`; it supplies the `mm...`/`reg...` register addresses paired with this chunk's field masks.
- Direct include users include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v2_1.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v10_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v5_2.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_sdma.c`, and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/vangogh_ppt.c`.
- VM invalidation fields from `GCVM_INVALIDATE_ENG0_REQ` are used by GFXHUB implementations to construct invalidation requests with `PER_VMID_INVALIDATE_REQ`, `FLUSH_TYPE`, `INVALIDATE_L2_PTES`, `INVALIDATE_L2_PDE0..2`, `INVALIDATE_L1_PTES`, and `CLEAR_PROTECTION_FAULT_STATUS_ADDR`.
- `GCMC_VM_MX_L1_TLB_CNTL` fields are used in GFXHUB setup/teardown paths and IMU golden-register tables to configure or override L1 TLB behavior.
- Consumers depend on common AMDGPU bitfield macros, especially `REG_SET_FIELD` and `REG_GET_FIELD`, which assume the exact generated naming convention `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.

## Risks And Invariants

- The main invariant is exact register-map fidelity. A single wrong shift or mask can silently write the wrong hardware bits.
- The chunk starts and ends mid-register. `GCVM_CONTEXT15_CNTL` shift definitions and most masks precede this range, while most `SPI_SHADER_REQ_CTRL_VS` fields follow it.
- Repeated engine and context families must remain numerically regular but not conflated. `GCVM_INVALIDATE_ENG0..17` share field layouts, while page-table context registers repeat for contexts 0-15.
- `GCVM_INVALIDATE_ENG*_REQ` and `ACK` fields coordinate a hardware handshake. Incorrect per-VMID masks, semaphore fields, or ack polling masks can cause stale translations, hangs, or missed invalidation completion.
- Address fields are split across low/high registers and often represent page numbers rather than byte addresses. Consumers must preserve the hardware-defined alignment and high-bit width.
- Virtualization fields such as PF/VF reset and active-function masks are security-sensitive; incorrect masks could affect the wrong function or break SR-IOV isolation.
- GCEA arbitration masks are dense and repetitive. Copy/paste mistakes in CID-to-group, urgency masking, or threshold fields may compile cleanly but produce memory traffic starvation or priority inversions.
- Shader resource masks define architectural ABI between command submission/compiler output and hardware. Wrong VGPR/SGPR/user-SGPR/exception fields can lead to shader launch failures, traps, or corrupt execution.
- Generated comments such as `// addressBlock: ...` are useful structural markers but are not preprocessor directives; consumers depend on macro names and values, not these comments.

## Unresolved Cross-Chunk References

- The full `GCVM_CONTEXT15_CNTL` field definition begins before line 12401.
- The rest of `SPI_SHADER_REQ_CTRL_VS` and following VS shader fields begin after line 14902.
- Absolute register addresses and base indexes are in the matching offset header, outside this chunk.
- The surrounding include guard, top license, and closing `#endif` are outside this range.
- Runtime behavior is implemented in AMDGPU GFXHUB, SDMA, KFD, PM/SMU, shader setup, and register-access code outside this chunk.
- The hardware source database or generator for this register header is not visible here, so field value authority must be verified against generated ASIC register data rather than inferred from this slice alone.


### chunk_d6a5321c5bd8_0007 lines 14903-17378

# Chunk Research: chunk_d6a5321c5bd8_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_sh_mask.h`
Line range: 14903-17378

## Scope

This chunk is a middle slice of the generated GC 10.3.0 shader/command-processor shift-mask header. It contains C preprocessor constants only: `*_SHIFT` values and `*_MASK` bit masks for named hardware register fields. There are no functions, structs, enums, inline helpers, executable statements, or include-guard boundaries in this range.

The requested range starts inside `SPI_SHADER_REQ_CTRL_VS`, after its `SOFT_GROUPING_EN__SHIFT` line from the previous chunk, and ends inside `CP_SUSPEND_CNTL`, before three remaining masks. Most complete content in between covers SPI shader program/user-data registers for VS/GS/ESGS/HS/LSHS paths, compute dispatch/programming registers, and the `gc_cppdec` command-processor address block.

## APIs And Data Defined

- The API surface is macro-only. Consumers include this header and use symbols named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` to pack, update, or decode fields in 32-bit MMIO register values.
- The visible range contains 2,152 `#define` lines. These are data constants with no storage allocation beyond preprocessor substitution.
- The first visible macros finish most of `SPI_SHADER_REQ_CTRL_VS`: request count, grouping timeout, hard-lock, producer lockout, global scanning, and allocation throttling field shifts/masks.
- SPI shader register families include:
  - `SPI_SHADER_PGM_RSRC1_GS`, `SPI_SHADER_PGM_RSRC2_GS`, `SPI_SHADER_PGM_RSRC2_GS_VS`, `SPI_SHADER_PGM_RSRC3_GS`, and `SPI_SHADER_PGM_RSRC4_GS`.
  - HS equivalents such as `SPI_SHADER_PGM_RSRC1_HS`, `SPI_SHADER_PGM_RSRC2_HS`, `SPI_SHADER_PGM_RSRC3_HS`, and `SPI_SHADER_PGM_RSRC4_HS`.
  - Program-address and checksum registers such as `SPI_SHADER_PGM_LO_GS`, `SPI_SHADER_PGM_HI_GS`, `SPI_SHADER_PGM_LO_ES_GS`, `SPI_SHADER_PGM_HI_LS_HS`, and `SPI_SHADER_PGM_CHKSUM_GS/HS`.
  - 32 full-width `SPI_SHADER_USER_DATA_GS_*` registers and 32 full-width `SPI_SHADER_USER_DATA_HS_*` registers, plus user-data address low/high registers and four 7-bit user accumulator registers for VS, ESGS, and LSHS.
  - Request-control blocks `SPI_SHADER_REQ_CTRL_ESGS` and `SPI_SHADER_REQ_CTRL_LSHS`, with the same grouping, lockout, global scanning, and allocation-throttling field shape as VS.
- Compute register families include dispatch dimensions and starts (`COMPUTE_DIM_*`, `COMPUTE_START_*`), full/partial thread counts, pipeline/perf enable flags, program address/scratch address registers, resource descriptors `COMPUTE_PGM_RSRC1/2/3`, `COMPUTE_VMID`, `COMPUTE_RESOURCE_LIMITS`, CU destination masks per shader engine, static thread-management masks per SE/SA, temporary-ring sizing, restart coordinates, request control, relaunch payload/status fields, wave-restore addresses, 16 full-width `COMPUTE_USER_DATA_*` registers, and dispatch tunnel/end/nowhere registers.
- The command-processor block begins at the explicit comment `addressBlock: gc_cppdec` and includes masks for EOPQ wait timing, CPC MGCG sync timing, CPC interrupt address/info/PASID/context id, virtualization status, GFX error bits, UTCL1 controls and errors, ring-buffer base/control/read-pointer/write-pointer registers, interrupt control/status registers for main and rings 0-2, F32 interrupt/status/disable registers for ME/PFP/CE/MEC1/MEC2, power and memory sleep controls, ECC first occurrence reporting, EDC mode/config, priority counters, program-counter and interrupt-routine start registers, context limits, VMID reset/preempt/status, PQ doorbell status, CPC suspend context-save layout, OS pipe selection, and suspend/resume request/control fields.

## Control Flow

There is no runtime control flow in this chunk. The macros influence driver control flow indirectly through register access helpers and packet setup code that assemble bitfields before MMIO writes or decode MMIO reads after interrupts, faults, preemption, suspend/resume, or queue events.

Typical consuming flow:

1. An AMDGPU source file includes `gc_10_3_0_sh_mask.h` together with the matching offset/header definitions.
2. Driver code reads or builds a 32-bit register value.
3. A field value is shifted by a `__SHIFT` macro and constrained or selected by the corresponding `_MASK` macro, often through generated register-update helper macros.
4. The resulting value is written to a GC, SPI, compute, CP, CPC, CPF, CPG, ME, PFP, CE, or MEC register, or an interrupt/error/status value is decoded using the masks.

Because the range is a generated field map, the observable branch and sequencing behavior lives in consumers, not here.

## State And Data Effects

- This chunk has no mutable C state, no memory allocation, and no direct hardware side effects.
- Constants in the shader-programming section affect how consumers configure graphics shader stages: scratch enablement, user SGPR count, traps/exceptions, LDS size, VGPR/SGPR counts, WGP mode, memory ordering, forward progress, CU enable masks, wave limits, group FIFO depth, user-data payloads, and request allocation throttling.
- Constants in the compute section affect dispatch state: grid dimensions, start/restart coordinates, partial thread groups, cache-invalidation flags, program and scratch base addresses, resource usage, VMID, CU targeting, temporary ring sizing, relaunch payloads, wave restore addresses, and compute user data.
- Constants in the CP/CPC section affect queue and command processor state when used by consumers: ring buffer setup, write/read pointer addresses, doorbell ranges and status, VMID reset/preempt state, interrupt enables/status, UTCL1 error handling, ECC/EDC reporting, power gating/sleep control, context limits, priority counters, and suspend/resume context-save layout.
- Several fields are full-width `0xFFFFFFFFL` payload masks; others use narrow one-bit or packed multi-bit masks. Correct consumers must still shift and mask values consistently because the header does not enforce range validity.

## Dependencies

- Known local includers of this header include `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v10_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_sdma.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v2_1.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v5_2.c`, and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/vangogh_ppt.c`.
- Register offsets and base indexes are defined in neighboring generated GC 10.3.0 offset/header files. This chunk only supplies bit positions and masks, not MMIO addresses.
- Consumers depend on AMDGPU register helper macros and functions such as bitfield update/read wrappers, `RREG32`/`WREG32`-style MMIO accessors, and token-pasting register tables in the relevant GC, SDMA, GFXHUB, KFD, and SMU paths.
- Semantics also depend on the GC 10.3.0 hardware register specification or generator database. The header names expose intended field roles but not legal value ranges beyond the mask width.
- Similar macros exist in other ASIC headers (`gc_10_1_0_sh_mask.h`, `gc_11_0_0_sh_mask.h`, `gc_12_0_0_sh_mask.h`, and older GCA headers), but those are different hardware contracts and should not be treated as authoritative for this file.

## Risks And Invariants

- Exact numeric fidelity is the primary invariant. A wrong shift or mask compiles cleanly but can program the wrong bits in shader resources, compute dispatch state, queue control, interrupt routing, error handling, or suspend/resume state.
- Shift/mask pairs must remain synchronized. For example, a field with shift `0x10` and mask `0xFFFF0000L` relies on consumers placing a 16-bit value in the high halfword.
- Token-pasting consumers require exact macro names. Renaming, re-casing, or changing a stage suffix such as `_GS`, `_HS`, `_ESGS`, `_LSHS`, `_RING0`, `_MEC1`, or `_MEC2` can break builds even if the number is unchanged.
- Many repeated blocks are intentionally near-identical: `SPI_SHADER_USER_DATA_GS_0..31`, `SPI_SHADER_USER_DATA_HS_0..31`, `COMPUTE_USER_DATA_0..15`, ring 0-2 interrupt masks/statuses, ME1/ME2 pipe interrupt masks/statuses, and MEC1/MEC2 interrupt/disable fields. Automated duplicate detection must distinguish expected register-family repetition from copy/paste errors.
- Some masks cover reserved or obsolete fields (`COMPUTE_MISC_RESERVED`, `CP_ECC_FIRSTOCCURRENCE_RING*__OBSOLETE`, and `COMPUTE_DISPATCH_INITIATOR__RESERVED`). Callers must preserve hardware-required reserved-bit behavior; this header does not say whether reserved bits should be written as zero, preserved, or ignored.
- The chunk begins and ends in the middle of register descriptions. Local completeness checks will incorrectly flag `SPI_SHADER_REQ_CTRL_VS` and `CP_SUSPEND_CNTL` unless neighboring chunks are included.
- The `L` suffix on masks is part of the generated C literal style. Reformatting tools should preserve unsigned-width behavior expected by kernel C bit operations.

## Unresolved Cross-Chunk References

- The first field of `SPI_SHADER_REQ_CTRL_VS`, `SOFT_GROUPING_EN__SHIFT`, is before line 14903; this chunk contains its mask but not its shift definition.
- `CP_SUSPEND_CNTL__SUSPEND_ENABLE_MASK`, `CP_SUSPEND_CNTL__RESUME_LOCK_MASK`, and `CP_SUSPEND_CNTL__ACE_SUSPEND_ACTIVE_MASK` are immediately after line 17378, outside this requested range.
- The file-level include guard, license, earlier GC register field groups, later CP/DDID/IQ and remaining GC register fields, and final `#endif` are outside this chunk.
- The matching offset definitions, address-base definitions, and all runtime register access code are outside this range, so absolute MMIO addresses and exact programming sequences cannot be verified here.
- Hardware-specific legal values, reset values, write-one-to-clear behavior, reserved-bit policy, and generated-source provenance are not visible in the chunk and require the ASIC register database or consuming driver code.


### chunk_a12febc292c2_0008 lines 17379-19908

# Chunk Research: chunk_a12febc292c2_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_sh_mask.h`
Line range: 17379-19908

## Scope

This chunk is a middle slice of the generated GC 10.3.0 register shift/mask header. It contains C preprocessor definitions for hardware register bitfields only: `*_SHIFT` constants give bit positions and `*_MASK` constants give the corresponding masked bit ranges. There are no functions, structs, enums, inline helpers, or executable statements.

The range starts inside the already-open `CP_SUSPEND_CNTL` register group, so the `SUSPEND_MODE` field and the shift definitions for `SUSPEND_ENABLE`, `RESUME_LOCK`, and `ACE_SUSPEND_ACTIVE` are in the prior chunk. It then covers command processor, shader processor input, compute HQD, power/throttle, TCP, and GDS field definitions before entering `gc_gfxdec0`. The range ends after the first two `DB_DEPTH_VIEW` shift definitions, leaving the rest of that register's shifts and all masks to the next chunk.

## APIs And Data Defined

- The public surface is the macro namespace exported by this generated header. Consumers include names like `CP_GFX_HQD_CNTL__RB_BUFSZ__SHIFT` and `CP_GFX_HQD_CNTL__RB_BUFSZ_MASK` in register-update macros.
- This chunk has 2,159 visible `#define` lines across 351 visible register names: 1,079 `*_SHIFT` macros and 1,080 `*_MASK` macros. The extra mask comes from the chunk starting after the beginning of `CP_SUSPEND_CNTL`.
- The CP/CPC portion defines DDID base/control/count fields, graphics HPD status/control/fence fields, graphics MQD/HQD ring and queue fields, CE HQD fields, DMA watchpoint registers 0-3, watchpoint status, JT status, RB active/status/doorbell fields, timestamp offsets, UTCL1 status fields, soft reset, SD controls, and CPC graphics control.
- The `gc_spipdec` block defines SPI arbitration and debug fields: pipe ordering and cycle allocation, per-pipe work-conservation percentages, wave debug/trap controls, compute queue reset, CU resource reservation masks and enable bits for CU groups 0-9, compute wavefront context-save sizing, feature controls, and shader resource-limit controls.
- The `gc_cpphqddec` block defines compute HQD and HPD fields: ROQ offsets, queue state/status, UTCL1 error reporting, MQD base/VMID/persistent state, queue priority/quantum, packet queue base/read/write/doorbell/control, IB base and timers, dequeue and offload controls, semaphores, messages, atomics, HQ scheduler/status/control, EOP buffer and events, context-save layout, GDS resource state, error reporting, AQL/DDID status, and dequeue status.
- The `gc_didtdec` block provides indirect DIDT index/data and auto-increment field definitions.
- The `gc_gccacdec` block defines clock/power/EDC/CAC and throttle fields, including aggregate bounds, soft controls, EDC control/status/threshold/overflow, throttle control and status, performance counters, stretch/hysteresis controls, and CAC/SE indirect index/data fields.
- The `gc_tcpdec` block defines TCP watchpoint address/control fields, UTCL0 status, and performance-counter filter/filter-enable/filter2 bitfields.
- The `gc_gdspdec` block defines GDS VMID base and size fields for VMIDs 0-15, GWS allocation fields for VMIDs 0-15, OA allocation fields for VMIDs 0-15, GWS reset fields, OA reset mask/reset fields, enhancement and CGPG restore fields, context-switch counters/status for CS/GFX/VS/PS/GS, PS context-switch index, and memory-clean start/finish bits.
- The first `gc_gfxdec0` definitions appear at the end: `DB_RENDER_CONTROL`, `DB_COUNT_CONTROL`, and the beginning of `DB_DEPTH_VIEW`.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time data used by C code that reads, writes, or modifies MMIO registers.

The typical consuming flow is:

1. A GC 10.3.0 source file includes `gc_10_3_0_offset.h` for register offsets and this `gc_10_3_0_sh_mask.h` file for bitfield layout.
2. Register access helpers use a field macro's mask and shift to compose, extract, or update a register value.
3. The resulting values are written through AMDGPU register helpers to program queues, doorbells, watchpoints, cache/TLB status controls, power throttling, GDS partitions, or DB state.

Because these constants feed token-pasting and bitfield-update macros, incorrect values alter downstream control behavior indirectly. For example, a wrong HQD ring-buffer mask can corrupt queue setup, and a wrong GDS VMID mask can isolate or expose the wrong GDS allocation range.

## State And Data Effects

- The header itself has no mutable state and performs no reads or writes.
- State affected by consumers includes CP graphics and compute queue descriptors, ring-buffer pointers, doorbell offsets and enables, CE queue state, DMA/TCP watchpoint match controls, SPI arbitration and CU reservations, compute trap/debug state, UTCL error/status reporting, CAC/EDC throttling controls, GDS/GWS/OA per-VMID allocation state, context-save counters, GDS memory-clean state, and DB render/count/depth-view state.
- Most registers follow a strict field-pair invariant: each named field should have a `__SHIFT` and a matching `_MASK`. This chunk has deliberate boundary exceptions at `CP_SUSPEND_CNTL` and `DB_DEPTH_VIEW`.
- Several field groups reserve or expose unused bits through `UNUSED`, `RSVD`, or broad masks. These are still part of the generated ABI because consumers may preserve or explicitly clear them.
- Many CP/HQD addresses and pointer fields use alignment encoded in the shift and mask, such as address-low fields beginning at bit 2 or bit 6. Consumers rely on these constants to preserve required hardware alignment.

## Dependencies

- Direct include sites for this generated header include `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/vangogh_ppt.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v10_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_sdma.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v5_2.c`, and `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v2_1.c`.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h`; offsets and masks must match the same ASIC generation.
- Register access depends on AMDGPU MMIO helper macros/functions outside this file, including helpers that combine offset constants with `*_MASK`/`*_SHIFT` definitions for read-modify-write operations.
- Closely related generated headers exist for other GC generations, such as `gc_10_1_0_sh_mask.h`, `gc_11_0_0_sh_mask.h`, and `gc_12_0_0_sh_mask.h`. Similar macro names across generations are not proof that bit assignments are interchangeable.
- The authoritative source for these generated values is outside the chunk, likely AMD's register database/generation pipeline.

## Risks And Invariants

- Numeric fidelity is the main invariant. Changing one mask or shift can silently direct a field update to the wrong hardware bits while still compiling cleanly.
- Macro names are part of the API. Token-pasting consumers depend on exact register and field spelling, including suffixes such as `__SHIFT` and `_MASK`.
- Shift/mask pairs must remain internally consistent: the mask width and position should match the shift and field width. Boundary-split registers require cross-chunk validation before reporting missing pairs.
- Repeated blocks are intentional. Watchpoints 0-3, CU reservation groups 0-9, VMID/GWS/OA groups 0-15, and context-switch counters 0-3 reuse the same shape with instance-specific names.
- Wide masks such as full 32-bit data fields, high address halves, and `UNUSED` ranges should not be collapsed or removed; callers may rely on them for value construction or preservation.
- Address and pointer fields encode hardware alignment. Manual edits to low-bit shifts or masks can break ring pointers, fence/report addresses, MQD bases, EOP buffers, context-save locations, or DDID bases.
- Power and throttle fields in `gc_gccacdec` are high-risk because incorrect masks can affect clock/power behavior rather than merely status reporting.
- GDS/GWS/OA per-VMID fields are high-risk for isolation. Off-by-one VMID names or copied masks can assign memory or ordered-append/GWS resources to the wrong VMID.

## Unresolved Cross-Chunk References

- Lines before 17379 contain the beginning of `CP_SUSPEND_CNTL`, including its comment, `SUSPEND_MODE` shift/mask, and the missing shift definitions for the masks visible at this chunk start.
- Lines after 19908 contain the rest of `DB_DEPTH_VIEW`, including `SLICE_MAX`, read-only, `MIPID`, high-slice fields, and all masks for that register.
- The complete include guard, license, early SDMA/GC field definitions, and final `#endif` are outside this range.
- Offsets for these registers are not in this header; resolving absolute MMIO addresses requires the matching `gc_10_3_0_offset.h` and the AMDGPU register base logic.
- Runtime behavior cannot be established from this chunk alone. The code paths that program CP queues, KFD compute queues, SDMA, GFXHUB, SMU power management, GDS, SPI, TCP, and DB registers are in other source files.


### chunk_61600a1ab1cd_0009 lines 19909-22389

# Chunk Research: chunk_61600a1ab1cd_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_sh_mask.h`
Line range: 19909-22389

## Scope

This chunk is part of a generated AMD GC 10.3 register bitfield mask header. It exports preprocessor constants only: each register field normally has a `__SHIFT` macro and a matching `_MASK` macro, with comments naming the register block. There are no C functions, structs, enums, storage definitions, inline helpers, or executable statements in this range.

The slice starts in the middle of `DB_DEPTH_VIEW` and ends in the middle of `CB_BLEND4_CONTROL`, so the first and last register definitions are incomplete within this chunk.

## APIs And Exported Macro Families

The public API is the macro namespace consumed by AMDGPU/SMU/KFD GC 10.3 code after including `gc_10_3_0_sh_mask.h`, usually alongside `gc_10_3_0_offset.h`. The exported constants describe bit positions and masks for programming 32-bit GPU registers with helpers such as field insert/extract macros elsewhere in the driver tree.

Major register families visible here:

- Depth buffer and DB state: partial `DB_DEPTH_VIEW`, `DB_RENDER_OVERRIDE`, `DB_RENDER_OVERRIDE2`, `DB_HTILE_DATA_BASE`, `DB_DEPTH_SIZE_XY`, depth bounds, clear values, `DB_DFSM_CONTROL`, `DB_Z_INFO`, `DB_STENCIL_INFO`, Z/stencil read and write bases, high address bits, `DB_RMI_L2_CACHE_CONTROL`, `DB_STENCIL_CONTROL`, `DB_STENCILREFMASK`, and `DB_STENCILREFMASK_BF`.
- Scissor, raster, and viewport state: screen/window/generic scissors, clip rectangles 0-3, edge rule, hardware screen offset, viewport scissors 0-15, viewport Z min/max 0-15, `PA_SC_RASTER_CONFIG`, `PA_SC_RASTER_CONFIG_1`, screen extent control, and tile steering override.
- Coherency and base registers: `TA_BC_BASE_ADDR`, high address halves, and `COHER_DEST_BASE_*` registers.
- Command processor and context registers: `CP_PERFMON_CNTX_CNTL`, `CP_PIPEID`, `CP_RINGID`, `CP_VMID`, `CONTEXT_RESERVED_REG0/1`.
- Vertex index registers: `VGT_MAX_VTX_INDX`, `VGT_MIN_VTX_INDX`, `VGT_INDX_OFFSET`, and `VGT_MULTI_PRIM_IB_RESET_INDX`.
- Color buffer and blend state: `CB_TARGET_MASK`, `CB_SHADER_MASK`, `CB_RMI_GL2_CACHE_CONTROL`, blend constants, `CB_DCC_CONTROL`, coverage output control, `SX_*` downconvert/blend optimization registers, `SX_MRT0_BLEND_OPT` through `SX_MRT7_BLEND_OPT`, `CB_BLEND0_CONTROL` through partial `CB_BLEND4_CONTROL`.
- Shader processor interpolation and export state: user clip plane registers, `SPI_PS_INPUT_CNTL_0` through `SPI_PS_INPUT_CNTL_31`, `SPI_VS_OUT_CONFIG`, `SPI_PS_INPUT_ENA`, `SPI_PS_INPUT_ADDR`, interpolation control, PS input control, barycentric control, temp ring sizing, shader index/position/Z/color export formats.

There are 2157 `#define` lines in the requested range. Naming is regular: `REGISTER__FIELD__SHIFT` gives the least-significant bit and `REGISTER__FIELD_MASK` gives the already-positioned mask. Full-width value registers commonly expose shift `0x0` with mask `0xFFFFFFFFL`; high address registers often expose low-width masks such as `0x000000FFL`.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declaration order, grouped by register comment. Compile-time consumers rely on macro expansion and on the C preprocessor include guard defined at file scope outside this chunk.

The effective programming flow implied by these macros is external: driver code composes register values by shifting field values according to `__SHIFT`, masking with `_MASK`, then writes those values to offsets defined in the paired offset header. This chunk itself does not validate values, perform writes, or sequence hardware operations.

## State Model

The chunk models hardware register state, not software state. Important state domains include:

- DB depth/stencil format, compression, cache policy, clear, read/write base, and override flags.
- Raster/scissor/viewport state for screen, window, clip rects, generic scissor, and 16 viewports.
- SPI pixel shader interpolation, PS input attribute routing, barycentric setup, temporary ring sizing, and shader export format state.
- SX/CB output conversion, blend optimization, DCC controls, target masks, shader masks, and per-MRT blend controls.
- CP context identity and VM/ring/pipe selector state.

The constants are immutable at compile time. Any mutable state is in GPU registers programmed by other driver code. Reserved fields are exposed as named `FIELD_*` or `RESERVED_FIELD_*` masks, which indicates that generated data preserved undocumented or reserved bit locations.

## Dependencies And Integration

This header depends on:

- The file-level include guard and license/header boilerplate outside the chunk.
- Register offset definitions in `gc_10_3_0_offset.h`; these masks identify fields but not register addresses.
- Common AMDGPU register helpers and write paths that combine offsets and masks, such as `REG_SET_FIELD`-style helpers in the broader driver.
- GC 10.3 include sites, observed in `amdgpu_amdkfd_gfx_v10_3.c`, `amdgpu_sdma.c`, `gfxhub_v2_1.c`, `sdma_v5_2.c`, and `vangogh_ppt.c`.
- Adjacent ASIC generations' mask headers, which share similarly named fields but may not have identical fields or bit layouts.

Within this repository slice, direct non-header uses of the exact chunk macros were not found by a targeted search. That suggests these definitions are exported for hardware programming compatibility and may be consumed by generated code, build variants, downstream code, or paths outside the searched subset.

## Risks

- Bitfield constants are hardware contracts. A wrong shift or mask can silently program unrelated register bits, causing rendering corruption, hangs, cache coherency faults, or invalid memory addressing.
- The chunk exposes many repeated register families (`SPI_PS_INPUT_CNTL_0..31`, viewport/scissor 0..15, MRT 0..7). Mechanical copy/paste or generator errors can affect only one index and be hard to notice in review.
- Some indexed families are not perfectly uniform. For example, later `SPI_PS_INPUT_CNTL_*` entries omit some fields present in earlier entries, so code generation or manual assumptions that all 32 entries have identical fields would be unsafe.
- Several fields control compression, cache allocation, big-page behavior, DCC, HTILE, and read/write base addresses. Misprogramming these fields has higher impact than ordinary draw-state errors because it can affect memory interpretation and coherency.
- Reserved field macros make it possible for callers to write undocumented bits. Consumers should preserve reset/default values unless hardware documentation explicitly permits changing them.
- Macro suffixes use `L` integer constants. On common kernel targets this is fine, but consumers should still use unsigned/register-width operations where sign or width could matter for high-bit masks such as `0x80000000L`.
- The chunk begins and ends mid-register. Any automated documentation, validation, or merge logic must combine adjacent chunks before asserting completeness for `DB_DEPTH_VIEW` or `CB_BLEND4_CONTROL`.

## Unresolved Cross-Chunk References

- Lines before 19909 contain the start of `DB_DEPTH_VIEW`, including its comment and initial field definitions. This chunk only contains the later `DB_DEPTH_VIEW` shifts and masks.
- Lines after 22389 contain the remainder of `CB_BLEND4_CONTROL`, likely including `ENABLE`, `DISABLE_ROP3`, and all masks for that register, plus later `CB_BLEND5_CONTROL` and following registers.
- The file-level include guard, file provenance, and full address-block organization are outside this chunk and should be handled by the merged per-file report.
- The paired `gc_10_3_0_offset.h` file is required to map these field masks to concrete register addresses; it is not part of this chunk.
- Semantic meanings of enumerated field values, such as blend functions, Z/stencil formats, cache policy encodings, and SPI interpolation modes, are not defined here and require hardware docs or adjacent driver code.


### chunk_4ef3f2deaf7b_0010 lines 22390-24813

# Chunk Research: chunk_4ef3f2deaf7b_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_sh_mask.h`
Line range: 22390-24813

## Scope

This chunk is a generated-style AMD GC 10.3.0 shader/register mask header slice. It contains preprocessor constants only: register-field `__SHIFT` positions and pre-shifted `_MASK` values. There are no C functions, structs, enums, runtime branches, or storage definitions in this range.

The slice starts inside the `CB_BLEND4_CONTROL` macro group, after its earlier shift definitions, and ends inside `CB_COLOR7_PITCH`, before `CB_COLOR7_PITCH__FMASK_TILE_MAX_MASK`. Within the requested range there are 2,170 `#define` lines and 254 register group comment markers.

## API Surface

The exported API is the macro namespace consumed by AMDGPU register programming code:

- `<REGISTER>__<FIELD>__SHIFT` gives the starting bit for a field.
- `<REGISTER>__<FIELD>_MASK` gives the field mask in register position.

Major register families visible in this chunk:

- Color blend state: tail of `CB_BLEND4_CONTROL`, complete `CB_BLEND5_CONTROL`, `CB_BLEND6_CONTROL`, and `CB_BLEND7_CONTROL`, covering source/destination blend factors, color/alpha combine functions, separate-alpha blend enable, blend enable, and ROP3 disable.
- State-copy and draw input controls: `CS_COPY_STATE`, `GFX_COPY_STATE`, point-size/radius registers, DMA base/address/size/index/instance registers, draw initiator/immediate data/event initiator/payload controls, primitive ID controls, instance step rates, and multi-primitive reset controls.
- Depth/stencil and shader export controls: `DB_DEPTH_CONTROL`, `DB_EQAA`, `DB_SHADER_CONTROL`, `DB_HTILE_SURFACE`, stencil-result compare state registers, preload control, and `DB_ALPHA_TO_MASK`.
- Primitive assembly, clipping, rasterization, and viewport setup: `PA_CL_*`, `PA_SU_*`, `PA_SC_*`, `PA_STEREO_CNTL`, `PA_STATE_STEREO_X`, VRS, line stipple, over-rasterization, conservative rasterization, centroid priority, AA sample-location/mask registers, binner controls, and NGG mode controls.
- Vertex/tessellation/geometry front-end controls: `VGT_OUTPUT_PATH_CNTL`, tessellation HOS registers, group primitive/vector controls, GS mode/on-chip/ring offsets/output primitive type, stream-out registers, NGG subgroup control, shader stage enable/config registers, tessellation distribution/TF parameter, GS instance count, vertex reuse, and output deallocation.
- Color target descriptors: complete repeated `CB_COLOR0` through `CB_COLOR6` register groups for base, pitch, slice, view, info, attributes, DCC control, CMASK/FMASK base and slice, clear words, and DCC base. The chunk then begins `CB_COLOR7_BASE` and `CB_COLOR7_PITCH`.

Common field patterns include 1-bit enable/disable flags, 2- to 5-bit enum selectors, packed low/high coordinate or sample fields, 11- to 22-bit tile count fields, full 32-bit payload/base/clear-word fields using `0xFFFFFFFFL`, and high-bit flags using masks such as `0x80000000L`.

## Control Flow

There is no executable control flow. The effective flow is compile-time substitution:

1. Driver code includes this generated register mask header through the ASIC register include stack.
2. Register programming helpers combine caller values with the matching shift/mask symbols.
3. The encoded value is written to, or decoded from, GPU MMIO/context registers described by companion address headers.

Hardware sequencing is implied by register semantics rather than implemented here. Fields named for update enables, draw initiators, stream-out state, shader stage enables, compression controls, and interrupt/event initiators are control points for GPU command submission paths outside this header.

## State Model

This header does not own mutable C state. It names bitfields in hardware/context state:

- Color blend and render-target state for CB blend slots 4-7 and color target slots 0-7.
- Depth/stencil state for depth testing, stencil comparisons, EQAA, HTILE layout, shader depth/stencil exports, and alpha-to-mask behavior.
- Geometry pipeline state for draw source selection, primitive grouping, tessellation limits/distribution, GS/ES/VS ring sizes and offsets, shader stage enablement, primitive ID behavior, and NGG controls.
- Rasterizer state for clipping, culling, polygon offset, line/point setup, VRS, AA sample positions, conservative rasterization, binner behavior, and screen-space shader controls.
- Stream-out state for four stream-out buffers, opaque draw offsets/fill-size values, vertex strides, and stream-out configuration.
- Color buffer state for target base addresses, tile and slice limits, view/mip selection, format/number type/component swap, CMASK/FMASK/DCC compression state, clear words, and auxiliary surface bases.

The authoritative state is in GPU registers or command processor context images. These macros are symbolic views over those bit positions.

## Dependencies

Direct dependencies are limited to the C preprocessor and consumers that reference the exact generated names. This chunk depends on consistency with:

- companion GC 10.3.0 register address headers that define the register offsets for these field masks;
- AMDGPU/DRM register access helpers that expect paired `__SHIFT` and `_MASK` symbols;
- command submission, graphics pipeline, depth/color buffer, and rasterization setup code that maps driver state into these fields;
- the generated register database or hardware specification that supplied the bit positions.

No kernel APIs, standard-library APIs, or local helper functions are invoked in this chunk.

## Risks

- Boundary incompleteness: line 22390 starts mid-register at `CB_BLEND4_CONTROL__ENABLE__SHIFT`, so earlier `CB_BLEND4_CONTROL` field shifts are outside this chunk. Line 24813 ends before `CB_COLOR7_PITCH__FMASK_TILE_MAX_MASK`.
- Silent ABI risk: these constants are hardware ABI. A wrong shift or mask compiles normally but can program unrelated bits in graphics, depth/stencil, rasterizer, stream-out, or color-buffer registers.
- Repetition risk: `CB_COLOR0` through `CB_COLOR6` repeat nearly identical layouts, as do stream-out buffer groups and AA sample-location groups. Generator or manual copy errors may be hard to detect by inspection.
- Signedness/width risk: constants use the `L` suffix and include high-bit/full-width masks such as `0x80000000L` and `0xFFFFFFFFL`; consumers should keep calculations in unsigned register-width types.
- Cross-register sequencing risk: fields for DCC/CMASK/FMASK, HTILE, shader stages, draw initiation, stream-out, and update/event controls must be programmed in a legal order by callers. This header provides encodings but no validation or ordering guarantees.

## Unresolved Cross-Chunk References

- Previous chunk must provide the start of `CB_BLEND4_CONTROL`, including its comment marker and earlier shift macros for color/alpha blend fields.
- Next chunk must provide the remainder of `CB_COLOR7_PITCH` and the rest of the `CB_COLOR7` color-target descriptor group.
- Whole-file analysis should correlate these field macros with GC 10.3.0 register offset definitions, because this file names fields but not addresses.
- Consumer behavior for draw setup, DB/CB programming, stream-out setup, NGG/tessellation configuration, and compression/tile metadata handling must be resolved in implementation files that use these macros.


### chunk_4427237c9a3f_0011 lines 24814-27466

# Chunk Research: chunk_4427237c9a3f_0011

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_sh_mask.h`
Line range: 24814-27466

## Scope

This chunk is a generated AMD GPU GC 10.3 register field header fragment. It contains C preprocessor `#define` constants for register bit shifts and masks; it does not define functions, structs, runtime control flow, or storage. The macros are consumed by driver code together with the matching offset/default headers to compose, decode, and validate MMIO register values for this ASIC generation.

The range starts in the middle of the `CB_COLOR7_PITCH` register group, then finishes color-buffer target 7 metadata and auxiliary base-extension macros. It then enters the `gc_gfxudec` address block with command processor, scratch, DMA, coherency, geometry, rasterization, shader cache, depth-buffer, GDS, and SPI remap fields. The chunk next enters `gc_cprs64dec` for MES control/status fields, and ends inside `gc_gusdec` GUS/SDP arbitration and credit-reservation fields.

## APIs and Macro Interfaces

The public interface is a set of naming-convention macros:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for the field within a 32-bit register value.
- `<REGISTER>__<FIELD>_MASK`: field mask already shifted into register position.

Visible macro families include:

- `CB_COLOR7_*`: color target 7 slice/view/info/attribute/DCC/CMASK/FMASK/clear-word/DCC-base fields. `CB_COLOR7_INFO` exposes format, number type, component swap, fast clear, compression, blend, FMASK, DCC, CMASK address type, and tiling flags. `CB_COLOR7_DCC_CONTROL` exposes DCC compression policy and lossy precision controls.
- `CB_COLOR[0-7]_{BASE,CMASK_BASE,FMASK_BASE,DCC_BASE}_EXT`: 8-bit high address-extension fields for color, CMASK, FMASK, and DCC base registers.
- `CB_COLOR[0-7]_ATTRIB2` and `CB_COLOR[0-7]_ATTRIB3`: repeated per-render-target metadata for mip dimensions, max mip, width/height, depth, metadata linearity, color/FMASK swizzle modes, resource type/level, pipe alignment, and VRS rate hint enable.
- `CP_*` and `SCRATCH_*` in `gc_gfxudec`: EOP fence/writeback addresses and data, stream-out and primitive counters, pipe stats, scratch registers and atomics, append/fence registers, DMA control and address registers, coherency registers, indirect-buffer offsets and bases, metadata bases, draw/dispatch/index addresses, and command buffer sizing.
- `RLC_GPM_PERF_COUNT_*`, `GRBM_GFX_INDEX`, `VGT_*`, `GE_*`, `WD_*`, `IA_MULTI_VGT_PARAM_PIPED`, and `PA_SC_*`: graphics indexing, primitive/topology, streamout, geometry, work distributor, pipeline trap/screen extent, and line stipple fields.
- `SQ_THREAD_TRACE_USERDATA_*`, `SQC_CACHES`, `TA_CS_BC_BASE_ADDR*`, and `DB_*`: shader trace userdata, shader cache control/status, texture address base, depth occlusion, and z-pass counter fields.
- `GDS_*`: GDS read/write/burst, atomic, GWS resource, ordered-append, and ring-size fields.
- `SPI_*_REMAP`: reserved full-register masks for SPI remap registers.
- `CP_MES_*` in `gc_cprs64dec`: MES program counter/vector, pipe resets/active bits, priorities, interrupt state, scratch/data registers, RISC-style status/cause/cycle/time/instruction/vendor/mhart registers, I-cache/D-cache operations, doorbell controls, general-purpose registers, DM index/data, and perf/interrupt status fields.
- `GUS_*` in `gc_gusdec`: IO/DRAM combine flush controls, age-rate/age-coefficient/queuing/fixed/urgency/quantum priorities, group burst limits, SDP arbitration final controls, VC priority, credits, tag reserves, and the start of VCC reserve credits.

These definitions are intended for compile-time use in expressions such as `(value << FIELD__SHIFT) & FIELD_MASK`, `reg & FIELD_MASK`, or driver helper macros that set/clear fields.

## Control Flow

There is no executable control flow in this chunk. The ordering is generated data flow:

1. Complete the color-buffer target 7 mask sequence started in the previous chunk.
2. Emit repeated color-buffer extension and attribute groups for render targets 0 through 7.
3. Open `// addressBlock: gc_gfxudec` and list command-processor, graphics, cache, DB, GDS, and SPI-remap register fields.
4. Open `// addressBlock: gc_cprs64dec` and list MES control/status/register fields.
5. Open `// addressBlock: gc_gusdec` and list GUS arbitration, priority, burst, SDP QoS, credit, and reserve fields.

The comments are the only local structure. They group macros by register and address block, and downstream readers should treat them as register-map metadata rather than behavior.

## State and Data

This chunk introduces only preprocessor symbols. It does not allocate data, mutate state, perform MMIO, or define initialization order. The state represented by the macros is external hardware state in GC 10.3 registers.

Notable field-state categories visible here:

- Render-target state: color buffer format, layout, compression, DCC behavior, auxiliary surface base extensions, mip geometry, swizzle modes, and resource-level metadata.
- Command processor state: EOP completion writes, fences, streamout/stat counters, scratch registers, DMA commands, indirect-buffer bases/sizes, coherency windows, index/dispatch/draw addresses, and completion bits.
- Graphics pipeline state: primitive/index controls, geometry and work-distributor bounds, streamout buffer fill sizes, user VGPR enables, stereo/trap/screen extent registers, and cache-control bits.
- GDS/GWS/OA state: direct read/write registers, atomic operand/result registers, global wave sync resource counters, ordered append address/control, and ring sizing.
- MES state: program/vector pointers, pipe reset/active/priority controls, interrupt and scratch registers, machine status/cause/time/cycle counters, cache operations, doorbells, general-purpose registers, and performance/interrupt status.
- GUS/SDP state: IO and DRAM arbitration weights, aging, queuing, urgency modes, quantum thresholds, burst limits, virtual-channel priorities, tags, credits, and reserve pools.

Several fields expose reserved/unused bits as masks, including `SCRATCH_REG_ATOMIC__reserved*`, `UCONFIG_RESERVED_REG*`, `GDS_*__UNUSED*`, and full-width `SPI_*_REMAP__RESERVED_MASK`. Those symbols make reserved-bit handling explicit but do not define safe values by themselves.

## Dependencies

This header fragment depends on the surrounding generated header contract:

- The include guard, copyright, and generation context are outside this chunk near the top of `gc_10_3_0_sh_mask.h`.
- Register address offsets are not defined here; consumers must include the matching `gc_10_3_0_offset.h` symbols when performing MMIO.
- Reset/default values are not defined here; consumers must use the matching `gc_10_3_0_default.h` where defaults matter.
- Field names and widths are tied to AMD GC 10.3 hardware documentation or generator input. Similar names in other ASIC-generation headers are not guaranteed to have identical bit layouts.
- Driver code must supply the read/write helpers and any field-preparation helpers; this chunk only provides constants.

## Risks and Edge Cases

- The chunk boundaries split register groups. Line 24814 is only `CB_COLOR7_PITCH__FMASK_TILE_MAX_MASK`; the corresponding register comment and shift fields are in the previous chunk. Line 27466 ends before `GUS_SDP_VCC_RESERVE0__VC4_CREDITS_MASK`, which appears in the next chunk.
- Masks use `L`-suffixed constants such as `0x80000000L` and `0xFFFFFFFFL`. On uncommon C ABIs where `long` width differs from expectations, expression signedness and promotion may matter; Linux driver code normally relies on fixed-width register helper patterns to avoid this becoming observable.
- Many address fields are split into low/high registers and some low fields begin at bit 2 or bit 5, reflecting alignment requirements. Consumers must not treat the masks as full unaligned byte addresses.
- `*_HI` address masks are often only `0x0000FFFFL` or `0x000000FFL`; using them with wider physical addresses requires the matching high-address convention from the hardware programming sequence.
- Reserved and obsolete fields are exposed. Writing reserved masks directly can be unsafe unless the relevant programming guide or existing driver sequence says the bits are writable.
- Repeated per-target/per-pipe macro names are easy to mix up by index, especially `CB_COLOR[0-7]_*`, primitive counter slots 0-3, streamout buffers 0-3, and MES/GUS pipe/group indices.
- Typos inherited from the generated register database, such as `CP_SAMPLE_STATUS__Z_PASS_ACITVE`, are part of the API. Correcting spelling locally would break consumers that use the generated symbol.
- The GUS priority and quantum fields encode many small adjacent fields. Incorrect shifts or masks would change arbitration behavior, so cross-version copy/paste must be avoided.

## Unresolved Cross-Chunk References

- The `CB_COLOR7_PITCH` register group begins in chunk 0010; this chunk only contains its final `FMASK_TILE_MAX_MASK` line.
- The `GUS_SDP_VCC_RESERVE0` group continues in chunk 0012 with `VC4_CREDITS_MASK` before moving to `GUS_SDP_VCC_RESERVE1` and later GUS registers.
- Earlier chunks define the start of the color-buffer address block and the complete `CB_COLOR0` through `CB_COLOR6` base/info/control groups that this chunk mirrors for target 7 and extends through ATTRIB2/ATTRIB3.
- Later chunks are needed to complete the GUS/SDP request-control, miscellaneous, latency, error, and any following GC register blocks.
- Actual consumers of these macros are outside this header; this chunk does not show which AMDGPU modules include the GC 10.3 register masks or which registers are programmed during device bring-up, command submission, cache management, or MES operation.


### chunk_975973d785cd_0012 lines 27467-30105

# Chunk Research: chunk_975973d785cd_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_sh_mask.h`
Line range: 27467-30105

## Scope

This chunk is a middle slice of the generated GFX10.3.0 graphics-core register shift/mask header. It contains C preprocessor constants for hardware register bitfields only: every substantive definition is a `#define` ending in `__SHIFT` or `_MASK`.

The range starts at the final mask line for `GUS_SDP_VCC_RESERVE0`, then covers complete field definitions for GUS, GL1, CH/CHA/CHC/CHCG, GL2/GL2A, several performance-counter data address blocks, VM L2 and SDMA performance-counter data blocks, and much of the `gc_perfsdec` performance-counter select block. It ends partway through `SQ_PERFCOUNTER_CTRL`, after the first five enable-field shift macros and before the remaining shifts and all masks for that register.

No functions, structs, enums, typedefs, inline helpers, or executable statements are present. The visible range has 2,639 lines, 497 register/comment markers, 1,062 visible `__SHIFT` defines, and 1,058 visible `_MASK` defines. The shift/mask count mismatch is caused by chunk boundaries that split complete register definitions.

## APIs And Data Defined

- The public surface is macro constants named `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- `__SHIFT` constants give the bit position of a field within a 32-bit MMIO register.
- `_MASK` constants give the already-shifted bitmask for the same field.
- Most macros use `L`-suffixed hexadecimal masks, including full-width fields such as `0xFFFFFFFFL` and high-bit fields such as `0x80000000L`.
- Register comment lines group the generated defines by register and by address block. Visible address blocks are `gc_gl1dec`, `gc_chdec`, `gc_gl2dec`, `gc_perfddec`, `gc_gcvml2prdec`, `gc_gcvml2perfddec`, `gc_sdma0_sdma0perfddec`, `gc_sdma1_sdma1perfddec`, `gc_sdma2_sdma2perfddec`, `gc_sdma3_sdma3perfddec`, and `gc_perfsdec`.

Major visible register families include:

- GUS SDP reservation and request control fields: VC credit reservation for `GUS_SDP_VCC_RESERVE1` and `GUS_SDP_VCD_RESERVE0/1`, request pass/power override controls, inner-domain mode, latency-sampling filters, error status/clear bits, SDP enable, and write-response FIFO threshold.
- GUS L1 counter fields: repeated `COUNT` full-width fields for channel 0/1 and SA0-SA3 command/data/data_u in/out counters.
- GL1/GL1C fields: DRAM burst mask, arbiter busy status, pipe steering, GL1C input/output FIFO status, GL2 stall status, tag/status bits, UTCL0 control/status/retry fields, GPUVM invalidation mode, snoop control, page-size behavior, and clock-gating disable bits.
- CH/CHA/CHC/CHCG fields: channel arbitration control, burst control, request/data credit programming, client free-delay nibbles, pipe steering, VC5 enable, CHC and CHCG buffer/credit controls, status/busy/stall fields, inflight request counters, and latency FIFO state.
- GL2/GL2A fields: L2 cache control, metadata and writeback behavior, address-match masks/sizes, writeback/invalidate done bit, soft reset halt bit, CM control/stall fields, MDC prefetch controls, load-balance counter controls/data/selectors, GL2A address/priority disables, and GL2 pipe-to-channel steering.
- Performance-counter data registers: many `*_PERFCOUNTER*_LO` and `*_HI` registers expose full-width `PERFCOUNTER` or `PERFCOUNTER_HI` fields for CP, GRBM, GE, PA, SPI, SQ, SX, GDS, TA, TD, TCP, GL2, GL1, CH, CB, DB, RLC, RMI, UTCL1, GCR, PA_PH, CHA, GUS, VM L2, SDMA0-SDMA3, and related blocks.
- Performance-counter select/control registers: CPG/CPC/CPF selectors, CP perfmon control, TC perf window selects, latency stats selects, draw-object/window controls, GRBM global and per-SE user-defined busy masks, GE1/GE2/PA/SPI/SQ counter selectors, SPI bins, and the beginning of SQ perfcounter control.

## Control Flow

There is no runtime control flow in the chunk. These macros influence runtime behavior only when included by AMDGPU, KFD, SDMA, power-management, or profiling code that reads or writes GFX10.3.0 MMIO registers.

The consuming pattern is normally:

1. Include `gc_10_3_0_offset.h` for register addresses and `gc_10_3_0_sh_mask.h` for bitfields.
2. Read or compose a 32-bit register value through helpers such as `RREG32`, `WREG32`, `WREG32_P`, `REG_SET_FIELD`, `REG_GET_FIELD`, or token-pasting field helpers.
3. Clear the relevant `_MASK`, insert a value shifted by `__SHIFT`, or extract a field by masking and shifting down.
4. Write the updated value back to the hardware register or use extracted status/counter values in driver decisions.

The chunk also supports indirect control in performance tooling: select registers determine which hardware events are counted, counter data registers expose sampled counts, and status fields can drive wait/poll/error paths in consumers outside this header.

## State And Data Effects

- The chunk itself is immutable compile-time data and performs no reads, writes, allocation, locking, or error handling.
- Consumer writes using these masks can change graphics memory-system behavior, cache policies, VM invalidation behavior, arbitration, pipe/channel steering, clock-gating behavior, SDP request handling, and performance-counter selection.
- Consumer reads using these masks can observe FIFO pressure, arbiter busy state, tag stalls, GPUVM fault/retry/PRT status, cache-controller state, inflight request counts, draw-window counters, latency statistics, and performance-counter values.
- Counter register pairs with `LO`/`HI` fields form 64-bit logical counter values in consumer code even though each macro describes a 32-bit register field.
- Repeated selector forms encode multiple event selectors in one register, such as `PERF_SEL`, `PERF_SEL1`, `PERF_SEL2`, `PERF_SEL3`, plus mode fields. Positional field integrity is therefore part of the state contract.

## Dependencies

- This header depends on its generated register-offset companion, typically `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h`, to identify the MMIO addresses whose fields are described here.
- Known include consumers in this tree include `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/vangogh_ppt.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v10_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_sdma.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v2_1.c`, and `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v5_2.c`.
- Consumers depend on AMD register helper macros and MMIO functions that use `__SHIFT` and `_MASK` constants by token pasting or direct reference.
- The meaning of event selector values is not defined in this chunk; performance-monitor users need the matching hardware documentation or generated event lists to map numeric selector values to events.
- The surrounding generated header supplies definitions before and after this range, including partial register definitions split by the requested boundaries.

## Risks And Invariants

- Numeric fidelity is the main invariant. A single wrong shift or mask can silently program the wrong hardware bitfield.
- Shift and mask pairs must stay aligned: `mask >> shift` should represent the intended field width. The chunk boundaries prevent this check for the first visible `GUS_SDP_VCC_RESERVE0` line and for the trailing partial `SQ_PERFCOUNTER_CTRL`.
- Exact macro names are API surface. Token-pasting helpers rely on spelling, suffix order, and register/field names such as `REG__FIELD__SHIFT` and `REG__FIELD_MASK`.
- Some names intentionally contain repeated `MASK`, for example user-defined busy-mask fields ending in `_MASK_MASK`; this is generated naming, not a typo.
- Many blocks are regular but not identical. `GRBM_PERFCOUNTER*_SELECT`, `GRBM_SE*_PERFCOUNTER_SELECT`, `SPI_PERFCOUNTER*_SELECT`, and `SQ_PERFCOUNTER*_SELECT` have similar layouts with different field widths and busy-mask sets; mechanical copy edits can compile while changing profiling behavior.
- Full-width masks such as `0xFFFFFFFFL` describe whole-register data fields. Treating them as signed values or narrowing them in downstream tooling can corrupt extraction or formatting.
- High-bit masks such as `0x80000000L` rely on unsigned-style bit operations in consumers. Static analysis or ports should avoid signed-overflow assumptions.
- Status and clear fields share registers in several places, such as `GUS_ERR_STATUS__CLEAR_ERROR_STATUS_MASK`; writes must preserve unrelated status bits according to the hardware write semantics, which are not documented in this header.
- Generated register order is not runtime control flow, but it is useful for correlating with offset headers and hardware docs. Reordering may harm generated-diff review and external tooling even if C compilation still succeeds.

## Unresolved Cross-Chunk References

- Line 27467 is only `GUS_SDP_VCC_RESERVE0__VC4_CREDITS_MASK`; the corresponding register comment and all shifts plus earlier masks are before this chunk.
- `SQ_PERFCOUNTER_CTRL` starts at line 30100 but continues after line 30105 with additional shift macros and all mask macros.
- The include guard, file license, and earlier GC register field blocks are outside this range.
- The rest of `gc_10_3_0_sh_mask.h` after this chunk contains more SQ perfcounter control fields and later register bit definitions needed for a complete per-file view.
- The matching offset addresses, base indexes, and register access call sites are outside this chunk, so this report cannot validate absolute addresses or all runtime paths using these fields.
- Hardware event encodings for `PERF_SEL*`, counter modes, SPM modes, and perf modes are not visible here.


### chunk_d052ecad6a72_0013 lines 30106-32570

# Chunk Research: chunk_d052ecad6a72_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_sh_mask.h`  
Line range: 30106-32570

## Scope

This chunk is a generated AMD GC 10.3.0 ASIC register field header slice. It exports C preprocessor constants only: `__SHIFT` bit offsets and `_MASK` bit masks for MMIO register fields. There are no functions, structs, loops, branches, locks, allocations, or direct register reads/writes in this range.

The range starts inside `SQ_PERFCOUNTER_CTRL`, immediately after several shader-stage enable shifts were defined in the previous chunk, and ends inside `RLC_PG_CNTL` before all of that register's masks are visible. Most of the visible surface is performance counter selection/control for graphics blocks, followed by RLC streaming performance monitor, VM/SDMA performance counters, RTAVFS controls, and the start of core RLC control/power-management definitions.

## Exported APIs and Macro Families

- `SQ_PERFCOUNTER_CTRL` tail macros expose shader-stage perf counter enables (`PS`, `VS`, `GS`, `ES`, `HS`, `LS`, `CS`), counter rate, flush disable, and per-ME/per-pipe performance disable bits. `SQ_PERFCOUNTER_CTRL2` adds a `FORCE_EN` bit.
- `GCEA_PERFCOUNTER*` and `GUS_PERFCOUNTER*` macros define GC global/event accumulator style counter selection, compare mode/value fields, range-style config registers with `ENABLE`/`CLEAR`, and result-control registers with start/stop trigger, `ENABLE_ANY`, `CLEAR_ALL`, and stop-on-saturate bits.
- Graphics pipeline perfcounter selector families cover `SX`, `GDS`, `TA`, `TD`, `TCP`, `GL2C`, `GL2A`, `GL1C`, `CHC`, `CHCG`, `CB`, `DB`, `RMI`, `GCR`, `UTCL1`, `PA_PH`, `GL1A`, and `CHA`. The common pattern is `PERF_SEL`, optional `PERF_SEL1/2/3`, `CNTR_MODE` or `COUNTER_MODE`, and `PERF_MODE*` fields. Some registers only expose a single selector.
- `CB_PERFCOUNTER_FILTER` adds color-block perf filtering fields for sample mask, color mask, stencil reference/mask, shader mask, surface/slab fields, and depth/stencil target selection.
- `RLC_SPM_*` macros define the RLC streaming performance monitor programming surface: ring base/size/read/write pointers, segment sizes and thresholds, SE/global mux-select indirect address/data registers, sample and mux skew controls, sample-delay indirect registers, accumulator data/control RAM address/data, accumulator status/control/mode/threshold/sample count/write count, SWA variants, virtual pause/status, and gfx clock high/low count fields.
- `RLC_PERFMON_*`, `RLC_PERFCOUNTER*`, and `RLC_GPU_IOV_PERF_CNT_*` expose RLC performance monitor state, two RLC counter selects, IOV perf counter enable/mode/reset, VFID/CNT_ID addressed read/write data windows, and perfmon clock state.
- `GCMC_VM_L2_PERFCOUNTER*_CFG`, `GCUTCL2_PERFCOUNTER*_CFG`, and their `*_RSLT_CNTL` registers describe VM L2 and GC UTCL2 performance counter config/result control blocks. They use repeated `PERF_SEL`, `PERF_SEL_END`, `PERF_MODE`, `ENABLE`, and `CLEAR` fields plus start/stop/clear/result control fields.
- `GCVML2_PERFCOUNTER2_*` macros define VM L2 performance counter select/select1/mode registers with four selectable events and four compare modes/values.
- `SDMA0` through `SDMA3` perf counter macros define per-engine `PERFCNT_PERFCOUNTER{0,1}_CFG`, result-control, misc control, and select/select1 registers. They repeat across the four SDMA instances.
- `GRTAVFS_*` and `RTAVFS_*` macros expose RTAVFS register address/data accessors, read/write control/status, target frequency request, target voltage valid state, soft reset, PSM sample control, and clock mux/force fields.
- `RLC_*` core macros starting at `gc_rlcdec` expose RLC enable/step/cache controls, F32 ucode thread versions, busy status, memory sleep delays, SMU/RLCV safe-mode command/message/response fields, GPM timer programming/status/interrupts, legacy interrupt status/clear, load-balancer counters/control, MGCG control, jump table restore, PG delay, clock count capture, ucode flags, GPM thread reset, CP DMA completion flags, clock count control/status, RLCG doorbell control/status/data, CGTT/MGCG override, GPU clock 32-bit selector/data, and the beginning of `RLC_PG_CNTL`.

## Control Flow and Programming Model

This header has no executable control flow. The field names describe hardware programming flows that driver code implements elsewhere:

- Perf counter programming generally follows a select/config/control/readback model: choose `PERF_SEL` fields, select counter modes, enable or clear counters, optionally define start/stop triggers, then read result registers outside this chunk's direct scope.
- Many selector families pack multiple events into one 32-bit register: primary/secondary selections usually start at bits `0x0` and `0xa`, counter mode at `0x14`, and perf modes in the upper nibbles. `*_SELECT1` registers commonly carry selectors 2 and 3 plus their modes.
- RLC SPM programming appears stateful and staged: configure ring base/size and segment sizes, program global/SE mux selectors through address/data pairs, tune skew/sample delay, set accumulator RAM addresses/data, arm or strobe accumulation/SPM/SWA controls, then poll `RLC_SPM_ACCUM_STATUS` and read counters.
- RLC GPU IOV perf counter access is indirect: `RLC_GPU_IOV_PERF_CNT_*_ADDR` selects `VFID` and `CNT_ID`, then read/write data registers carry the 32-bit counter data. The `CNTL` register gates enable, mode selection, and reset.
- RTAVFS access is also indirect: address and write-data registers feed `GRTAVFS_RTAVFS_REG_CTRL` write/read enables, and `GRTAVFS_RTAVFS_REG_STATUS` reports write acknowledgement or read-data validity.
- RLC core control/status fields imply sequences around enabling F32 RLC execution, stepping, checking busy bits, coordinating safe-mode command/response with SMU or RLCV, programming GPM timers and interrupts, and managing clock/power-gating controls.

## State Represented

The macros represent hardware state layouts, not software-owned state.

- Perfcounter state includes event selectors, selector modes, compare modes/values, counter ranges, enable/clear bits, trigger configuration, soft reset bits, clock gating state, and filter criteria.
- RLC SPM state includes ring buffer base/size/pointers, segment sizing for global and shader-engine streams, mux-select RAM addressing/data, sample delay/skew parameters, accumulator controller/data RAM windows, completion/overflow/armed/in-progress flags, automatic accumulation/SPM/SWA enable flags, and virtual sampling pause status.
- VM, UTCL, RMI, GCR, UTCL1, PA, cache, color/depth, and SDMA perf state is exposed through repeated selector/config/result-control fields. The chunk does not include event enum tables, so field values are opaque hardware IDs.
- RTAVFS state includes target frequency and voltage request/valid bits, sampled PSM count, reset override, and clock source/force state.
- RLC state includes enable/cache/step controls, ucode thread version fields, busy status for RLC subblocks and threads, memory light/deep sleep controls, safe-mode command/response payloads, timestamp counters, GPM timers and interrupt status/clear bits, load-balancer counters, memory clock-gating controls, GPU clock sampling/capture controls, doorbell configuration/data/status, CGTT/MGCG override bits, and the first visible power-gating controls.

## Dependencies and Consumers

This slice depends only on C preprocessor inclusion and the AMD generated ASIC register naming convention. It is intended to be paired with the matching GC 10.3.0 register offset/base-index header so that these masks and shifts can be applied to concrete MMIO addresses.

Consumers are AMDGPU kernel driver code paths that compose register values, update bitfields, poll status, or decode readback using macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, or equivalent generated register helpers. Semantic dependencies not present here include hardware event ID enumerations, legal values for multi-bit modes, register access ordering, clock/power domain prerequisites, write-one-to-clear behavior, reset defaults, and synchronization requirements around RLC/SMU/RLCV interactions.

## Risks

- The chunk begins mid-register. `SQ_PERFCOUNTER_CTRL__PS_EN__SHIFT` through `HS_EN__SHIFT` and the register comment are outside this line range, so this report cannot stand alone as a complete `SQ_PERFCOUNTER_CTRL` definition.
- The chunk ends mid-register. `RLC_PG_CNTL` masks after `CP_PG_DISABLE_MASK`, including visible shift fields for CHUB/SMU handshakes, ultra-low-voltage enable, and reserved ranges, continue in the next chunk.
- Repeated perf counter families are easy to misuse because similarly named registers differ subtly in field width. For example, some blocks use 10-bit `PERF_SEL` masks while RMI/GCR use 9-bit selector masks and some counters omit secondary selector or mode fields.
- Reserved masks are explicitly defined for many RLC/SPM/RTAVFS registers. Driver writes must preserve or intentionally program only documented fields; broad writes risk touching reserved bits.
- Status, clear, ack, reset, strobe, and enable bits sit near each other in several blocks. The header does not encode whether a bit is write-one-to-clear, self-clearing, level-sensitive, or requires polling, so consumers must rely on hardware documentation and surrounding driver sequences.
- Incorrect shift/mask values in this generated header can corrupt adjacent MMIO fields, with possible effects including bad performance data, failed SPM capture, SDMA/VM counter misconfiguration, RLC hangs, invalid power-gating state, or broken SMU/RLC handshakes.

## Unresolved Cross-Chunk References

- Lines before 30106 contain the start of `SQ_PERFCOUNTER_CTRL` and preceding `SQ_PERFCOUNTER*_SELECT` definitions, which are needed to understand the complete SQ perf counter block.
- Later lines continue `RLC_PG_CNTL` with the remaining masks and then likely continue the `gc_rlcdec` register block with thread priority/enable, doorbell range, CGCG/CGLS controls, and other RLC power-management fields.
- Companion address headers for GC 10.3.0 are required to map every macro family here to its MMIO offset and instance/base index.
- Driver source outside this header is required to resolve valid event IDs, enum meanings for perf modes/counter modes, SPM ring programming order, safe-mode message values, RTAVFS indirect access protocol, timer interrupt semantics, and RLC power-gating sequencing.


### chunk_73670345c025_0014 lines 32571-35049

# Chunk Research: chunk_73670345c025_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_sh_mask.h`
Line range: 32571-35049

## Scope

This chunk is a generated AMDGPU GC 10.3.0 register shift/mask header segment. It contains preprocessor constants only: field `__SHIFT` positions and field `_MASK` values for RLC, RLCS, RLC SPP, doorbell, UTCL, and GC power/clock-gating registers. There are no functions, structs, enums, include directives, or executable statements in the requested range.

The range starts inside the `RLC_PG_CNTL` definition block: earlier lines define the `RLC_PG_CNTL__...__SHIFT` fields and the first masks, while this chunk begins at `RLC_PG_CNTL__CHUB_HANDSHAKE_ENABLE_MASK`. The range ends inside `CGTT_SC_CLK_CTRL1`: several masks for that register continue in the next chunk.

## APIs And Data Defined

The public surface is a set of C preprocessor macros consumed by AMDGPU register programming code. Each register field is represented by one or both of:

- `REGISTER__FIELD__SHIFT`, the least-significant bit index used when packing or extracting a field.
- `REGISTER__FIELD_MASK`, the bitmask used with read/modify/write helpers.

The chunk contains 2,154 `#define` entries. About 208 of the visible macros describe reserved fields; those are still significant because they document bit ownership and help preserve unrelated bits during masked writes.

Major register families covered here include:

- RLC power and load-balancing controls: tail of `RLC_PG_CNTL`, `RLC_DYN_PG_STATUS`, `RLC_DYN_PG_REQUEST`, `RLC_PG_DELAY`, `RLC_WGP_STATUS`, WGP init/always-active/always-on masks, `RLC_LB_PARAMS`, `RLC_LB_DELAY`, `RLC_MAX_PG_WGP`, and `RLC_AUTO_PG_CTRL`.
- RLC GPM and SMU interfaces: GPM thread priority/enable, general-purpose registers `RLC_GPM_GENERAL_0` through `RLC_GPM_GENERAL_16`, GPM interrupt disable/force/status registers, `RLC_SMU_MESSAGE`, `RLC_SMU_COMMAND`, `RLC_SMU_ARGUMENT_1` through `_4`, `RLC_SMU_GRBM_REG_SAVE_CTRL`, and `RLC_SMU_CLK_REQ`.
- Doorbell and command routing fields: `RLC_RLCG_DOORBELL_RANGE`, `RLC_RLCV_DOORBELL_*`, `RLC_RLCP_DOORBELL_*`, `RLC_XT_DOORBELL_*`, `RLC_CPAXI_DOORBELL_MON_*`, `RLC_RLCS_MP1_RLC_DOORBELL_CTRL`, and SRM command/index/data registers.
- SerDes access fields: `RLC_SERDES_RD_INDEX`, `RLC_SERDES_RD_DATA_0` through `_3`, `RLC_SERDES_MASK`, `RLC_SERDES_CTRL`, `RLC_SERDES_DATA`, and `RLC_SERDES_BUSY`.
- SPM/SPP/profiling fields: `RLC_SPM_*`, `RLC_SPP_CTRL`, shader profile enable and SSF capture/threshold fields, SPP inflight read fields, SPP status/private-stat fields, CAM address/data fields in `gc_rlcrdec`, and reset/PBB info fields.
- UTCL and prewalker fields: `RLC_GPM_UTCL1_CNTL_0` through `_2`, `RLC_SPM_UTCL1_CNTL`, UTCL error/status registers, `RLC_PREWALKER_UTCL1_*`, and `RLC_RLCS_UTCL2_CNTL`.
- RLCS decode block fields: exception registers, CGCG request/status, SMU GFX clock status/control, SOC/GFX deep-sleep controls, duplicated `RLC_RLCS_GPM_STAT`, power-brake controls, IH semaphore/control/status fields, CP/SPM interrupt controls and info, bootload status and ID-loaded bitmaps, GRBM idle/busy status, GRBM soft reset, LB/WGP read/status/control fields, and KMD log controls.
- GC power decode fields beginning at `// addressBlock: gc_pwrdec`: `CGTS_*` TCC/status/readback registers and `CGTT_*_CLK_CTRL` clock-gating controls for SPI, SPIS, PC, BCI, VGT, IA, WD, GS/NGG, PA, and the beginning of SC clock controls.

Visible address-block markers split the slice into `gc_rlcrdec` at line 33862, `gc_rlcsdec` at line 33887, and `gc_pwrdec` at line 34630. The earlier part of the chunk belongs to the preceding register block established before this range.

## Control Flow

There is no runtime control flow in this chunk. The generated macros influence control flow only where other driver code includes this header and uses the masks in register access paths.

Typical consumers will read a 32-bit register value, test status bits such as `RLC_GPM_STAT__RLC_BUSY_MASK`, `RLC_SERDES_BUSY__RD_PENDING_MASK`, doorbell status bits, bootload ID bits, or clock-gating status bits, and then branch outside this header. Configuration paths will construct register values by shifting field values by the `__SHIFT` macros and masking with the `_MASK` macros before writing hardware registers.

The visible definitions encode several hardware protocols but not their sequencing: RLC power-gating handshakes with SMU/CHUB, RLC GPM and SRM command/status exchange, indexed SerDes reads/writes, doorbell interrupt/stat handling, UTCL error/status reporting, RLCS deep-sleep and clock-change control, and GC clock-gating override/stall behavior.

## State And Side Effects

This header chunk has no storage and mutates no state by itself. Its constants affect driver state indirectly by controlling which hardware register bits are read, preserved, set, or cleared by including C code.

Important hardware state represented by the macros includes:

- Power-gating and clock state for GFX, 3D, WGP, pipeline, CGCG/CGLS, low-bias, deep-sleep, and SMU-driven clock changes.
- RLC firmware/GPM status, including busy flags, register save/restore progress, WGP power transitions, aborted power-down sequences, bootload ID-loaded bitmaps, and firmware-visible general registers.
- Interrupt and event state for SPM, PACE, CP EOF, legacy GPM events, IH semaphores/cookies, EDC events, power-brake changes, and CP stat invalidation.
- Address/range configuration for doorbells, command stream interface buffer (`RLC_CSIB_*`), SRM indexed control, PACE scratch, SPP CAM, UTCL prewalker, and CPAXI doorbell monitor data.
- Clock gating and test/override state in `CGTS_*` and `CGTT_*_CLK_CTRL` registers, especially `ON_DELAY`, `OFF_HYSTERESIS`, `SOFT_STALL_OVERRIDE*`, `SOFT_OVERRIDE*`, `GRP*_OVERRIDE`, `CORE*_OVERRIDE`, `REG_OVERRIDE`, and block-specific override bits.

Because this is a mask header, the correctness invariant is positional: the mask value must match the documented shift and field width for the corresponding hardware register.

## Dependencies

This chunk depends on the broader AMDGPU register header set:

- Companion offset/address headers define the actual register addresses, commonly with `mm*` or `reg*` names. This file only defines field layout.
- Including driver code supplies register I/O helpers such as AMDGPU/SOC15 read, write, and read-modify-write wrappers; none are declared here.
- Bitfield helper macros in driver code may combine these values with shifts and masks, but this chunk does not define those helpers.
- The macro names assume GC 10.3.0 hardware semantics. Reusing them for another ASIC generation depends on the compatibility of that generation's generated headers.

The macros also depend on C preprocessor behavior. They are untyped integer constants with `L` suffixes, so call sites usually rely on implicit conversion to the 32-bit register access type.

## Risks And Edge Cases

- The requested chunk is not a syntactically independent register block. It starts after `RLC_PG_CNTL` has already begun and ends before `CGTT_SC_CLK_CTRL1` is complete, so boundary-aware tooling must merge adjacent chunks to reconstruct those two registers.
- Generated register headers are brittle under manual edits. A one-bit error in a `_MASK`, or a mismatch between a mask and its `__SHIFT`, can silently set reserved bits or fail to program a hardware feature.
- Many registers include reserved fields. Driver code should preserve reserved bits during read/modify/write unless the hardware programming guide explicitly requires a full overwrite.
- Several macros model status/handshake protocols (`BUSY`, `PENDING`, `ACK`, `DONE`, `REQUEST`, `INT_CLEAR`, `BOOTLOAD`, power state changes). The constants alone do not reveal polling timeouts, required write ordering, or clear-on-write semantics.
- Doorbell range fields expose lower and upper address slices with reserved low bits. Callers must use the matching address encoding from the companion register offset/header documentation.
- Clock-gating control registers use repeated but not identical layouts. For example, SPI/SPIS/SPI clock controls share group override patterns, while PC, BCI, WD, GS/NGG, PA, and SC controls have block-specific override bits. Bulk code generation or refactoring should not assume every `CGTT_*_CLK_CTRL` has the same field map.
- Some names preserve generated spelling and case, such as `Ultra_Low_Voltage_Enable` and `CMP_power_status`. Renaming these for style would break existing include users.

## Unresolved Cross-Chunk References

- The beginning of `RLC_PG_CNTL`, including its register comment and most `__SHIFT` definitions, is in the preceding chunk.
- The remaining `CGTT_SC_CLK_CTRL1` masks, and likely `CGTT_SC_CLK_CTRL2` and later GC power clock controls, continue after line 35049.
- The address definitions for these registers are outside this `*_sh_mask.h` slice, probably in the corresponding GC 10.3.0 offset/header files.
- Actual users that program these fields are outside the requested range; this chunk does not show which masks are actively used by GC 10.3.0 initialization, power management, interrupt, debug, or profiling code.
- Hardware sequencing details for RLC power gating, RLCS deep sleep, SerDes access, SRM commands, doorbells, and clock-gating overrides are not visible in this generated mask table.


### chunk_4630a4750cc4_0015 lines 35050-37460

# Chunk Research: chunk_4630a4750cc4_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_sh_mask.h`
Line range: 35050-37460

## Scope

This chunk is a generated AMD GC 10.3.0 register shift/mask header slice. It contains C preprocessor constants only: `REGISTER__FIELD__SHIFT` bit positions and `REGISTER__FIELD_MASK` bit masks for graphics clock-gating, graphics hypervisor decode, RLC virtualization, and SDMA0/SDMA1 virtualization/public register groups. There are no functions, structs, enums, variables, includes, executable statements, or direct MMIO offsets in this range.

The requested range starts in the tail of `CGTT_SC_CLK_CTRL1`, after its shift definitions and first masks have already appeared in the previous chunk. It ends inside `SDMA1_PUB_REG_TYPE1`, before the remaining mask definitions for that register and later SDMA1 public register groups. Within the requested lines there are 2,172 `#define` entries, but the boundary cuts mean this is not a clean set of shift/mask pairs.

## APIs And Register Contracts

The exported API is the macro namespace consumed by AMDGPU register helpers:

- `...__SHIFT` gives the least-significant bit position for a hardware field.
- `..._MASK` gives the raw 32-bit field mask, usually with an `L` suffix.
- Prefixes encode the hardware block or instance, including `CGTT_`, `SQ_`, `CP_`, `GRBM_`, `RLC_`, `SDMA0_`, and `SDMA1_`.

Major visible register groups:

- Clock-gating and clock-control macros for shader/graphics blocks: `CGTT_SC_CLK_CTRL1/2`, `CGTT_SQ_CLK_CTRL`, `CGTT_SQG_CLK_CTRL`, `SQ_ALU_CLK_CTRL`, `SQ_TEX_CLK_CTRL`, `SQ_LDS_CLK_CTRL`, `CGTT_SX_CLK_CTRL0-4`, `TD_CGTT_CTRL`, `TA_CGTT_CTRL`, `CGTT_TCPI_CLK_CTRL`, `CGTT_GDS_CLK_CTRL`, `DB_CGTT_CLK_CTRL_0`, `CB_CGTT_SCLK_CTRL`, `GL2C_CGTT_SCLK_CTRL`, `GL2A_CGTT_SCLK_CTRL`, `GL2A_CGTT_SCLK_CTRL_1`, `CGTT_CP/CPF/CPC/RLC_CLK_CTRL`, `RMI_CGTT_SCLK_CTRL`, `CGTT_TCPF_CLK_CTRL`, `GCR_CGTT_SCLK_CTRL`, `UTCL1_CGTT_CLK_CTRL`, `GCEA_CGTT_CLK_CTRL`, `SE_CAC_CGTT_CLK_CTRL`, `GC_CAC_CGTT_CLK_CTRL`, `GRBM_CGTT_CLK_CNTL`, `GUS_CGTT_CLK_CTRL`, and `CGTT_PH_CLK_CTRL0-3`.
- `gc_hypdec` command processor and graphics management registers: CP microcode address/data windows for PFP, ME, CE, MEC1, and MEC2; ME RAM read/write/data windows; instruction-cache base/control/operation fields for PFP, ME, CE, CPC, and MES; MES instruction/data/local aperture and bound registers; pipe priority; GRBM indexed save/restore selectors and data; CAM remap registers; interrupt-cookie pointer; and shader-engine remap controls.
- RLC virtualization and hypervisor registers: GPU IOV VF enable/config/status registers, SDMA status mirrors, RLCV timer interrupt/control/status fields, VF doorbell status/set/clear, VF masks, hypervisor semaphores, RLC clock controls, PACE timer/status/interrupt fields, IOV scheduler command/status fields, active function identifiers, interrupt status/disable/force fields, firmware checksums, F32 control/reset, SMU/RLC response registers, virtual reset request fields, reset vector bits, bootload size/address, RLC GPM/PACE/IOV/SRM memory windows, scratch/data windows, GTS offset fields, and per-SDMA IOV status/busy mirrors.
- `gc_sdma0_sdma0hypdec` SDMA0 virtualization/public registers: ucode address/data, VM context base/control, active function ID, virtual reset request, VF enable, context-register bitmap groups type0-type3, public-register bitmap groups type0-type3, VM control, and broadcast ucode address/data.
- `gc_sdma1_sdma1hypdec` SDMA1 virtualization/public registers: the same initial virtualization layout as SDMA0 through `SDMA1_PUB_REG_TYPE1`, with the chunk ending before the complete `SDMA1_PUB_REG_TYPE1` mask list.

## Control Flow

There is no local runtime control flow. The file order follows generated hardware metadata order:

1. Finish the visible tail of graphics clock-gating masks from the preceding `CGTT_SC_CLK_CTRL1` definition.
2. Define many GC clock-gating control registers with common `ON_DELAY`, `OFF_HYSTERESIS`, `SOFT_STALL_OVERRIDE*`, and `SOFT_OVERRIDE*` field layouts, plus block-specific overrides such as `MGLS_OVERRIDE`, `PERFMON`, `REG`, `DYN`, read/write/return, DRAM, and PH/SC/SQ/SX-specific clock overrides.
3. Enter the `gc_hypdec` address block and define CP, MES, GRBM, RLC, and GPU IOV virtualization field layouts.
4. Enter `gc_sdma0_sdma0hypdec` and define SDMA0 ucode, VM, reset, VF, context register, and public register bitmap layouts.
5. Enter `gc_sdma1_sdma1hypdec` and define the analogous SDMA1 layouts until the chunk stops partway through `SDMA1_PUB_REG_TYPE1`.

Runtime sequencing is external. Driver code includes this header, combines these field masks with companion register address macros, reads or writes MMIO registers, and applies hardware-specific ordering, polling, and acknowledgement semantics that are not represented here.

## State And Data Effects

This chunk allocates no storage and mutates no software state. It describes stateful hardware fields that downstream code may access:

- Clock-gating state for GC front-end, shader, texture/cache, command processor, RLC, GRBM, UTCL1, GCEA/GUS, PH, DB/CB/GL2, TD/TA, and related blocks. Fields include delay/hysteresis tuning and soft stall/force override bits that can keep sub-block clocks running or bypass normal gating.
- Shader/WGP force-on state via `SQ_ALU_CLK_CTRL`, `SQ_TEX_CLK_CTRL`, and `SQ_LDS_CLK_CTRL`, split into SA0 and SA1 bit ranges.
- CP and MES firmware/program-memory state via ucode address/data registers, ME RAM address/data windows, instruction cache base address, VMID, execute-disable, cache policy, invalidation, and prime/complete status fields.
- GRBM and shader-engine selection state via save/restore index/data selectors, queue/VM/pipe fields, CAM address/remap data, and per-SE remap enable/remap fields.
- RLC/GPU IOV virtualization state for enabled VFs, active function IDs, VF/PF doorbell status, scheduler command execution and status, VM busy status, interrupt forcing/disabling, reset requests, SMU/RLC responses, RLCV and PACE timer status, semaphores, and per-SDMA status/busy mirrors.
- RLC firmware and memory window state for bootload addresses, ucode address/data windows, IRAM/SRM/scratch address/data windows, checksums, and GTS offsets.
- SDMA0/SDMA1 state for ucode loading, VM context base/control, active VF/PF identity, virtual reset requests, VF enablement, context register-group bitmaps, public register-group bitmaps, UTCL1-related public registers, atomic/preop fields, power/clock/control fields, and performance counter selector/result fields.

Some visible fields are command, sticky status, or handshake bits rather than passive configuration. Names such as `CMD_EXECUTE`, `CMD_STATUS`, `INT_CLEAR`, `FORCE_INT`, `RESET`, `VIRT_RESET_REQ`, `DOORBELL_STATUS_SET`, `DOORBELL_STATUS_CLR`, `INVALIDATE_CACHE`, `INVALIDATE_CACHE_COMPLETE`, `PRIME_ICACHE`, `ICACHE_PRIMED`, `EDC_COUNTER_CLEAR`, and `F32_RESET` imply side effects or ordering requirements supplied by hardware documentation and runtime driver code.

## Dependencies

- This slice depends only on the C preprocessor and the surrounding generated header context.
- The macros must be paired with companion GC 10.3.0 register offset/base-index definitions, likely from the matching generated `gc_10_3_0_d.h` style header. This file gives bit layouts but no register addresses.
- Consumers are AMDGPU low-level register helpers and direct MMIO code paths that pack, extract, set, clear, poll, or compare register fields using the `SHIFT` and `MASK` constants.
- Semantic correctness depends on AMD GC 10.3.0 register metadata. Reset values, access permissions, legal enum values, reserved-bit handling, write-one-to-clear behavior, and required programming sequences are outside this chunk.
- SDMA0 and SDMA1 groups depend on prefix consistency. Their virtualization/public register bitmap fields are parallel by name and bit position in this chunk, so usage sites likely expect instance-substitution symmetry.
- The clock-gating groups depend on hardware block-specific interpretation of generic-looking fields. Repeated `SOFT_STALL_OVERRIDE*` and `SOFT_OVERRIDE*` names do not identify the internal clock domain without the register name and ASIC documentation.

## Risks And Invariants

- Boundary risk: the chunk starts inside `CGTT_SC_CLK_CTRL1` masks and ends inside `SDMA1_PUB_REG_TYPE1`; neither boundary register is self-contained in this report range.
- Every `SHIFT` and `MASK` pair must agree on offset and width. A wrong constant compiles cleanly but can corrupt adjacent hardware fields during read-modify-write operations.
- Reserved and spare fields are explicitly named and masked in many registers. Runtime code should preserve reserved bits unless the hardware programming guide says otherwise.
- High-bit masks such as `0x80000000L`, `0xFFFF0000L`, `0xFFFFFFFEL`, `0xFFF80000L`, and `0xFFFFFFFFL` require unsigned 32-bit handling in callers and tooling. Signed arithmetic or narrow integer assumptions can misinterpret these values.
- Clock-gating override fields can materially affect power, performance, hangs, and debug behavior. Treating soft override bits as ordinary feature flags can leave clocks forced on or unexpectedly gated.
- Command/status fields can be edge-sensitive or sticky. Blind read-modify-write on registers containing clear, reset, execute, invalidate, or force bits may trigger commands or clear events unintentionally.
- SDMA context/public register type macros are bitmaps of register groups, not the underlying SDMA register fields themselves. Consumers must not confuse a `SDMA0_PUB_REG_TYPE*__SDMA0_*_MASK` bit with the mask for that named target register.
- Manual edits are high risk because this appears generated and feeds low-level GPU initialization, power, virtualization, firmware loading, and scheduler control paths.

## Unresolved Cross-Chunk References

- The previous chunk contains the beginning of `CGTT_SC_CLK_CTRL1`, including its comment marker and shift definitions before the first visible line in this range.
- The following chunk contains the rest of `SDMA1_PUB_REG_TYPE1`, plus later SDMA1 public register groups such as `SDMA1_PUB_REG_TYPE2/3` and any registers after them.
- Register offsets, base-index macros, address-block base definitions, and include guards are outside this line range.
- Runtime usage sites are outside this header. They are required to determine which fields participate in normal clock-gating setup, CP/RLC firmware loading, SR-IOV scheduling, VF/PF reset, SDMA context save/restore, and SDMA public register virtualization.
- Hardware metadata is outside the chunk; valid values, reset defaults, access modes, reserved-bit write rules, and side-effect semantics remain unresolved.


### chunk_d5c0153418b9_0016 lines 37461-39894

# Chunk Research: chunk_d5c0153418b9_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_sh_mask.h`
Line range: 37461-39894

## Scope

This chunk is a middle slice of the generated GC 10.3.0 ASIC register shift/mask header. It contains 2,166 preprocessor definitions for register fields, all following the generated `#define <REGISTER>__<FIELD>__SHIFT <bit>` and `#define <REGISTER>__<FIELD>_MASK <bitmask>` pattern. There are no functions, structs, enums, includes, executable statements, or runtime branches in this range.

The chunk begins in the final mask definitions for `SDMA1_PUB_REG_TYPE1`, then covers `SDMA1_PUB_REG_TYPE2`, `SDMA1_PUB_REG_TYPE3`, and `SDMA1_VM_CNTL`. It then defines SDMA2 and SDMA3 hypervisor decode type masks, GCVM shared virtualization/IOMMU fields, PSP-visible firewall violation fields, GCVM L2/translation-assist fields, and a large part of the normal SDMA2 decode block. It ends at `SDMA2_PAGE_IB_CNTL`, before the following page IB pointer/base/status registers.

## API Surface

The exposed API is macro-only bitfield metadata for GC 10.3.0 MMIO registers. Consumers pair these macros with matching register address definitions and AMDGPU register helper macros to encode or decode 32-bit hardware register fields.

Major macro groups visible in this chunk:

- `SDMA1_*` tail public register type maps: `SDMA1_PUB_REG_TYPE2`, `SDMA1_PUB_REG_TYPE3`, and `SDMA1_VM_CNTL` define bit positions identifying which public SDMA1 registers are included in grouped save/restore or access maps.
- `SDMA2_*` hypervisor decode groups under `gc_sdma2_sdma2hypdec`: ucode address/data, VM context base/control, active VF/PF function identity, virtual reset, VF enable, context register type maps, public register type maps, and VM control.
- `SDMA3_*` hypervisor decode groups under `gc_sdma3_sdma3hypdec`: the same generated layout as SDMA2 for the third SDMA instance's hypervisor-visible ucode, VM, VF, context, and public register type masks.
- `GCMC_VM_*`, `GCVM_*`, `GCUTCL2_*`, and `GCUTC_*` under GCVM shared blocks: per-VF frame-buffer size/offset fields, MARC base/relocation/length fields, IOMMU control and optimization fields, XGMI GPU IOV enable bits, L2 client ID controls/status, VMID translation bypass, GPU host translation enable, and GPUVA/VMID translation assist request/response fields.
- `CPC_PSP_DEBUG`, `CPG_PSP_DEBUG`, `RLC_FWL_FIRST_VIOL_ADDR`, and `RLC_SRM_FWL_FIRST_VIOL_ADDR`: PSP/debug and firewall violation address/status fields.
- Normal SDMA2 decode block under `gc_sdma2_sdma2dec`: power/clock/control/chicken bits, global timestamp, paging context, address configuration, status registers, EDC, UTCL1 translation/cache/XNACK/status controls, ordering LUTs, physical address/error logging, scratch/timestamp/status/queue reset, GFX ring/IB/context/doorbell/AQL/mid-command fields, and the beginning of PAGE ring/IB controls.

## Control Flow

There is no software control flow in this header chunk. The visible field names imply hardware programming sequences used by consumers elsewhere:

1. Register helpers select a register offset from the matching GC 10.3.0 address header.
2. Callers use the `*_MASK` and `*__SHIFT` constants to pack a field value into a read/modify/write MMIO operation, or to unpack fields from a register read.
3. SDMA setup code programs ring bases, read/write pointers, polling addresses, IB base/size fields, doorbells, VMID/privilege fields, AQL mode, and context state.
4. Runtime code polls status fields such as `IDLE`, `HALT`, `BUSY`, `CTXSW_READY`, `WPTR_UPDATE_PENDING`, `RB_CMD_IDLE`, UTCL1 read/write status, and queue reset status.
5. Error handling or virtualization code observes/clears EDC counters, UTCL1 fault/XNACK fields, firewall violation addresses, translation assist responses, queue reset requests, and virtual reset request masks.

The `*_REG_TYPE*` groups are not direct control paths themselves; they are bitmaps of register membership for context/public register categories. Their correctness matters to any code that saves, restores, filters, or virtualizes SDMA register access.

## State Model

The macros describe hardware state encoded in 32-bit MMIO registers. Important state categories visible in this chunk include:

- SDMA virtualization state: active VF ID, VF/PF reset request masks, VF enable, hypervisor VM context addresses, VMID/privilege controls, and per-instance context/public register type masks for SDMA2 and SDMA3.
- SDMA ring and IB state: GFX and PAGE ring enable/size/base/read/write pointer fields, read-pointer writeback configuration, write-pointer polling controls, IB enable/base/offset/size fields, skip counts, and sub-IB remaining size.
- SDMA context and preemption state: selected/idle/expired/exception/ctxsw/preempt status, context resume/session selection, CSA addresses, GFX preempt control, mid-command data registers, and mid-command control flags.
- Doorbell and pointer update state: doorbell enable/captured flags, doorbell log BE/data fields, doorbell offsets, write-pointer update failure/pending flags, and minor pointer update enable.
- Power, clock, and engine state: SDMA power control, clock gating/soft override/auto gating fields, freeze control, phase quantum settings, F32 controls/counter, and clock-gating register fields.
- Memory translation and fault state: GCVM L2 ID controls/status, host translation enable, translation bypass by VMID, GPUVA/VMID translation assist request/response fields, UTCL1 control/watermark/read-write status, invalidation, XNACK, timeout, and page-fault fields.
- Error and diagnostic state: EDC configuration/counters, SDMA status registers, error log, physical address capture, firewall first-violation addresses, PSP debug fields, scratch RAM address/data, timestamps, and reserved/dummy registers.
- GPU virtualization aperture state: per-VF `GCMC_VM_FB_SIZE_OFFSET_VF0` through `VF31`, MARC base/relocation/length registers, and XGMI GPU IOV enable bitmaps.

## Dependencies

This header is the shift/mask half of a generated register contract. It depends on the matching GC 10.3.0 register offset/header definitions for actual MMIO addresses and on AMDGPU register helper infrastructure that combines offset, mask, and shift macros.

Likely consumers are AMDGPU SDMA, virtualization/SR-IOV, PSP/RLC diagnostics, GCVM/IOMMU, and queue management code. The chunk by itself does not define access permissions, reset values, register addresses, value enumerations, or sequencing rules; those must come from neighboring generated headers, AMDGPU driver users, or hardware documentation.

The repeated SDMA2/SDMA3 hypervisor decode layouts depend on instance-specific address blocks remaining aligned. The normal SDMA2 decode fields must be paired with SDMA2 offsets, not the SDMA0/1/3 equivalents that may have similar field names elsewhere in the file.

## Risks And Invariants

- Numeric fidelity is the main invariant. Any edited `__SHIFT` or `_MASK` value can silently corrupt MMIO programming while still compiling.
- Names are part of the API. AMD register access macros often use token pasting, so prefix, instance number, field spelling, and suffix conventions must remain exact.
- Several values use high-bit or full-width masks such as `0x80000000L`, `0xFFFFFFFFL`, `0xFFFF0000L`, and reserved high-bit ranges. Consumers must avoid sign-sensitive assumptions when manipulating these constants.
- The SDMA2 and SDMA3 hypervisor blocks are highly repetitive. Generator or hand-edit mistakes that mix instance prefixes would compile but target the wrong hardware instance.
- Reserved, dummy, and PSP/SMU-only fields are present. Treating these as ordinary programmable fields may violate hardware access rules or clobber reserved state.
- Command/status handshakes are visible in queue reset, context status, doorbell capture/logging, EDC clear, UTCL1 invalidation/XNACK/page status, and translation assist fields. Using status or clear fields as persistent configuration can lose events or leave hardware in an unexpected state.
- This range starts and ends mid-logical file section. Chunk-local completeness checks will see partial registers at both boundaries, which is expected for this oversized generated header.

## Unresolved Cross-Chunk References

- Lines before 37461 contain the start of `SDMA1_PUB_REG_TYPE1`; this chunk only includes its final five mask definitions.
- Earlier chunks likely contain SDMA0/SDMA1 normal and hypervisor decode blocks needed to compare instance layouts and verify that SDMA2/SDMA3 repetition is intentional.
- Lines after 39894 contain the rest of the SDMA2 PAGE IB/register context block, including the pointer, base, size, skip, context status, doorbell, watermark, AQL, and mid-command fields that mirror the GFX block visible here.
- The matching GC 10.3.0 offset/base-index headers are outside this chunk, so absolute MMIO addresses and register address-block base mappings cannot be resolved here.
- Runtime semantics for read-only status, write-one-to-clear fields, virtualization traps, PSP/SMU-only access, queue reset sequencing, UTCL1 invalidation/XNACK handling, and GPUVA translation assist policy are not encoded by these macros and require driver-user or hardware-documentation research.


### chunk_2d58671b4fea_0017 lines 39895-42484

# Chunk Research: chunk_2d58671b4fea_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_sh_mask.h`
Line range: 39895-42484

## Scope

This chunk is a generated-style AMD GC 10.3 register field header segment. It contains preprocessor constants only: `__SHIFT` and `_MASK` macros for SDMA2 queue registers and the beginning of the SDMA3 decoder/register block. There are no C functions, structs, enums, runtime branches, or executable statements in this line range.

The slice starts immediately after the `SDMA2_PAGE_IB_CNTL` masks and therefore begins with `SDMA2_PAGE_IB_RPTR`. It ends inside the `SDMA3_QUEUE_RESET_REQ` definition set, after the reset field shifts and masks but before the following `SDMA3_GFX_RB_CNTL` block.

## APIs And Register Surfaces

The API surface is the macro namespace exported by this header to AMDGPU driver code that programs or decodes GC 10.3 SDMA registers. Each register field is exposed as a bit shift macro and a mask macro with names of the form:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The chunk contains 2,124 `#define` entries: 1,064 shift definitions and 1,060 mask definitions. The apparent four-definition imbalance is caused by the chunk starting after the shift definitions for `SDMA2_PAGE_IB_CNTL`, while its masks are visible at the top of this range.

Major register groups in this chunk:

- `SDMA2_PAGE_*`: page queue indirect buffer, context status, doorbell, watermark, context save address, preemption, write-pointer polling, AQL, minor pointer update, and mid-command state fields.
- `SDMA2_RLC0_*` through `SDMA2_RLC7_*`: eight repeated RLC queue register banks. Each bank exposes ring-buffer control/base/read pointer/write pointer fields, read-pointer writeback address fields, IB control/base/size fields, queue status, doorbell, watermark, context save address, preempt, AQL, minor pointer update, and `MIDCMD_DATA0` through `MIDCMD_DATA10` plus `MIDCMD_CNTL`.
- `SDMA3_*`: the start of the `gc_sdma3_sdma3dec` address block. It includes top-level decoder, timestamp, power/context, clock, control, chicken bits, address config, status, burst, HBM page, checksum, freeze, quantum, EDC, ID/version, atomic, UTCL1, relaxed ordering, physical address, error log, dummy, credit, AQL status, TLB/GCR, tiling, interrupt, hole address, clock gating, scratch RAM, timestamp control, queue status, and queue reset request fields.

Important repeated field families:

- Ring-buffer control fields: `RB_ENABLE`, `RB_SIZE`, `RB_SWAP_ENABLE`, `RPTR_WRITEBACK_ENABLE`, `RPTR_WRITEBACK_SWAP_ENABLE`, `RPTR_WRITEBACK_TIMER`, `RB_PRIV`, `RB_VMID`, and `RPTR_WB_IDLE`.
- Ring-buffer pointer/address fields: `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_RPTR_HI`, `RB_WPTR`, `RB_WPTR_HI`, `RB_RPTR_ADDR_HI`, `RB_RPTR_ADDR_LO`, `RB_WPTR_POLL_ADDR_HI`, and `RB_WPTR_POLL_ADDR_LO`.
- Indirect-buffer fields: `IB_ENABLE`, `IB_SWAP_ENABLE`, `SWITCH_INSIDE_IB`, `CMD_VMID`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, and `IB_SIZE`.
- Queue state fields: context status flags such as `SELECTED`, `IDLE`, `EXPIRED`, `EXCEPTION`, `CTXSW_ABLE`, `CTXSW_READY`, `PREEMPTED`, and `PREEMPT_DISABLE`.
- Doorbell fields: `ENABLE`, `CAPTURED`, doorbell `OFFSET`, and doorbell log `BE_ERROR`/`DATA`.
- Mid-command preemption fields: `MIDCMD_DATA0` to `MIDCMD_DATA10` plus `DATA_VALID`, `COPY_MODE`, `SPLIT_STATE`, and `ALLOW_PREEMPT`.
- SDMA3 status/diagnostic fields: multiple idle/outstanding/error/XNACK indicators in `STATUS_REG`, `STATUS1_REG`, `STATUS2_REG`, `STATUS3_REG`, `STATUS4_REG`, and `STATUS5_REG`.
- UTCL1 fields: invalidation, XNACK, timeout, page, read status, write status, and watermarks.

## Control Flow

There is no executable control flow in this chunk. The only ordering is textual:

1. Finish the SDMA2 page queue macro block that began in the previous chunk.
2. Define eight near-identical SDMA2 RLC queue macro blocks for RLC0 through RLC7.
3. Start the SDMA3 decoder block at the `// addressBlock: gc_sdma3_sdma3dec` marker.
4. Define SDMA3 global/control/status/register-field macros through `SDMA3_QUEUE_RESET_REQ`.

Any runtime sequencing, register programming order, polling loops, or interrupt handling behavior is outside this header and must be inferred from consumers in the AMDGPU driver, not from this chunk.

## State

This header does not own runtime state, but its macros describe hardware state fields that driver code can read or write through MMIO/register access helpers.

State represented by the SDMA2 queue fields includes:

- Queue enablement and sizing.
- RB base addresses, RPTR/WPTR offsets, and RPTR writeback locations.
- IB enablement, base, size, offset, and active read pointer.
- Doorbell enable/capture state and doorbell offset/log data.
- Context status and preemption state.
- Context save area addresses.
- AQL enablement, packet sizing, packet step, overlap, and mid-command preemption data restore controls.
- Mid-command data payload and validity/control bits.

State represented by the SDMA3 fields includes:

- Global timestamp, page-gating/power context, clock controls, freeze controls, and engine control bits.
- Address swizzling/configuration fields, including regular and readback address config.
- Status and idle/outstanding indicators across command, memory, VM, UTCL1, GCR/TLBI, SR-IOV, and queue sources.
- EDC counters and clear controls.
- Atomic pre-op and UTCL1 cache/TLB/invalidation/XNACK behavior.
- Relaxed-ordering lookup table entries.
- Physical address, error log, dummy/public scratch, credit, AQL status, tiling, interrupt, hole address, scratch RAM, timestamp capture, active queue, and reset-request fields.

## Dependencies

The direct dependency is the surrounding generated register header contract: consumers must pair these `*_MASK` and `*__SHIFT` constants with register address definitions from related GC 10.3 headers, typically the same ASIC register family. This chunk does not include those addresses.

External dependencies implied by these macros include:

- AMDGPU SDMA initialization and queue-management code that configures SDMA2/SDMA3 rings, doorbells, polling addresses, and IB/AQL behavior.
- MMIO/register access helpers that apply masks and shifts when reading or writing fields.
- Hardware documentation or generator metadata that defines valid bit positions and reset semantics for GC 10.3 SDMA blocks.
- Previous and next chunks of this same file for complete register-field coverage around the chunk boundaries.

## Risks

- Bitfield correctness is critical. A wrong shift or mask can silently program the wrong hardware field, corrupt adjacent fields, or misdecode status.
- The SDMA2 RLC0-RLC7 blocks are highly repetitive. Manual edits are risky because one queue bank can diverge from the others without an obvious compile-time failure.
- Some masks cover multi-bit status values rather than booleans, for example exception, XNACK, active queue, and command/status fields. Consumers must shift and interpret the masked value correctly.
- Address fields have alignment-implied low-bit omissions, such as `ADDR__SHIFT` values of `0x2`, `0x5`, or `0xc`; callers must not treat the masked value as a raw byte address without respecting the field encoding.
- Several fields are control or reset related (`PREEMPT`, `FREEZE`, `QUEUE_RESET_REQ`, power/clock controls). Incorrect writes can hang queues or disrupt engine state.
- The file appears generated; hand modifications could be overwritten by regeneration or create mismatch with the register address header.

## Unresolved Cross-Chunk References

- The line range begins after the `SDMA2_PAGE_IB_CNTL__*__SHIFT` definitions. The visible `SDMA2_PAGE_IB_CNTL__IB_ENABLE_MASK`, `IB_SWAP_ENABLE_MASK`, `SWITCH_INSIDE_IB_MASK`, and `CMD_VMID_MASK` entries depend on shift definitions in the preceding chunk.
- The broader `SDMA2_PAGE_*` block begins before this chunk with ring-buffer control/base/pointer and write-pointer polling control fields. Those fields are needed for a complete page queue report.
- The `SDMA3_QUEUE_RESET_REQ` block continues from line 42479 and is complete for reset request masks within this chunk, but the next register block, `SDMA3_GFX_RB_CNTL`, begins immediately after the chunk. Any discussion of SDMA3 GFX ring setup belongs to the next chunk.
- Register address macros, reset values, enum values, and consumer call sites are not present in this chunk; cross-file research is required to connect these masks to actual MMIO offsets and runtime driver paths.


### chunk_25896903f627_0018 lines 42485-45170

# Chunk Research: chunk_25896903f627_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_sh_mask.h`
Line range: 42485-45170

## Scope

This chunk is a generated-style AMD GC 10.3.0 register shift/mask header segment. It contains only C preprocessor constants: no functions, structs, variables, executable statements, loops, or branches.

The range starts inside the `SDMA3_QUEUE_RESET_REQ` definition, after the first two queue-reset shift macros were defined in the previous chunk. It then covers the SDMA3 GFX queue, PAGE queue, and RLC0 through RLC7 queue register-field layouts. Near the end it switches to the `gccacind` address block and defines graphics CAC/power-break/stall-pattern controls, CAC weight registers, and the beginning of CAC accumulator registers. The chunk ends after `GC_CAC_ACC_CB5`; subsequent accumulator definitions continue in the next chunk.

## API Surface

The exported API is the macro namespace consumed by AMDGPU register helpers:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

This chunk defines 2,099 macros across 585 visible register names. The SDMA3 section is a repeated per-queue field map for one SDMA engine instance. It exposes queue control and status fields for:

- Ring buffer setup: `*_RB_CNTL`, `*_RB_BASE`, `*_RB_BASE_HI`, `*_RB_RPTR`, `*_RB_RPTR_HI`, `*_RB_WPTR`, and `*_RB_WPTR_HI`.
- Write-pointer polling and read-pointer writeback: `*_RB_WPTR_POLL_CNTL`, `*_RB_WPTR_POLL_ADDR_HI/LO`, and `*_RB_RPTR_ADDR_HI/LO`.
- Indirect buffer execution: `*_IB_CNTL`, `*_IB_RPTR`, `*_IB_OFFSET`, `*_IB_BASE_LO/HI`, `*_IB_SIZE`, and `*_IB_SUB_REMAIN`.
- Queue state and control: `*_SKIP_CNTL`, `*_CONTEXT_STATUS`, `*_DOORBELL`, `*_STATUS`, `*_DOORBELL_LOG`, `*_WATERMARK`, `*_DOORBELL_OFFSET`, `*_CSA_ADDR_LO/HI`, `*_PREEMPT`, `*_DUMMY_REG`, `*_RB_AQL_CNTL`, `*_MINOR_PTR_UPDATE`, `*_MIDCMD_DATA0` through `*_MIDCMD_DATA10`, and `*_MIDCMD_CNTL`.

The repeated SDMA3 queue prefixes are `SDMA3_GFX`, `SDMA3_PAGE`, and `SDMA3_RLC0` through `SDMA3_RLC7`. The visible `SDMA3_QUEUE_RESET_REQ` fields define reset bits for the same queue classes and a high reserved field.

The `gccacind` section exposes macros for:

- Stall-pattern and power-break controls: `PCC_STALL_PATTERN_CTRL`, `PWRBRK_STALL_PATTERN_CTRL`, `PCC_STALL_PATTERN_*`, `PWRBRK_STALL_PATTERN_*`, and `PCC_PWRBRK_HYSTERESIS_CTRL`.
- EDC performance counters: `EDC_STRETCH_PERF_COUNTER`, `EDC_UNSTRETCH_PERF_COUNTER`, and `EDC_STRETCH_NUM_PERF_COUNTER`.
- CAC top-level identification/control/override registers: `GC_CAC_ID`, `GC_CAC_CNTL`, `GC_CAC_OVR_SEL`, and `GC_CAC_OVR_VAL`.
- CAC per-block weight registers for BCI, CB, CP, DB, GDS, LDS, PA, PC, SC, SPI, SQ, SX, SXRB, TA, TCP, TD, RMI, EA, UTCL2/ATCL2, UTCL2 router/VML2/walker, CU, UTCL1, GE, PMM, GL2C, GUS, PH, SDMA, SP, GL1C, CHC, SQC, and RLC signal groups.
- The first CAC accumulator macros for LDS0-LDS8, BCI0-BCI1, and CB0-CB5.

## Control Flow

There is no software control flow in this chunk. Runtime control flow appears only in C code that includes this header and uses these constants to pack or extract fields from memory-mapped hardware registers.

The implied SDMA queue programming flow is:

1. Select the matching SDMA3 queue register address from the companion offset header.
2. Program ring base, ring size, VMID, privilege, byte-swap, read-pointer writeback, and write-pointer polling fields with the `*_RB_*` macros.
3. Configure indirect-buffer and AQL behavior using the `*_IB_*` and `*_RB_AQL_CNTL` fields.
4. Enable or monitor doorbells, watermarks, context status, queue preemption, mid-command save/restore state, and write-pointer update status.
5. Use `SDMA3_QUEUE_RESET_REQ` and context/status registers when resetting or recovering individual GFX, PAGE, or RLC queues.

The implied CAC flow is register-data driven: control/override registers select or enable CAC behavior; weight registers assign 16-bit weights to named graphics-core signal groups; accumulator registers expose 32-bit accumulated values for hardware activity/power accounting. The header does not encode sequencing, polling, reset values, or read/write permissions.

## State And Side Effects

The macros themselves create no runtime state and have no side effects. They only populate the C preprocessor namespace with numeric constants.

When consumed by driver code, the SDMA3 fields represent hardware state for queue execution and recovery: ring enablement, ring sizing, read/write pointer offsets, writeback addresses, polling cadence, IB addresses and sizes, VMID, context selection, idle/expired/exception/preempted status, doorbell capture and logging, outstanding read/write watermarks, CSA addresses, preemption requests, AQL packet handling, minor pointer updates, and mid-command data snapshots.

The CAC fields represent graphics core monitoring and power-management state: power-break and PCC stall controls, EDC stretch counters, CAC control and override selectors/values, per-unit weight tables, and 32-bit activity accumulators. Most CAC weight registers pack two 16-bit signal weights per 32-bit register; some single-signal registers reserve or mark unused the upper half.

Many registers are packed fields inside a 32-bit word. Consumers must preserve unrelated bits during read-modify-write unless the hardware programming model explicitly permits full-register writes. Full-width masks such as `0xFFFFFFFFL` are intentional for pointer/data/override/accumulator payload fields.

## Dependencies

This header depends on the matching GC 10.3.0 register offset/address header for actual MMIO addresses and instance layout. The shift/mask names here do not provide addresses, reset values, access permissions, legal enumerants, or sequencing requirements.

Runtime consumers are AMDGPU GC/SDMA/CAC code paths and register helper macros that combine field values with masks and shifts, commonly through generated register accessors or `REG_SET_FIELD`-style helpers. The queue macros are meaningful only when paired with the SDMA3 register offsets for the same queue prefix. The CAC macros are meaningful only with the `gccacind` register-address definitions and the hardware documentation that defines each signal's weight semantics.

The chunk is generated data rather than handwritten logic. Legal values, reserved-bit behavior, power-domain constraints, polling requirements, reset ordering, and accumulator read semantics must come from the register database/specification or surrounding AMDGPU driver code.

## Risks And Invariants

- Boundary incompleteness: the chunk starts after the first `SDMA3_QUEUE_RESET_REQ` shift fields and ends before the rest of the `GC_CAC_ACC_*` accumulator block.
- Shift/mask pairing is mandatory. A field's `__SHIFT` and `_MASK` must be taken from the same queue/register instance; similarly named `GFX`, `PAGE`, and `RLC0`-`RLC7` macros are easy to mix up.
- Repetition is intentional. SDMA3 GFX, PAGE, and RLC queue layouts mirror one another, and mechanical edits should preserve those patterns unless checked against the register database.
- `RB_BASE_HI` masks only 24 bits while many other high address/data fields are full width; callers must not assume all high-address registers have identical width.
- Several low-address fields are aligned by their shift/mask, for example ring read-pointer writeback low addresses shift by 2 and IB base low addresses shift by 5. Passing unaligned addresses would silently lose low bits when packed.
- `CONTEXT_STATUS__EXCEPTION_MASK` spans bits 4-6, not a single bit, so consumers must treat it as a field value rather than a boolean.
- Doorbell enable/capture bits live high in the register word, and doorbell log data starts at bit 2. Callers must preserve or decode the low error bit separately from data.
- CAC weight registers mostly use 16-bit halves; single-signal or unused-half cases must not be bulk-filled as though every upper half is a real signal.
- Generated-header errors compile cleanly. A wrong bit position or mask would silently alter queue programming, queue recovery, preemption, AQL behavior, or CAC accounting at runtime.
- This header does not encode read-only, write-only, write-one-to-clear, lock, polling, timeout, or power-gating requirements.

## Unresolved Cross-Chunk References

- Previous chunk is needed for the beginning of `SDMA3_QUEUE_RESET_REQ`, including `GFX_QUEUE_RESET__SHIFT` and `PAGE_QUEUE_RESET__SHIFT`, and for earlier SDMA3 status/reset context.
- Next chunk is needed for `GC_CAC_ACC_CB6` and later CAC accumulator definitions following `GC_CAC_ACC_CB5`.
- Earlier chunks are needed to identify the surrounding SDMA3 engine-level registers and any file-level include guard/license/generated-header context.
- Later chunks are needed to see the rest of the `gccacind` accumulator block and any following GC CAC/debug address blocks.
- The companion GC 10.3.0 offset header is required to map these field definitions to register addresses.
- Driver call sites outside this header are required to determine which fields are actively programmed, diagnostic-only, read-only, or subject to strict sequencing.


### chunk_19ee1eaaa7ff_0019 lines 45171-47876

# Chunk Research: chunk_19ee1eaaa7ff_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_sh_mask.h`
Line range: 45171-47876

## Scope

This chunk is a data-only slice of the generated GC 10.3.0 shift/mask header. It defines C preprocessor constants for register bitfield shifts and masks. There are no functions, structs, enums, inline helpers, includes, or executable statements in this range.

The range starts in the middle of the `GC_CAC_ACC_*` accumulator-register family at `GC_CAC_ACC_CB6` and continues through power/CAC override registers, LUT pattern registers, fixed-pattern performance counters, and several indirect address blocks:

- continuation of GC CAC accumulator fields for graphics blocks such as CB, CP, DB, GDS, PA, SC, SPI, SQ, TCP, TD, EA, UTCL2, GE, SDMA, SP, GL1C, SQC, and RLC;
- `GC_CAC_OVRD_*` override select/value fields for the same broad block families;
- release/stall/power-break LUT pattern tables, fixed-pattern perf counters, and `HW_LUT_UPDATE_STATUS`;
- `addressBlock: secacind`, defining SE CAC ID/control/override fields;
- `addressBlock: spmglbind`, defining global SPM sample-delay fields;
- `addressBlock: spmind`, defining shader-engine/SA/WGP SPM sample-delay fields;
- `addressBlock: grtavfsind`, defining `RTAVFS_REG0` through part of `RTAVFS_REG160`.

The chunk contains 2,120 visible `#define` lines and 572 distinct register-name prefixes. It ends inside the `RTAVFS_REG160` definition after the `RTAVFSCPOAVGDIV7_MASK` macro, so the complete register definition continues in the next chunk.

## APIs And Data Defined

The public API surface is the macro namespace itself. Each field normally has a pair of constants:

- `<REGISTER>__<FIELD>__SHIFT`, containing the low-bit position for a field;
- `<REGISTER>__<FIELD>_MASK`, containing the 32-bit mask for that field.

Most CAC accumulator registers in this chunk are single-field 32-bit counters using `ACCUMULATOR_31_0` at shift `0x0` with mask `0xFFFFFFFFL`. This applies to many blocks and instances, including CB6-CB9, CP0-CP2, DB0-DB9, GDS0-GDS6, PA0-PA7, SC0-SC7, SPI0-SPI5, SX/SXRB/TA, TCP0-TCP11, TD0-TD10, RMI0-RMI3, EA0-EA5, UTCL2 subblocks, GE0-GE20, PMM, GL2C, GUS, PH, SDMA, GL1C, SQC, and RLC.

Some accumulator families split wider counters across paired lower/upper registers. `GC_CAC_ACC_SQ0_LOWER` through `GC_CAC_ACC_SQ8_LOWER` expose `ACCUMULATOR_31_0`, while the corresponding `*_UPPER` registers expose `ACCUMULATOR_39_32` plus an `UNUSED_0` high field. `GC_CAC_ACC_SP0_LOWER` through `GC_CAC_ACC_SP2_UPPER` follow the same lower/upper pattern.

`GC_CAC_OVRD_*` registers define `OVRRD_SELECT` and `OVRRD_VALUE` fields. The select/value widths vary by block cardinality: for example one-bit families such as PC, CU, SX, SXRB, TA, UTCL1, PMM, and RLC use masks `0x1` and `0x2`, while wider families such as CB/DB/UTCL2_ROUTER use ten select bits and GE/GE_HI use 16 select bits with value fields in the upper halfword.

The LUT and pattern-counter region defines:

- `RELEASE_TO_STALL_LUT_*`, `STALL_TO_RELEASE_LUT_*`, `STALL_TO_PWRBRK_LUT_*`, `PWRBRK_STALL_TO_RELEASE_LUT_*`, and `PWRBRK_RELEASE_TO_STALL_LUT_*` first-pattern fields packed into 32-bit registers;
- `FIXED_PATTERN_PERF_COUNTER_1` through `FIXED_PATTERN_PERF_COUNTER_10`, each exposing a `PERF_COUNTER` field at shift `0x0` with mask `0x0001FFFFL`;
- `HW_LUT_UPDATE_STATUS`, with done/error/error-step fields for update tables 1 through 5.

`secacind` defines SE-local CAC selection and control fields: `SE_CAC_ID` identifies CAC block and signal IDs, `SE_CAC_CNTL` controls force-disable and threshold fields, and `SE_CAC_OVR_SEL`/`SE_CAC_OVR_VAL` provide full-width override selection/value masks.

The `spmglbind` and `spmind` blocks define SPM sample-delay fields. Nearly all visible sample-delay registers have the same layout: `SAMPLEDELAY` at bits 0-5 and `RESERVED` from bit 6 upward. The global block covers 61 visible register comments, including CPG/CPC/CPF/GDS/GCR/PH/GE/GUS/CHA/CHCG/ATCL2/VML2/SDMA/GL2A/GL2C/EA/CHC/GE2SE sample delays. The SE-local block covers 95 visible register comments, including SPI/SQG/CBR/DBR/PA, SA0 and SA1 fixed blocks, and WGP00-WGP04 TA/TD/TCP subblocks.

`grtavfsind` defines RTAVFS fields for clock/power/voltage monitoring and control. `RTAVFS_REG0` through `RTAVFS_REG127` are mostly repeated CPO start/stop and ripple-count registers for CPO instances 0-63. `RTAVFS_REG128` onward adds control/status fields for voltage codes, ripple counters, FSM counters, PSM average/min-max controls for VDD and VREG, TRO temperature measurement/calibration, and the beginning of CPO average-divider programming in `RTAVFS_REG160`.

## Control Flow

There is no runtime control flow in this chunk. It is a generated set of token-pasted constants consumed by C code elsewhere.

The expected consuming flow is:

1. A GC 10.3.0 source file includes this shift/mask header together with the matching register offset header.
2. Register access helpers paste symbolic register and field names into the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros.
3. Drivers use the shift/mask constants to pack field values before MMIO writes or to unpack values after MMIO reads.
4. Hardware, not this header, performs the actual state transitions for CAC accumulation, override selection, SPM sampling, LUT updates, and RTAVFS control loops.

Bad constants in this chunk would affect control flow indirectly by causing later driver code to read, clear, set, or test the wrong bits. That can change power-accounting behavior, stall/release sequencing, SPM sample timing, RTAVFS feedback behavior, or status polling results without changing any C control-flow syntax.

## State And Data Effects

The chunk itself has no mutable state and performs no I/O. Its constants describe hardware state layout.

State modeled by these fields includes:

- CAC accumulator counters for many graphics subblocks;
- CAC override select/value controls;
- LUT first-pattern configuration and update completion/error status;
- fixed-pattern performance counter values;
- SE CAC block/signal selection, CAC threshold, force-disable, and override registers;
- global and SE-local SPM sample-delay timing;
- RTAVFS CPO start/stop/ripple counts, voltage code outputs, min/max/average PSM values, temperature-ring oscillator controls, FSM counters, and CPO averaging divisors.

Reserved and unused fields are also part of the data contract. Consumers should preserve reserved bits during read-modify-write sequences unless a hardware programming guide says otherwise.

## Dependencies

- The corresponding offset header for register addresses is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h`; this chunk supplies bit layout only, not register addresses.
- The macros depend on conventional AMDGPU register access helpers and token-pasting macros that combine register names with `__SHIFT` and `_MASK` suffixes.
- CAC-related constants are expected to be consumed by graphics core power/activity accounting and override code using the `GC_CAC_*`, `SE_CAC_*`, LUT, and fixed-pattern counter register names.
- SPM sample-delay constants depend on SPM global and per-SE indirect register addressing. The address-block comments (`spmglbind`, `spmind`) indicate that callers also need the correct indirect-indexing path.
- RTAVFS constants depend on GR RTAVFS indirect register access and on higher-level voltage/frequency management code that knows the semantics of CPO, PSM, TRO, FSM, and voltage-code fields.
- Numeric masks use the generated header convention of unsigned-looking hexadecimal literals with an `L` suffix; downstream code must handle these as C integer constants without narrowing surprises.

## Risks And Invariants

- Exact generated-register-map fidelity is the main invariant. Any renamed macro or changed numeric shift/mask can compile cleanly while programming the wrong hardware bits.
- The chunk begins mid-family. Earlier `GC_CAC_ACC_*` definitions, including adjacent CB and LDS entries, are outside this range; a local-only review cannot validate the complete accumulator sequence.
- The chunk ends mid-register at `RTAVFS_REG160`. Its masks for `RTAVFSCPOAVGDIVFINAL` and `RESERVED` are outside this range; a chunk-local parser must not treat `RTAVFS_REG160` as complete.
- Many repeated blocks intentionally share identical layouts. Mechanical deduplication or name normalization would break the macro API because the instance-specific register names are the public contract.
- `OVRRD_SELECT` and `OVRRD_VALUE` fields use block-specific widths. Copying a layout between override registers can silently truncate block instances or shift values into reserved bits.
- Several fields are named `RESERVED`, `UNUSED_0`, or similar. Driver writes should avoid treating those as free storage; future hardware or generated variants may assign meaning to those bits.
- RTAVFS registers encode control-loop, voltage, and temperature-sensor fields. Incorrect masks here can affect power-management feedback and may be higher risk than ordinary status-counter decoding.
- Address-block boundaries matter. `secacind`, `spmglbind`, `spmind`, and `grtavfsind` likely require different indexed addressing paths even though the macro shape is identical.

## Unresolved Cross-Chunk References

- Lines before 45171 contain the beginning of the `GC_CAC_ACC_*` accumulator family, including earlier instances that make this chunk's `CB6` start point a continuation rather than a standalone block.
- Lines after 47876 complete `RTAVFS_REG160`, define later RTAVFS registers, and then move into the next address block (`spiind` appears shortly after the continuation).
- Register offsets, base indices, and indirect-address selector values are not present in this shift/mask header slice; they must be resolved from the matching offset header and consumer code.
- The actual AMDGPU code paths that read/write these fields are outside this chunk, so access ordering, locking, read-modify-write policy, and reserved-bit preservation cannot be confirmed here.
- The generator source for these ASIC definitions is not visible in this repository slice, so the authoritative reason for instance counts, gaps, and field widths remains external.


### chunk_b6cfe1c3475c_0020 lines 47877-49396

# Chunk Research: chunk_b6cfe1c3475c_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_sh_mask.h`
Line range: 47877-49396

## Scope

This chunk is the final slice of the generated AMD GC 10.3.0 shader/register shift-mask header. It contains C preprocessor constants only: field shift macros named `...__SHIFT` and field mask macros named `..._MASK`, plus register-family comments, address-block comments, and the file-closing `#endif`.

The range starts inside the tail of `RTAVFS_REG160`, covers complete field layouts for `RTAVFS_REG161` through `RTAVFS_REG165`, then moves through the `spiind`, `sqind`, and `didtind` address blocks. It ends at the end of the source file. I counted 1,314 visible `#define` lines in this range: 656 shift macros and 658 mask macros. The extra masks are the opening `RTAVFS_REG160__RTAVFSCPOAVGDIVFINAL_MASK` and `RTAVFS_REG160__RESERVED_MASK`, whose matching shifts are before this chunk.

There are no functions, structs, enums, inline helpers, executable statements, or local variables in this chunk. Its API surface is the generated macro namespace used by AMD GPU register access code.

## APIs And Data Defined

- `RTAVFS_REG160` tail macros expose the final CPO average-divider and reserved masks only; the earlier fields and shifts are in the previous chunk.
- `RTAVFS_REG161` defines packed proportional/integral tuning fields `RTAVFSKP0-3` and `RTAVFSKI0-3`.
- `RTAVFS_REG162` defines voltage-code fields `RTAVFSV1`, `RTAVFSV2`, `RTAVFSV3`, plus binary-search and hardware-calibration control bits.
- `RTAVFS_REG163` exposes the RTAVFS FSM state field and reserved upper half.
- `RTAVFS_REG164` defines gain-band or guard-band style byte fields for V1, V1/V2, V2/V3, and V3 ranges.
- `RTAVFS_REG165` exposes a full-width `RTAVFSRIPPLECNTREAD` readback field.
- `SA_WGP_BLK_ID` in `addressBlock: spiind` defines the block identifier, WGP side, and shader-array ID fields used to select or describe a WGP block.
- `SQ_DEBUG`, `SQ_DEBUG_STS_GLOBAL`, `SQ_DEBUG_STS_GLOBAL2`, and `SQ_DEBUG_STS_LOCAL` define shader queue debug and busy-status fields, including global FIFO levels, busy state, interrupt-message busy, wave levels per SA, and local SQ/IS/IB/ARB/EXP/BRMSG/VM busy bits.
- `SQ_WAVE_*` macros define wave debug/state readback and control fields: active/valid slots, mode flags, wave status flags, trap status, hardware IDs, GPR/LDS allocation, instruction-buffer status, program counter low/high words, current instruction word, scratch address, POPS packer state, scheduler mode, VGPR offset, shader cycle counter, temporary trap registers `TTMP0-15`, `M0`, and `EXEC_LO/HI`.
- `SQ_INTERRUPT_WORD_AUTO`, `SQ_INTERRUPT_WORD_ERROR`, and `SQ_INTERRUPT_WORD_WAVE` define packed interrupt message formats. These include thread-trace event bits, error detail/type, privilege, wave/SIMD/WGP/SE addressing, and high-bit `ENCODING` fields.
- `addressBlock: didtind` contains repeated Dynamic Inductive Droop Throttling field layouts for four hardware domains: `DIDT_SQ`, `DIDT_DB`, `DIDT_TD`, and `DIDT_TCP`.
- Each DIDT domain has `CTRL0`, `CTRL1`, `CTRL2`, `CTRL_OCP`, `STALL_CTRL`, `TUNING_CTRL`, `STALL_AUTO_RELEASE_CTRL`, `CTRL3`, stall-pattern registers, MPD scale-factor registers, stall-release controls/status, weight registers, EDC controls, EDC thresholds/patterns/timers, throttle controls, EDC stall delays, EDC status/overflow/readback counters, and PCC performance counters.
- The final `DIDT_*_STALL_EVENT_COUNTER` macros expose full-width stall-event counters for SQ, DB, TD, and TCP.

## Control Flow

There is no runtime control flow in this chunk. The only flow is compile-time token expansion by consumers:

1. GC 10.3.0 driver code includes this shift/mask header with the matching register offset header.
2. Register helper macros or table initializers refer to `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
3. Read/modify/write helpers use the mask to clear a field and the shift to encode or decode the field value.
4. Hardware behavior changes indirectly through MMIO or indirect register accesses against RTAVFS, SPI/SQ, or DIDT registers.

Because this is generated register data, an incorrect macro does not add C control flow, but it can redirect downstream hardware control flow: polling may observe the wrong busy/status bit, trap handlers may decode the wrong wave state, and power/throttling code may program the wrong DIDT field.

## State And Data Effects

- The chunk has no mutable C state and performs no reads or writes.
- Its constants describe 32-bit and, for the SQ interrupt words, wider packed hardware fields. Several interrupt-word masks exceed 32 bits, for example masks covering `SE_ID`, `WGP_ID`, and `ENCODING` positions above bit 31.
- RTAVFS fields represent voltage/FSM/tuning state used by adaptive voltage/frequency scaling logic.
- `spiind` and `sqind` fields represent indirect-addressed shader hardware state. Consumers can inspect or manipulate wave execution state, debug status, trap status, register allocation, program counters, temporary trap registers, execution masks, and interrupt payload formatting.
- DIDT fields represent power-management and throttling state. Consumers can enable/reset DIDT logic, configure stall thresholds and patterns, select throttle modes, control auto-release behavior, program per-level weights and MPD scale factors, configure EDC throttling, read EDC FSM/throttle/overflow state, and read full-width event/performance counters.
- Status, control, and clear fields are intermixed. Examples include `DIDT_STALL_EVENT_COUNTER_CLEAR`, DIDT FSM-state fields, EDC overflow status/counters, EDC software reset, forced stall bits, SQ busy bits, and wave trap/status fields.
- The repeated DIDT register families are state-separate by prefix. `DIDT_SQ_*`, `DIDT_DB_*`, `DIDT_TD_*`, and `DIDT_TCP_*` share a common layout pattern but address different graphics blocks.

## Dependencies

- The matching register-address header is expected to be `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h`; this chunk only defines field positions and masks.
- Consumers depend on AMD register access wrappers for indirect address spaces. The address-block comments identify `spiind`, `sqind`, and `didtind`, so the matching offset/register-access path must use the correct indirect aperture.
- SQ wave-state consumers likely include GPU debugging, trap, context-save/restore, interrupt, and diagnostics code. Similar constants appear in KFD trap-handler assembly, though those assembly files define their own local constants rather than necessarily including this header directly.
- DIDT consumers are power-management and throttling code paths that program droop-throttling tables through DIDT indirect registers.
- Correct semantics depend on the GC 10.3.0 ASIC register database that generated this file. The header does not encode reset values, access permissions, write-one-to-clear policy, volatile behavior, legal value ranges, or sequencing requirements.
- The file-level include guard begins before this chunk and closes at line 49396, so this range depends on earlier chunks for the guard open and earlier register families.

## Risks And Invariants

- Macro spelling is an API. Token-pasting register helpers require exact register names, field names, and suffixes; renaming a macro can break builds even if the numeric value is unchanged.
- Shift/mask pairs must remain synchronized. A mask with the wrong width or low bit will compile cleanly but can corrupt adjacent hardware fields.
- The opening `RTAVFS_REG160` masks are boundary artifacts. Any per-register completeness check must merge this chunk with the previous range before evaluating `RTAVFS_REG160`.
- The DIDT blocks are highly repetitive across SQ, DB, TD, and TCP. Generator drift or manual copy errors can be hard to see because most fields intentionally share the same layout.
- Some field names include `UNUSED` or `RESERVED`, but masks are still provided. Consumers should avoid writing arbitrary values to reserved areas unless the hardware programming sequence explicitly requires preserving or setting them.
- Status and clear fields need access-policy knowledge from outside this header. Treating clear/status bits as normal read/write configuration can lose event information or trigger unintended clears/resets.
- The SQ wave registers expose live execution context. Incorrect writes or debug selection around fields like `SQ_WAVE_STATUS`, `SQ_WAVE_TRAPSTS`, `SQ_WAVE_PC_*`, `SQ_WAVE_EXEC_*`, and `SQ_WAVE_TTMP*` could affect halted/debugged waves or misdecode diagnostics.
- High-bit interrupt-word masks such as `0xC000000000L` depend on the C implementation treating the literal width as large enough for those values. Consumers storing them in 32-bit temporaries would truncate the field masks.
- This chunk is generated-style hardware data. Manual edits should be treated as high risk and validated against regenerated output or an authoritative register specification.

## Unresolved Cross-Chunk References

- Lines before 47877 contain the start of `RTAVFS_REG160`, including the shift definitions for the two masks visible at the chunk start.
- Earlier chunks contain the top of the file, include guard opening, earlier GC 10.3.0 register families, and the beginning of the RTAVFS register sequence.
- The matching offset header and any `ix...` register-address macros are outside this file slice.
- Runtime call sites that use these masks are outside the chunk, so access direction, polling behavior, reset ordering, and write-clear policy cannot be proven here.
- The exact ASIC-generation source for this header is not visible in the chunk; repeated DIDT equivalence and reserved-bit meanings must be verified against that source if correctness is questioned.

