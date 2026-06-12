# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma1/sdma1_4_2_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_5e36449290cc_0001: lines 1-2569
- chunk_4a3c6adbc3a0_0002: lines 2570-2948

## Synthesized Findings

### chunk_5e36449290cc_0001 lines 1-2569

# Chunk Research: chunk_5e36449290cc_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma1/sdma1_4_2_sh_mask.h`
Line range: 1-2569

## Scope

This chunk is the first 2569 lines of a generated AMD SDMA1 4.2 register field shift/mask header. It contains copyright/license text, the header guard `_sdma1_4_2_0_SH_MASK_HEADER`, the `sdma1_sdma1dec` address-block marker, and preprocessor constants for SDMA1 register fields. There is no executable code, no functions, no structs, and no runtime initialization.

The visible API surface is a set of C macros with two naming forms:

- `SDMA1_<REGISTER>__<FIELD>__SHIFT`: bit offset used to pack or extract a hardware register field.
- `SDMA1_<REGISTER>__<FIELD>_MASK`: bit mask for the same field.

Within this line range there are 2124 visible `#define` lines: 1062 shift definitions, 1061 complete mask definitions, and the header guard define. The chunk ends inside the `SDMA1_RLC5_MIDCMD_CNTL` register definition after `SPLIT_STATE_MASK`; the paired `ALLOW_PREEMPT_MASK` is on line 2570 outside this chunk.

## APIs And Macro Surface

The first part of the file defines global SDMA1 public and control registers:

- Microcode upload and VM context registers: `SDMA1_UCODE_ADDR`, `SDMA1_UCODE_DATA`, `SDMA1_VM_CNTL`, `SDMA1_VM_CTX_LO`, `SDMA1_VM_CTX_HI`, `SDMA1_VM_CTX_CNTL`, `SDMA1_ACTIVE_FCN_ID`, `SDMA1_VIRT_RESET_REQ`, and `SDMA1_VF_ENABLE`.
- Context/public register type bitmaps: `SDMA1_CONTEXT_REG_TYPE0` through `TYPE3` and `SDMA1_PUB_REG_TYPE0` through `TYPE3`. These describe which SDMA1 context and public registers belong to generated register type groups, including GFX ring registers, VM controls, public control/status registers, UTCL1 registers, performance counters, and selected RLC register blocks.
- Core control/status/tuning registers: `SDMA1_MMHUB_CNTL`, `SDMA1_CONTEXT_GROUP_BOUNDARY`, `SDMA1_POWER_CNTL`, `SDMA1_CLK_CTRL`, `SDMA1_CNTL`, `SDMA1_CHICKEN_BITS`, `SDMA1_GB_ADDR_CONFIG`, `SDMA1_GB_ADDR_CONFIG_READ`, `SDMA1_RB_RPTR_FETCH_HI`, `SDMA1_SEM_WAIT_FAIL_TIMER_CNTL`, `SDMA1_RB_RPTR_FETCH`, `SDMA1_IB_OFFSET_FETCH`, `SDMA1_PROGRAM`, and `SDMA1_STATUS_REG`.
- Additional status and diagnostic registers: `SDMA1_STATUS1_REG`, `SDMA1_STATUS2_REG`, `SDMA1_STATUS3_REG`, `SDMA1_RD_BURST_CNTL`, `SDMA1_HBM_PAGE_CONFIG`, `SDMA1_UCODE_CHECKSUM`, `SDMA1_F32_CNTL`, `SDMA1_FREEZE`, phase quantum registers, EDC configuration/counters/clear, atomic controls, physical address registers, error log, dummy registers, F32 counter, performance monitor/counters, credit controls, GPU IOV violation log, ULV control, and EA double-bit address data/index.

The UTCL1 region defines memory-translation and invalidation state:

- `SDMA1_UTCL1_CNTL` and `SDMA1_UTCL1_WATERMK` configure redirect behavior, VMID/VF handling, reorder mode, and read/write outstanding watermarks.
- `SDMA1_UTCL1_RD_STATUS` and `SDMA1_UTCL1_WR_STATUS` expose multi-bit FIFO valid/empty/full counts, XNACK counts, outstanding counts, and wait-state diagnostics.
- `SDMA1_UTCL1_INV0`, `INV1`, and `INV2` define invalidation request, ack, and address fields.
- `SDMA1_UTCL1_RD_XNACK0/1` and `WR_XNACK0/1` expose read/write XNACK tag/VMID/status and retry/address-related data.
- `SDMA1_UTCL1_TIMEOUT` and `SDMA1_UTCL1_PAGE` configure timeout, VMID, address, and page-size policy.

The chunk then defines one complete GFX context queue register set:

- Ring buffer controls and addresses: `SDMA1_GFX_RB_CNTL`, `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_RPTR_HI`, `RB_WPTR`, `RB_WPTR_HI`, `RB_WPTR_POLL_CNTL`, `RB_RPTR_ADDR_HI`, and `RB_RPTR_ADDR_LO`.
- Indirect buffer controls and addresses: `SDMA1_GFX_IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, `IB_SIZE`, and `IB_SUB_REMAIN`.
- Context and doorbell state: `SDMA1_GFX_SKIP_CNTL`, `CONTEXT_STATUS`, `DOORBELL`, `CONTEXT_CNTL`, `STATUS`, `DOORBELL_LOG`, `WATERMARK`, `DOORBELL_OFFSET`, `CSA_ADDR_LO`, and `CSA_ADDR_HI`.
- Preemption, polling, AQL, minor pointer update, and mid-command save/restore registers: `SDMA1_GFX_PREEMPT`, `DUMMY_REG`, `RB_WPTR_POLL_ADDR_HI/LO`, `RB_AQL_CNTL`, `MINOR_PTR_UPDATE`, `MIDCMD_DATA0` through `MIDCMD_DATA8`, and `MIDCMD_CNTL`.

The same queue-control pattern is repeated for the complete PAGE queue and RLC0 through RLC4 queues. The RLC5 queue is complete through `MIDCMD_DATA8` and partial for `MIDCMD_CNTL`.

Common queue field layouts include:

- `RB_CNTL`: `RB_ENABLE`, `RB_SIZE`, `RB_SWAP_ENABLE`, read-pointer writeback enable/swap/timer, `RB_PRIV`, and `RB_VMID`.
- `RB_WPTR_POLL_CNTL`: enable/swap/F32-poll bits, frequency, and idle poll count.
- `RB_RPTR_ADDR_LO`: writeback idle flag plus aligned low address bits.
- `IB_CNTL`: `IB_ENABLE`, `IB_SWAP_ENABLE`, `SWITCH_INSIDE_IB`, and command VMID.
- `CONTEXT_STATUS`: selected/idle/expired/exception/ctx-switch/preempt state bits.
- `DOORBELL`, `STATUS`, `DOORBELL_LOG`, `WATERMARK`, `DOORBELL_OFFSET`, `CSA_ADDR_*`, `PREEMPT`, `RB_AQL_CNTL`, `MINOR_PTR_UPDATE`, and `MIDCMD_CNTL`: doorbell enable/capture, write-pointer update status, BE error/data, read/write outstanding watermarks, queue context-save area, IB preemption, AQL packet sizing, pointer-update enable, and mid-command validity/copy/split/preempt fields.

## Control Flow

There is no runtime control flow in this chunk. The file order is declarative and follows the generated hardware register layout:

1. Establish the file license, header guard, and `sdma1_sdma1dec` address block.
2. Define public, VM, virtualization, context-register-type, and public-register-type field masks.
3. Define global SDMA1 power, clock, control, status, UTCL1, error, performance, credit, IOV, and diagnostic registers.
4. Define the GFX queue register field layout.
5. Define the PAGE queue register field layout.
6. Repeat the same RLC queue layout for RLC0, RLC1, RLC2, RLC3, RLC4, and most of RLC5.
7. Stop inside `SDMA1_RLC5_MIDCMD_CNTL`, before the final mask of that register and before RLC6/RLC7 definitions.

Runtime behavior is supplied by AMDGPU driver code that pairs these field masks with the matching register offset header and MMIO helpers.

## State Modeled By This Chunk

The macros model SDMA1 hardware state rather than C program state:

- Microcode and command state: microcode address/data, program control, checksum, freeze, F32 controls/counters, phase quantum, and mid-command data/control save state.
- VM and virtualization state: VM context addresses, VMID/privilege fields, active VF/PF identity, virtual reset requests, VF enable, and GPU IOV violation log fields.
- Queue state: ring buffer enable/size/base/read/write pointer, write-pointer polling, read-pointer writeback address, indirect buffer pointers/base/size, queue skip count, context status, context control, doorbell, doorbell log/offset, CSA address, AQL controls, preemption, and minor pointer updates for GFX, PAGE, and visible RLC queues.
- Memory translation state: UTCL1 redirect/reorder/credit/watermark/status/invalidation/XNACK/timeout/page fields.
- Power, clock, and hardware workaround state: power control, clock control, clock-gating control, `CHICKEN_BITS`, `CHICKEN_BITS_2`, idle control, context group boundary, GB address config, HBM page config, and ULV controls.
- Reliability and diagnostics: EDC configuration and counters, EDC clear, error log, physical address captures, dummy registers, performance counters/configuration, credit controls, and status registers.

## Dependencies

These macros are meaningful only when paired with generated SDMA1 register address definitions from the sibling offset header, notably `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma1/sdma1_4_2_offset.h`. The visible names correspond to `mmSDMA1_*` address symbols used by AMDGPU code.

The main direct in-tree consumer is `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v4_0.c`, which includes `sdma1/sdma1_4_2_offset.h` and `sdma1/sdma1_4_2_sh_mask.h` next to the equivalent SDMA0 and SDMA2-SDMA7 headers. That driver uses these generated register definitions with SOC15 register helpers, golden register tables, ring setup, doorbell programming, writeback pointer handling, queue polling, and status/error reporting.

Macro consumers typically combine `_MASK` and `__SHIFT` with helper patterns such as read-modify-write field updates, field extraction, and generated `SOC15_REG_GOLDEN_VALUE` register programming. This chunk does not define those helpers, register offsets, reset values, access permissions, hardware enum meanings, or required sequencing.

The file also depends on adjacent generated SDMA mask headers for other instances (`sdma0`, `sdma2` through `sdma7`) because the SDMA v4 driver handles multiple engines with parallel register layouts. Cross-instance copy/paste and generated-name consistency are part of the implicit contract.

## Risks And Edge Cases

- Boundary incompleteness: line 2569 stops after `SDMA1_RLC5_MIDCMD_CNTL__SPLIT_STATE_MASK`. The `ALLOW_PREEMPT_MASK` for the same register is outside this chunk on line 2570, so this chunk alone must not be treated as a complete `RLC5_MIDCMD_CNTL` definition.
- Generated macro parsing risk: shifts use the suffix `__SHIFT`, while masks use `_MASK`. Parsers should not assume every `__SHIFT` has a matching `_MASK` inside this chunk because chunk boundaries can split a register.
- Alignment-sensitive address fields: many low address fields start at bit 2 or bit 5 and have masks such as `0xFFFFFFFC` or `0xFFFFFFE0`. Incorrect packing can silently discard low address bits or program misaligned queue/IB/CSA/writeback addresses.
- Queue layout repetition risk: GFX, PAGE, and RLC0-RLC5 use nearly identical field layouts. It is easy to substitute a valid but wrong prefix, producing code that compiles while programming the wrong queue.
- Multi-bit field semantic risk: fields such as VMID, VFID, exception, ring size, watermark, packet size, copy mode, split state, context group, performance selector, page size, timeout, and credit fields have meanings not present in this header. The masks alone do not validate legal values.
- Reserved and hardware-workaround fields: register type maps and public control registers include reserved ranges, dummy registers, chicken bits, EDC controls, debug/status captures, and RAS-related fields. Blind writes can violate hardware programming rules even when mask names are available.
- Status/control ambiguity: status, log, clear, and invalidation fields are all represented as masks. The header does not indicate whether bits are read-only, write-one-to-clear, latched, self-clearing, or require ordering with other registers.
- Version/instance coupling: this is specifically SDMA1 4.2. Mixing masks with an offset header from another SDMA instance or ASIC revision can compile but address different hardware bits.

## Unresolved Cross-Chunk References

- The rest of `SDMA1_RLC5_MIDCMD_CNTL` continues after this range with `SDMA1_RLC5_MIDCMD_CNTL__ALLOW_PREEMPT_MASK`.
- RLC6 and RLC7 queue register masks begin after line 2569 and are not visible here.
- The end of the header guard and any remaining generated definitions after RLC5 are outside this chunk; full-file integrity requires later chunks.
- Register offsets, base indices, and instance addressing are in the companion offset header, not in this chunk.
- Reset values, access permissions, field enum values, and required sequencing for microcode load, VM setup, UTCL1 invalidation, queue enable/disable, doorbell programming, preemption, EDC/error handling, and performance-counter capture are not defined here and must be recovered from driver code or hardware documentation.


### chunk_4a3c6adbc3a0_0002 lines 2570-2948

# Chunk Research: chunk_4a3c6adbc3a0_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma1/sdma1_4_2_sh_mask.h`
Line range: 2570-2948

## Scope

This chunk is the final slice of the generated SDMA1 4.2 shift/mask header. It begins with the last mask macro for `SDMA1_RLC5_MIDCMD_CNTL__ALLOW_PREEMPT_MASK`, then defines complete field shift and mask macro groups for SDMA1 RLC queue instances 6 and 7, and ends with the file's closing `#endif`.

The content is data-only C preprocessor API. It contains no structs, enums, functions, inline helpers, or executable statements. The visible register families are the per-RLC ring-buffer, indirect-buffer, context/status, doorbell, watermark, context-save-area, preemption, polling, AQL, minor pointer update, and mid-command registers for `SDMA1_RLC6_*` and `SDMA1_RLC7_*`.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named `SDMA1_<REGISTER>__<FIELD>__SHIFT` and `SDMA1_<REGISTER>__<FIELD>_MASK`.
- The first line is a cross-chunk tail for `SDMA1_RLC5_MIDCMD_CNTL`; the corresponding RLC5 `DATA_VALID`, `COPY_MODE`, `SPLIT_STATE`, and `ALLOW_PREEMPT` shift/mask definitions start before this chunk.
- `SDMA1_RLC6_RB_CNTL` and `SDMA1_RLC7_RB_CNTL` define the same fields: `RB_ENABLE`, `RB_SIZE`, `RB_SWAP_ENABLE`, `RPTR_WRITEBACK_ENABLE`, `RPTR_WRITEBACK_SWAP_ENABLE`, `RPTR_WRITEBACK_TIMER`, `RB_PRIV`, and `RB_VMID`.
- Ring address and pointer registers expose full-width or aligned address/offset fields: `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_RPTR_HI`, `RB_WPTR`, `RB_WPTR_HI`, `RB_RPTR_ADDR_HI`, `RB_RPTR_ADDR_LO`, `RB_WPTR_POLL_ADDR_HI`, and `RB_WPTR_POLL_ADDR_LO`.
- `RB_WPTR_POLL_CNTL` provides polling-control fields for enable, byte swap, F32 polling, frequency, and idle poll count.
- `IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, `IB_SIZE`, and `IB_SUB_REMAIN` describe indirect-buffer enablement, VMID selection, base address, current offsets, and remaining sub-buffer size.
- `CONTEXT_STATUS` exposes status bits for selected, idle, expired, exception, context-switch ability/readiness, preempted state, and preemption disable.
- `DOORBELL`, `DOORBELL_LOG`, and `DOORBELL_OFFSET` define enable/capture, logged backend error/data, and aligned doorbell offset fields.
- `CSA_ADDR_LO` and `CSA_ADDR_HI` define the context-save-area address fields; `PREEMPT` defines the `IB_PREEMPT` request bit.
- `RB_AQL_CNTL` defines AQL enablement, packet size, and packet step; `MINOR_PTR_UPDATE` defines a single enable bit.
- `MIDCMD_DATA0` through `MIDCMD_DATA8` are full 32-bit data payload registers. `MIDCMD_CNTL` defines `DATA_VALID`, `COPY_MODE`, `SPLIT_STATE`, and `ALLOW_PREEMPT`.

The RLC6 and RLC7 macro groups are structurally identical in this chunk. The matching offset header places RLC6 at `mmSDMA1_RLC6_RB_CNTL` offset `0x0380` through `mmSDMA1_RLC6_MIDCMD_CNTL` offset `0x03c9`, and RLC7 at `mmSDMA1_RLC7_RB_CNTL` offset `0x03e0` through `mmSDMA1_RLC7_MIDCMD_CNTL` offset `0x0429`.

## Control Flow

There is no runtime control flow in this chunk. The macros are consumed through C preprocessor token pasting and register helper macros.

The typical consuming flow is:

1. `sdma_v4_0.c` includes `sdma1/sdma1_4_2_offset.h` and this matching shift/mask header.
2. Driver code or register helper macros name a register field, for example `REG_SET_FIELD(value, SDMA1_RLC6_RB_CNTL, RB_ENABLE, 1)`.
3. `REG_FIELD_SHIFT(reg, field)` expands to `reg##__##field##__SHIFT`, and `REG_FIELD_MASK(reg, field)` expands to `reg##__##field##_MASK`.
4. `REG_SET_FIELD` and `REG_GET_FIELD` use these constants to pack or extract bitfields before MMIO register writes or after MMIO register reads.

This chunk affects runtime behavior indirectly: incorrect shift or mask values can cause callers to set the wrong bits when enabling rings, configuring writeback/polling, selecting VMIDs, setting doorbells, handling preemption, or interpreting status.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe bit layout for SDMA1 RLC6/RLC7 hardware registers.
- Consumer state includes ring buffer enablement and size, read/write pointer offsets, write pointer polling addresses and cadence, indirect-buffer state, context-switch/preemption status, doorbell capture/logging, outstanding read/write watermarks, context-save-area addresses, AQL packet controls, and mid-command resume data.
- Address alignment is encoded in masks and shifts: several low address bits are masked off, such as `RB_RPTR_ADDR_LO__ADDR_MASK 0xFFFFFFFCL`, `IB_BASE_LO__ADDR_MASK 0xFFFFFFE0L`, `DOORBELL_OFFSET__OFFSET_MASK 0x0FFFFFFCL`, and `CSA_ADDR_LO__ADDR_MASK 0xFFFFFFFCL`.
- VM/context state is visible through `RB_VMID` in ring control and `CMD_VMID` in indirect-buffer control; consumers must preserve unrelated bits when updating these fields.

## Dependencies

- Direct consumer include: `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v4_0.c` includes `sdma1/sdma1_4_2_sh_mask.h` together with `sdma1/sdma1_4_2_offset.h`.
- Known direct register users in `sdma_v4_0.c` golden settings reference `mmSDMA1_RLC6_RB_RPTR_ADDR_LO`, `mmSDMA1_RLC6_RB_WPTR_POLL_CNTL`, `mmSDMA1_RLC7_RB_RPTR_ADDR_LO`, and `mmSDMA1_RLC7_RB_WPTR_POLL_CNTL`; the corresponding field definitions in this chunk describe the affected `ADDR`, `RPTR_WB_IDLE`, `ENABLE`, `SWAP_ENABLE`, `F32_POLL_ENABLE`, `FREQUENCY`, and `IDLE_POLL_COUNT` fields.
- The companion offset dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma1/sdma1_4_2_offset.h`; it supplies the `mmSDMA1_RLC6_*` and `mmSDMA1_RLC7_*` register offsets and base indexes.
- Field helper dependencies are in `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu.h`, especially `REG_FIELD_SHIFT`, `REG_FIELD_MASK`, `REG_SET_FIELD`, and `REG_GET_FIELD`.
- Related generated headers for other SDMA/GC revisions, such as `sdma1_4_2_2_sh_mask.h`, `gc_10_1_0_default.h`, and `gc_10_3_0_default.h`, provide comparison/default data but are separate ASIC contracts.

## Risks And Invariants

- Numeric fidelity is the central invariant. These generated masks and shifts must match the hardware register database exactly; a one-bit shift error can silently program or read a neighboring field.
- Shift/mask pairs must stay synchronized. For example, `RB_VMID__SHIFT 0x18` must pair with `RB_VMID_MASK 0x0F000000L`, and `CMD_VMID__SHIFT 0x10` must pair with `CMD_VMID_MASK 0x000F0000L`.
- RLC6 and RLC7 are intentionally duplicated per-instance blocks. Copy/paste or regeneration errors that mix `RLC6` and `RLC7` names would compile in many contexts but address or decode the wrong queue instance.
- Aligned address fields intentionally reserve low bits. Treating masked-off bits as usable address data can lose flags such as `RPTR_WB_IDLE` or misalign writeback, polling, doorbell, or CSA addresses.
- `CONTEXT_STATUS__EXCEPTION_MASK 0x00000070L` spans multiple bits starting at shift `0x4`; consumers must treat it as a multi-bit field rather than a Boolean bit.
- The chunk begins mid-register group with the final RLC5 mask. Chunk-local validators must not interpret that as a complete RLC5 definition.
- The chunk closes the include guard at line 2948. Any merge or slicing operation must preserve the single closing `#endif` for the full header, not duplicate it in intermediate generated fragments.
- Manual edits are high risk because token-pasting helper macros depend on exact spelling: `SDMA1_RLC7_MIDCMD_CNTL__ALLOW_PREEMPT_MASK` is an API name, not just documentation.

## Unresolved Cross-Chunk References

- The beginning of `SDMA1_RLC5_MIDCMD_CNTL` is in the previous chunk; only `ALLOW_PREEMPT_MASK` is visible here.
- Earlier chunks define the SDMA1 global, GFX, PAGE, and RLC0-RLC5 field groups that establish the repeated per-queue pattern used by RLC6 and RLC7.
- Runtime call paths that actually program RLC6/RLC7 queue state are outside this chunk; the visible direct use is limited to golden settings plus generic shift/mask helper inclusion.
- Default reset values for the exact SDMA1 4.2 RLC6/RLC7 fields are not provided in this chunk. Comparable GC default headers show related SDMA1 RLC defaults, but those are separate generated files.
- Hardware semantics beyond field names, such as the legal values for `RB_SIZE`, `RPTR_WRITEBACK_TIMER`, `FREQUENCY`, `IDLE_POLL_COUNT`, `AQL_PACKET_SIZE`, `PACKET_STEP`, and `SPLIT_STATE`, require external ASIC documentation or consuming driver logic.

