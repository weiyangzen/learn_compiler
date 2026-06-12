# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma1/sdma1_4_2_2_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_73ff8dcb8573_0001: lines 1-2570
- chunk_e04956761f8f_0002: lines 2571-2956

## Synthesized Findings

### chunk_73ff8dcb8573_0001 lines 1-2570

# Chunk Research: chunk_73ff8dcb8573_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma1/sdma1_4_2_2_sh_mask.h`
Line range: 1-2570

## Scope

This chunk is the opening slice of the generated AMD SDMA1 4.2.2 shift/mask header. It starts with the AMD MIT-style license, opens the `_sdma1_4_2_2_SH_MASK_HEADER` include guard, and defines bitfield `__SHIFT` and `_MASK` constants for the `sdma1_sdma1dec` address block.

The range is data-only C preprocessor content. It contains no functions, structs, enums, inline helpers, or executable statements. The visible definitions cover global SDMA1 registers, public/context register type bitmaps, MMHUB/VM/UTCL1 controls, status and error reporting, performance counters, virtualization/IOV fields, the GFX and PAGE queue register groups, and RLC queue groups from RLC0 through most of RLC5. The chunk ends on the `//SDMA1_RLC5_MIDCMD_CNTL` marker; the fields for that register begin after this requested range.

## APIs And Data Defined

- The public API surface is a large set of preprocessor constants named `SDMA1_<REGISTER>__<FIELD>__SHIFT` and `SDMA1_<REGISTER>__<FIELD>_MASK`.
- There are 2,123 visible `#define` lines in this range, including the include guard. Most non-guard defines come in field pairs: a bit shift and the corresponding bit mask.
- Single-field registers expose full-register values, for example `SDMA1_UCODE_DATA__VALUE_MASK`, `SDMA1_PROGRAM__STREAM_MASK`, mid-command data register masks, dummy register masks, and performance counter result masks.
- Multi-field control registers expose packed bit layout for SDMA behavior, including `SDMA1_CNTL`, `SDMA1_CHICKEN_BITS`, `SDMA1_CLK_CTRL`, `SDMA1_POWER_CNTL`, `SDMA1_FREEZE`, `SDMA1_F32_CNTL`, and phase quantum registers.
- Register type bitmaps such as `SDMA1_CONTEXT_REG_TYPE0` through `TYPE3` and `SDMA1_PUB_REG_TYPE0` through `TYPE3` define one-bit membership maps for context/public register save, restore, or access classification.
- VM and virtualization fields cover `SDMA1_VM_CNTL`, `SDMA1_VM_CTX_LO/HI`, `SDMA1_VM_CTX_CNTL`, `SDMA1_ACTIVE_FCN_ID`, `SDMA1_VIRT_RESET_REQ`, `SDMA1_VF_ENABLE`, and GPU IOV violation logs.
- UTCL1 fields cover read/write status FIFOs, page fault/null status, invalidation controls, XNACK address/vector reporting, timeout limits, page request attributes, and watermarks.
- Queue families are repeated with near-identical field layout for `GFX`, `PAGE`, and `RLC0` through `RLC5`: ring buffer control/base/read/write pointers, write-pointer polling, indirect buffer control/base/size, skip count, context status, doorbell, watermark, CSA addresses, preempt, AQL, minor pointer update, mid-command data, and mid-command control.

## Control Flow

There is no runtime control flow in this chunk. These macros are consumed by C code that reads, writes, masks, and updates MMIO registers.

The typical consuming flow is:

1. A source file includes the matching SDMA1 offset header and this shift/mask header.
2. Code computes an MMIO address from `mmSDMA1_*` offset macros, often through `SOC15_REG_OFFSET(...)` or a queue-specific base calculation.
3. Read/modify/write helpers combine a register value with these `_MASK` and `__SHIFT` constants to extract or update fields.
4. Golden register tables and queue setup paths use the masks to preserve reserved bits while programming control fields.

For Arcturus-specific KFD code, `amdgpu_amdkfd_arcturus.c` includes `sdma1/sdma1_4_2_2_offset.h` and this header. It uses SDMA1 RLC offsets to derive per-engine/per-queue register bases; field masks from this generated family govern ring enablement, polling, preemption, and queue state programming in nearby SDMA paths.

## State And Data Effects

- The chunk itself has no mutable state and performs no hardware access.
- Its constants describe hardware register layout and therefore affect state indirectly through consumers.
- Affected hardware state includes SDMA microcode access, VM context selection, virtual function reset/enabling, SDMA power and clock behavior, ring/IB enablement, doorbell capture/enabling, write pointer polling, AQL mode, preemption and freeze state, context status, UTCL1 translation/cache behavior, XNACK reporting, EDC/ECC status, performance counting, and GPU IOV violation reporting.
- Queue-state layouts are repeated across GFX, PAGE, and RLC queues. Consumers can use a common programming model only because the masks and shifts stay aligned across those repeated register groups.
- Reserved masks are part of the contract. They identify bits that should generally be preserved or ignored unless the hardware specification says otherwise.

## Dependencies

- The paired offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma1/sdma1_4_2_2_offset.h`; it supplies `mmSDMA1_*` register offsets corresponding to these field layouts.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_arcturus.c` includes this header together with the SDMA0-SDMA7 4.2.2 generated headers for Arcturus SDMA queue handling.
- Broader SDMA setup code, including `sdma_v4_0.c`, uses SDMA1 register names in golden-setting tables and queue/control paths. Matching shift/mask definitions are needed when those paths update individual fields rather than raw register values.
- Register access depends on AMDGPU MMIO helpers and SOC15 address macros such as `SOC15_REG_OFFSET`, `RREG32`, `WREG32`, and generated `SOC15_REG_GOLDEN_VALUE` table entries.
- Neighbor generated headers for `sdma0`, `sdma2`, ..., `sdma7` define equivalent fields for other SDMA engines. The queue layout symmetry across engines is assumed by shared SDMA and KFD code.

## Risks And Invariants

- The main invariant is exact generated-register-map fidelity. Changing a mask or shift can silently corrupt unrelated bits in a hardware register.
- Masks and shifts must remain paired for each field. A correct mask with an incorrect shift, or vice versa, can pass compilation but write the wrong packed value.
- Many fields occupy high bits, including `0x80000000L`. Consumers must use unsigned-width arithmetic or otherwise avoid signed overflow and sign-extension surprises.
- Repeated GFX/PAGE/RLC queue blocks intentionally share field layouts. Mechanical edits must not accidentally rename one queue instance or copy a field from another SDMA engine prefix.
- Reserved fields are explicitly present in several register bitmaps. A tool that treats `RESERVED` definitions as dead code could remove masks that are useful for preserve/ignore logic or documentation.
- The include guard opens in this chunk but closes after line 2570. This requested range is not a standalone compilable header.
- The chunk boundary is mid-register-group: `SDMA1_RLC5_MIDCMD_CNTL` is named at line 2570, but its actual field definitions are outside the range.

## Unresolved Cross-Chunk References

- Lines after 2570 define the `SDMA1_RLC5_MIDCMD_CNTL` fields, continue with RLC6/RLC7 queue blocks, and close the include guard.
- The matching SDMA1 offset macros are outside this chunk; absolute register addresses cannot be derived from shift/mask data alone.
- The code paths that program these fields are outside this header, primarily in AMDGPU SDMA, SOC15, KFD, virtualization, power, and golden-register programming files.
- Field meanings are inferable from names but not fully documented here. The authoritative source for legal values, write-one-to-clear behavior, reserved bit rules, and hardware side effects is the ASIC register specification or generator input.
- Cross-engine consistency with `sdma0_4_2_2_sh_mask.h` and `sdma2` through `sdma7` is assumed by shared code but not verified within this chunk.


### chunk_e04956761f8f_0002 lines 2571-2956

# Chunk Research: chunk_e04956761f8f_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma1/sdma1_4_2_2_sh_mask.h`  
Line range: 2571-2956

## Scope

This chunk is the tail of a generated-style AMD SDMA1 register shift/mask header. It starts inside the `SDMA1_RLC5_MIDCMD_CNTL` register definition, then fully covers the `SDMA1_RLC6_*` and `SDMA1_RLC7_*` register-field macros, and ends with the file-level `#endif`.

There are no functions, structs, enums, includes, or executable statements in this range. The API surface is entirely C preprocessor macros that describe bit shifts and bit masks for hardware register fields.

## APIs and Exports

The chunk exports 300 `#define` constants. Each logical field is represented by one or both of:

- `SDMA1_<block>_<register>__<field>__SHIFT`: bit offset for the field.
- `SDMA1_<block>_<register>__<field>_MASK`: bit mask for the field.

Visible macro groups:

- `SDMA1_RLC5_MIDCMD_CNTL`: only the trailing mid-command control fields are present in this chunk: `DATA_VALID`, `COPY_MODE`, `SPLIT_STATE`, and `ALLOW_PREEMPT`.
- `SDMA1_RLC6_*`: complete visible RLC6 register-field block for ring buffer control, base pointers, read/write pointers, write-pointer polling, indirect buffer control, context status, doorbell, watermarks, CSA address, preemption, AQL control, minor pointer update, and mid-command data/control registers.
- `SDMA1_RLC7_*`: the same visible register-field pattern as RLC6, with equivalent field layouts under the RLC7 prefix.

Important RLC6/RLC7 register families in this chunk:

- Ring buffer setup: `RB_CNTL`, `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_RPTR_HI`, `RB_WPTR`, `RB_WPTR_HI`.
- Write pointer polling and writeback: `RB_WPTR_POLL_CNTL`, `RB_RPTR_ADDR_HI`, `RB_RPTR_ADDR_LO`, `RB_WPTR_POLL_ADDR_HI`, `RB_WPTR_POLL_ADDR_LO`.
- Indirect buffer registers: `IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, `IB_SIZE`, `IB_SUB_REMAIN`.
- Scheduling/context state: `SKIP_CNTL`, `CONTEXT_STATUS`, `PREEMPT`, `MINOR_PTR_UPDATE`.
- Doorbell/status/diagnostic registers: `DOORBELL`, `STATUS`, `DOORBELL_LOG`, `DOORBELL_OFFSET`, `DUMMY_REG`.
- Resource and queue behavior: `WATERMARK`, `CSA_ADDR_LO`, `CSA_ADDR_HI`, `RB_AQL_CNTL`.
- Mid-command save/restore or split-copy state: `MIDCMD_DATA0` through `MIDCMD_DATA8`, plus `MIDCMD_CNTL`.

## Control Flow

There is no runtime control flow. The only control-flow-like construct in the chunk is the closing `#endif` at line 2956, which terminates a conditional opened before this chunk, probably the header guard or generated include guard for this register header.

Consumers create behavior by combining these macros with register read/write helpers elsewhere, typically by shifting values by the `__SHIFT` constant and masking with the corresponding `_MASK` constant. This chunk itself performs no validation, sequencing, register access, or branching.

## State Model

The macros describe hardware-visible state for SDMA1 RLC queues 6 and 7, plus the tail of queue 5 mid-command state.

State represented by RLC6/RLC7 macros includes:

- Queue enablement and attributes: `RB_ENABLE`, `RB_SIZE`, `RB_SWAP_ENABLE`, `RB_PRIV`, and `RB_VMID`.
- Ring pointer state: low/high read and write pointer offsets, read-pointer writeback address, and write-pointer polling address.
- Writeback/polling behavior: `RPTR_WRITEBACK_ENABLE`, `RPTR_WRITEBACK_SWAP_ENABLE`, `RPTR_WRITEBACK_TIMER`, `F32_POLL_ENABLE`, `FREQUENCY`, and `IDLE_POLL_COUNT`.
- Indirect buffer state: enablement, swap mode, base address, size, current read pointer, command VMID, and sub-remaining size.
- Context/scheduler status: selected, idle, expired, exception, context-switch able/ready, preempted, and preempt-disable bits.
- Doorbell state: enable/captured bits, offset, logged backend error, and logged data.
- Flow-control and performance knobs: read/write outstanding watermarks and AQL packet sizing/step controls.
- Preemption and mid-command state: `IB_PREEMPT`, `DATA_VALID`, `COPY_MODE`, `SPLIT_STATE`, `ALLOW_PREEMPT`, and nine 32-bit mid-command data registers.

The constants encode alignment constraints implicitly. Examples visible in this range include address fields starting at bit 2 (`*_ADDR_LO`, `DOORBELL_OFFSET`, `CSA_ADDR_LO`, `RB_WPTR_POLL_ADDR_LO`), indirect-buffer base low starting at bit 5, and offsets using masks such as `0x003FFFFCL`.

## Dependencies and Integration

This header chunk depends only on the C preprocessor and on external code knowing the register addresses and access helpers. Address definitions for the same registers are expected to live in sibling generated headers, commonly an `*_offset.h` file or another section of this ASIC register include tree.

The macros are meant to be consumed by AMDGPU SDMA code or generated register access utilities. Integration usually requires:

- A register address macro for the same register name.
- A helper or inline operation that applies mask/shift pairs consistently.
- Hardware sequencing rules from SDMA queue setup code, because this header only exposes field layout.

RLC6 and RLC7 are structurally mirrored in this chunk. Code that handles multiple RLC queues may rely on that naming regularity, but the C preprocessor does not provide type safety or compile-time association between a register address and its mask macros.

## Risks

- Bitfield drift: these constants must exactly match the SDMA1 4.2.2 hardware specification. A wrong shift or mask can silently program the wrong register bits.
- Copy/paste symmetry risk: RLC6 and RLC7 definitions are nearly identical. This is expected for replicated queues, but it also makes accidental prefix or value mismatches hard to spot in review.
- Partial chunk boundary: the `SDMA1_RLC5_MIDCMD_CNTL` block begins before line 2571. Any whole-register analysis for RLC5 needs the previous chunk.
- Address/mask coupling risk: consumers must pair these masks with matching register address macros from elsewhere. The header itself cannot prevent using an RLC6 mask with an RLC7 address or vice versa.
- Literal width/sign risk: masks use `L` suffixes. On normal Linux C targets this is acceptable, but downstream tooling that assumes fixed 32-bit unsigned constants should normalize the values explicitly.
- Alignment risk: low-address fields mask off low bits. Callers that pass byte addresses without applying the expected alignment and shift may lose address bits.
- Header closure risk: because the range ends with `#endif`, edits that add content after line 2956 would place it outside the include guard unless the earlier conditional structure is changed.

## Unresolved Cross-Chunk References

- The start of `SDMA1_RLC5_MIDCMD_CNTL` is outside this chunk. Lines 2571-2578 expose only its field shifts and masks; the preceding comment and any earlier RLC5 register blocks must be resolved from the previous chunk.
- The opening conditional matched by the final `#endif` is outside this chunk. The guard name and any file prologue/license/generator metadata must be resolved from earlier lines.
- Register address definitions are not present in this chunk. Any consumer analysis needs the companion address/header definitions for `SDMA1_RLC6_*` and `SDMA1_RLC7_*`.
- Runtime usage is not visible here. The actual ordering rules for enabling rings, configuring doorbells, setting VMIDs, programming IBs, and triggering preemption must be resolved in AMDGPU SDMA implementation files that include this header.

