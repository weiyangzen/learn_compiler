# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma5/sdma5_4_2_2_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_a3669d334faa_0001: lines 1-2570
- chunk_10f41f78b243_0002: lines 2571-2956

## Synthesized Findings

### chunk_a3669d334faa_0001 lines 1-2570

# Chunk Research: chunk_a3669d334faa_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma5/sdma5_4_2_2_sh_mask.h`
Line range: 1-2570

## Scope

This chunk is the opening slice of the generated SDMA5 4.2.2 shift/mask header. It contains the AMD MIT-style license, opens the `_sdma5_4_2_2_SH_MASK_HEADER` include guard, and defines C preprocessor constants for bit positions and masks in the `sdma5_sdma5dec` register block.

The range is data-only preprocessor content. It contains no structs, enums, functions, inline helpers, or executable statements. Visible definitions cover public SDMA5 control/status registers, virtualization and VM context fields, generated context/public register-type bitmaps, SDMA engine control fields, UTCL1/XNACK/status/performance/IOV fields, the complete GFX and PAGE queue field groups, complete RLC0 through RLC4 queue field groups, and most of the RLC5 queue field group. The chunk ends on the `//SDMA5_RLC5_MIDCMD_CNTL` register marker; the actual field definitions for that register begin after this requested range.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named like `SDMA5_<REGISTER>__<FIELD>__SHIFT` and `SDMA5_<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` constants define the least-significant bit position for a field. Matching `_MASK` constants define the field's raw register mask.
- Lines 1-2570 contain 2,123 `#define` directives. Excluding the include guard, the visible register-field API contains 1,061 shift macros and 1,061 mask macros.
- Most fields are 32-bit register fields represented with hex constants ending in `L`, including full-width data/address masks such as `0xFFFFFFFFL`.
- Several low-address fields encode address alignment through nonzero shifts and low-bit-cleared masks, for example `*_ADDR_LO__ADDR__SHIFT 0x2` with `0xFFFFFFFCL`, IB base low address fields shifted by `0x5`, and IB read/offset fields shifted by `0x2`.

Major visible register families include:

- Microcode, VM, virtualization, and context-map registers: `SDMA5_UCODE_ADDR/DATA`, `SDMA5_VM_CNTL`, `SDMA5_VM_CTX_LO/HI/CNTL`, `SDMA5_ACTIVE_FCN_ID`, `SDMA5_VIRT_RESET_REQ`, `SDMA5_VF_ENABLE`, `SDMA5_CONTEXT_REG_TYPE0..3`, and `SDMA5_PUB_REG_TYPE0..3`.
- Global SDMA controls and status: `SDMA5_MMHUB_CNTL`, `SDMA5_POWER_CNTL`, `SDMA5_CLK_CTRL`, `SDMA5_CNTL`, `SDMA5_CHICKEN_BITS`, `SDMA5_GB_ADDR_CONFIG`, `SDMA5_PROGRAM`, `SDMA5_STATUS_REG`, `SDMA5_STATUS1_REG`, `SDMA5_STATUS2_REG`, `SDMA5_STATUS3_REG`, freeze/phase quantum registers, EDC counters/config, atomic preop registers, F32 control/counter, CRD, ULV, error log, and dummy registers.
- UTCL1 and memory-translation diagnostics: `SDMA5_UTCL1_CNTL`, watermarks, read/write status, invalidation registers, read/write XNACK vectors, timeout, page fields, physical address low/high, and relaxed-ordering LUT fields.
- Performance and violation logging: `SDMA5_PERFMON_CNTL`, perf counter results, tag delay range, `SDMA5_GPU_IOV_VIOLATION_LOG`, `SDMA5_GPU_IOV_VIOLATION_LOG2`, and EA double-bit address fields.
- Queue/register contexts: repeated GFX, PAGE, RLC0, RLC1, RLC2, RLC3, RLC4, and partial RLC5 groups define ring buffer control/base/read/write pointers, writeback/polling controls, IB controls and addresses, context status, doorbell state, watermark, CSA address, preempt, AQL control, minor pointer update, mid-command data registers, and mid-command control fields where complete.

## Control Flow

There is no runtime control flow in this chunk. These macros participate in control flow indirectly through macro expansion in SDMA driver code.

Typical consuming flow:

1. A source file includes `sdma5_4_2_2_offset.h` for register offsets and this `sdma5_4_2_2_sh_mask.h` for fields.
2. Code builds a register address with an offset macro such as `mmSDMA5_RLC0_RB_CNTL` and an address helper such as `SOC15_REG_OFFSET(...)`.
3. Code reads, writes, or updates fields using AMD register helpers such as `REG_SET_FIELD` and `REG_GET_FIELD`, which paste the register and field names into this header's `__SHIFT` and `_MASK` macros.
4. The resulting values program SDMA engine state, queue state, VM behavior, doorbells, interrupts/status reporting, power/clock controls, or diagnostic/performance paths.

The chunk therefore changes runtime behavior only through compile-time constants. A wrong shift or mask can preserve compilation while changing which bits are written or decoded in hardware.

## State And Data Effects

- The chunk itself has no mutable program state and performs no reads or writes.
- Its constants describe hardware register layout for SDMA5, especially bitfield packing and extraction.
- Consumer-visible state includes SDMA microcode access, VM context state, virtual-function/PF state, context save/restore register maps, ring buffer and IB queue state, doorbell enable/capture state, write pointer polling and writeback state, preemption state, AQL packet stepping, UTCL1 translation/XNACK state, power/clock gating state, status/error/EDC state, and performance counters.
- Field widths and alignment masks are part of the hardware contract. For example, queue addresses, pointer offsets, VMIDs, outstanding read/write watermarks, XNACK vectors, and context-status exception fields all rely on preserving exact masks.
- Repeated queue blocks have intentionally parallel field layouts across `GFX`, `PAGE`, and `RLC0..RLC5` prefixes; callers can select different engines/queues while applying the same conceptual field operations.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v4_0.c` includes this header together with `sdma5/sdma5_4_2_2_offset.h` and sibling SDMA instance headers. It uses SDMA offsets in golden settings, register lists, address calculations, and SDMA queue/control programming paths.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_arcturus.c` includes this header and the matching offset header while deriving SDMA engine/RLC register bases for Arcturus KFD queue handling.
- The matching register offset dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma5/sdma5_4_2_2_offset.h`; this chunk supplies fields but not register addresses.
- Sibling generated SDMA headers for `sdma0` through `sdma7` define comparable fields for other SDMA instances. Some consumers use SDMA0 field names for common layouts while using per-engine offsets for addressing, so SDMA5 naming still has to stay consistent with the instance family.
- Register access depends on AMDGPU SOC15 and register-field helpers such as `SOC15_REG_OFFSET`, `RREG32`, `WREG32`, `REG_SET_FIELD`, `REG_GET_FIELD`, and golden-register macros.

## Risks And Invariants

- Exact numeric fidelity is the main invariant. A changed mask or shift can silently write the wrong hardware bits, decode status incorrectly, or corrupt queue programming.
- Field macro names are API, not decoration. Token-pasting helpers require the exact `SDMA5_REGISTER__FIELD__SHIFT` and `SDMA5_REGISTER__FIELD_MASK` spelling.
- Each visible field should have a matching shift and mask. In this requested range the field macro counts are balanced, but the final visible register marker `SDMA5_RLC5_MIDCMD_CNTL` has no local fields because its definitions are in the next chunk.
- Repeated queue groups must remain layout-consistent across `GFX`, `PAGE`, and RLC queues where the hardware contract says they are parallel. Copying a field from one group into another with the wrong prefix or mask could compile but affect the wrong queue state.
- Address and pointer fields carry alignment assumptions in their low-bit masks. Expanding or shrinking those masks risks passing unaligned queue, CSA, IB, doorbell, or writeback addresses to hardware.
- Reserved fields are still defined and sometimes cover large parts of registers. Consumers and validators must not assume every named field is intended for normal software writes.
- The include guard opens in this chunk but closes after line 2570, so this range is not a standalone compilable header.
- The file appears generated; manual edits are high-risk unless backed by an authoritative register database update or a documented hardware correction.

## Unresolved Cross-Chunk References

- The rest of `sdma5_4_2_2_sh_mask.h` after line 2570 contains the field definitions for `SDMA5_RLC5_MIDCMD_CNTL`, the remaining RLC6/RLC7 queue groups, and the closing `#endif`.
- Absolute register addresses require `sdma5_4_2_2_offset.h` and SOC15 base-address data; this chunk only provides bit positions and masks.
- Runtime semantics are implemented outside this header in AMDGPU SDMA and KFD code. This chunk does not show how each field value is chosen, sequenced, or validated.
- The hardware generator/source database that explains reserved fields, register gaps, repeated layouts, and SDMA5-specific differences from sibling SDMA instances is not visible in this chunk.


### chunk_10f41f78b243_0002 lines 2571-2956

# Chunk Research: chunk_10f41f78b243_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma5/sdma5_4_2_2_sh_mask.h`
Line range: 2571-2956

## Scope

This chunk is the final slice of the generated SDMA5 4.2.2 shift/mask header. It contains C preprocessor constants for SDMA5 RLC queue bitfields and closes the `_sdma5_4_2_2_SH_MASK_HEADER` include guard at line 2956.

The range is data-only preprocessor content. It starts inside the `SDMA5_RLC5_MIDCMD_CNTL` block, then defines complete shift/mask groups for `SDMA5_RLC6_*` and `SDMA5_RLC7_*`. It contains no functions, structs, enums, inline helpers, executable statements, or direct MMIO access.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named like `SDMA5_RLC6_RB_CNTL__RB_ENABLE__SHIFT` and `SDMA5_RLC6_RB_CNTL__RB_ENABLE_MASK`.
- `__SHIFT` macros define bit positions used to construct or extract fields. `*_MASK` macros define the matching bit masks.
- The opening lines complete the `SDMA5_RLC5_MIDCMD_CNTL` field definitions: `DATA_VALID`, `COPY_MODE`, `SPLIT_STATE`, and `ALLOW_PREEMPT`.
- The `SDMA5_RLC6_*` and `SDMA5_RLC7_*` blocks are structurally identical per-queue definitions for ring buffer, indirect buffer, context status, doorbell, watermark, context-save-area, preemption, AQL, minor pointer update, and mid-command state registers.

Major register field families in this chunk:

- Ring buffer control and pointers: `RB_CNTL`, `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_RPTR_HI`, `RB_WPTR`, `RB_WPTR_HI`, `RB_RPTR_ADDR_HI`, and `RB_RPTR_ADDR_LO`.
- Write-pointer polling: `RB_WPTR_POLL_CNTL`, `RB_WPTR_POLL_ADDR_HI`, and `RB_WPTR_POLL_ADDR_LO`, including enable, swap, F32 polling, frequency, and idle-poll-count fields.
- Indirect buffer execution state: `IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, `IB_SIZE`, and `IB_SUB_REMAIN`.
- Queue scheduling and state: `SKIP_CNTL`, `CONTEXT_STATUS`, `STATUS`, `WATERMARK`, `PREEMPT`, `MINOR_PTR_UPDATE`, and `DUMMY_REG`.
- Doorbell programming and diagnostics: `DOORBELL`, `DOORBELL_LOG`, and `DOORBELL_OFFSET`.
- Queue memory and packet mode: `CSA_ADDR_LO`, `CSA_ADDR_HI`, and `RB_AQL_CNTL`.
- Mid-command save/restore state: `MIDCMD_DATA0` through `MIDCMD_DATA8` plus `MIDCMD_CNTL`.

Notable field contracts:

- `RB_CNTL` encodes enable, size, byte-swap, read-pointer writeback, privilege, and VMID fields. `RB_VMID` uses mask `0x0F000000L`.
- 64-bit addresses and pointers are split into low/high registers. Several low registers reserve alignment bits, for example `RB_RPTR_ADDR_LO__ADDR_MASK 0xFFFFFFFCL`, `DOORBELL_OFFSET__OFFSET_MASK 0x0FFFFFFCL`, `CSA_ADDR_LO__ADDR_MASK 0xFFFFFFFCL`, and `IB_BASE_LO__ADDR_MASK 0xFFFFFFE0L`.
- `CONTEXT_STATUS` exposes selected, idle, expired, exception, context-switch, preempted, and preempt-disable bits. `EXCEPTION` is a multi-bit field with mask `0x00000070L`.
- `DOORBELL` has enable at bit 28 and captured at bit 30.
- `MIDCMD_DATA*` registers are full 32-bit data words; `MIDCMD_CNTL` has validity, copy mode, split state, and allow-preempt controls.

## Control Flow

There is no runtime control flow inside this chunk. The macros affect control flow indirectly when included by AMDGPU SDMA code and used by register access helpers such as `REG_SET_FIELD`, `RREG32`, `WREG32`, and SoC register-offset macros.

The visible consuming pattern in `amdgpu_amdkfd_arcturus.c` computes an SDMA RLC queue register offset from `engine_id` and `queue_id`, then programs or reads RLC registers using the RLC0 offsets and masks as a strided template. For example, the KFD SDMA load path disables `RB_ENABLE`, polls `CONTEXT_STATUS.IDLE`, programs doorbell and ring pointer/base registers, then sets `RB_ENABLE` again. The dump path walks the same register ranges through `MIDCMD_CNTL`.

For SDMA5 specifically, `amdgpu_amdkfd_arcturus.c` includes this header and the matching offset header, while `sdma_v4_0.c` includes it for SDMA instance support and golden-register setup. The exact `RLC6` and `RLC7` mask names in this chunk are generated per-queue names; visible hand-written code often uses queue-strided RLC0 names rather than directly spelling every RLC6/RLC7 macro.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants are compile-time data for encoding and decoding 32-bit SDMA queue register values.
- Hardware state reached by consumers includes queue enablement, ring size and base address, read/write pointers, pointer writeback address, indirect-buffer execution state, doorbell behavior, VMID/privilege fields, AQL mode, context-save area address, preemption state, and mid-command context state.
- The `RLC6` and `RLC7` groups represent queue-local state for SDMA5 queues 6 and 7. Runtime code can reach those queues either through explicit `mmSDMA5_RLC6_*`/`mmSDMA5_RLC7_*` offset macros from the companion offset header or through queue-stride arithmetic based on `queue_id`.
- Field masks are part of the ABI-like hardware contract. Incorrect masks can preserve compilation while causing writes to reserved bits, dropping high address bits, failing to enable a queue, or misreading queue-idle/preemption status.

## Dependencies

- Companion offset dependency: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma5/sdma5_4_2_2_offset.h` defines the `mmSDMA5_RLC6_*` and `mmSDMA5_RLC7_*` register offsets paired with the field masks in this chunk.
- SDMA5 consumers include `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_arcturus.c`, which includes all SDMA0-SDMA7 4.2.2 offset and mask headers and computes per-engine/per-queue RLC offsets.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v4_0.c` also includes this header and maps SDMA instance 5 through `adev->reg_offset[SDMA5_HWIP][0][1]`.
- Register access and bitfield manipulation rely on AMDGPU infrastructure macros and helpers such as `SOC15_REG_OFFSET`, `SOC15_REG_GOLDEN_VALUE`, `REG_SET_FIELD`, `RREG32`, and `WREG32`.
- Semantic consistency depends on neighboring generated headers for `sdma0` through `sdma7` and earlier chunks of this file. The same RLC queue layout appears repeatedly across SDMA engines and queue numbers.

## Risks And Invariants

- Numeric fidelity is the central invariant. A wrong shift or mask can silently corrupt SDMA queue programming while leaving all C code syntactically valid.
- The paired shift/mask names must stay exact. Token-pasting macros and human-written field helpers depend on the register block name, field name, and `__SHIFT`/`_MASK` suffix conventions.
- RLC6 and RLC7 layouts must remain identical unless the hardware register map explicitly diverges. Copy/paste or generation errors between the two queue blocks would be hard to detect at compile time.
- Alignment masks matter for address fields. Low-bit reservations in `IB_BASE_LO`, `RB_RPTR_ADDR_LO`, `RB_WPTR_POLL_ADDR_LO`, `CSA_ADDR_LO`, and `DOORBELL_OFFSET` imply hardware alignment requirements that consumers must honor.
- Full-width masks such as `0xFFFFFFFFL` are used for raw pointer/data registers. Treating these as signed values or narrowing them in downstream code would be unsafe.
- `CONTEXT_STATUS__IDLE_MASK` and `RB_CNTL__RB_ENABLE_MASK` are used by queue load/destroy flows to decide when it is safe to reprogram queue state. Wrong values can lead to timeout, premature reuse, or stuck queue handling.
- This chunk closes the header include guard. Any merged report must account for the previous chunks opening the guard and defining the public/global SDMA5 and RLC0-RLC5 field groups.

## Unresolved Cross-Chunk References

- Lines before 2571 contain the license, include guard opening, global SDMA5 field masks, GFX/PAGE queue fields, and RLC0-RLC5 queue blocks. This chunk begins mid-`SDMA5_RLC5_MIDCMD_CNTL`, so the associated `SDMA5_RLC5_MIDCMD_DATA*` definitions are outside the range.
- The matching `sdma5_4_2_2_offset.h` register addresses are outside this source file. This chunk only describes field positions inside registers, not their MMIO offsets.
- The runtime queue-stride assumptions used by `amdgpu_amdkfd_arcturus.c` are outside this header. This chunk shows generated per-queue masks, but not the code that chooses queue 6 or queue 7.
- Hardware reset values, reserved-bit requirements, and the authoritative generator database are not visible here.
- Other SDMA engine headers (`sdma0` through `sdma7`) provide parallel generated maps. Cross-engine consistency can be inferred but not fully proven from this chunk alone.

