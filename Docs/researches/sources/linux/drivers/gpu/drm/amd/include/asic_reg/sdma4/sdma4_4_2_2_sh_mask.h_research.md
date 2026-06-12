# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma4/sdma4_4_2_2_sh_mask.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_399047b43c79_0001: lines 1-2570
- chunk_0dbad6a94097_0002: lines 2571-2956

## Synthesized Findings

### chunk_399047b43c79_0001 lines 1-2570

# Chunk Research: chunk_399047b43c79_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma4/sdma4_4_2_2_sh_mask.h`
Line range: 1-2570

## Scope and Structure

This chunk is the first 2,570 lines of a generated AMDGPU ASIC register-field mask header for the SDMA4.4.2.2 `sdma4_sdma4dec` address block. It contains the license, include guard `_sdma4_4_2_2_SH_MASK_HEADER`, one address-block marker, 423 `//SDMA4_*` register comment blocks, and 2,123 preprocessor `#define` constants. There are no C functions, structs, enums, inline helpers, executable statements, or storage definitions in this chunk.

The exported interface is entirely macro-based. Each register field is represented by one or both of:

- `SDMA4_<REGISTER>__<FIELD>__SHIFT`: bit offset for the field.
- `SDMA4_<REGISTER>__<FIELD>_MASK`: bit mask for the field, generally a 32-bit hexadecimal constant with `L` suffix.

These macros are consumed by AMDGPU SDMA register programming code together with companion address/register-offset headers. The header itself does not define register addresses; it only defines bit layout metadata for registers named by other generated headers.

## API Surface

The chunk begins with public SDMA microcode, VM, virtualization, and context-register selector masks:

- `SDMA4_UCODE_ADDR`, `SDMA4_UCODE_DATA`, `SDMA4_VM_CNTL`, `SDMA4_VM_CTX_LO`, `SDMA4_VM_CTX_HI`, `SDMA4_ACTIVE_FCN_ID`, `SDMA4_VM_CTX_CNTL`, `SDMA4_VIRT_RESET_REQ`, and `SDMA4_VF_ENABLE`.
- `SDMA4_CONTEXT_REG_TYPE0` through `SDMA4_CONTEXT_REG_TYPE3`, which encode per-context register presence bits for GFX queue state.
- `SDMA4_PUB_REG_TYPE0` through `SDMA4_PUB_REG_TYPE3`, which encode public register type bitmaps. These include references to public control/status registers, UTCL1 registers, performance counters, IOV violation logs, ULV state, and context selector groups.

Public control and status register field macros cover:

- Power and clock control: `SDMA4_POWER_CNTL`, `SDMA4_CLK_CTRL`, `SDMA4_POWER_CNTL_IDLE`, `SDMA4_ULV_CNTL`.
- Engine control: `SDMA4_CNTL`, `SDMA4_CHICKEN_BITS`, `SDMA4_CHICKEN_BITS_2`, `SDMA4_UNBREAKABLE`.
- Addressing/configuration: `SDMA4_GB_ADDR_CONFIG`, `SDMA4_GB_ADDR_CONFIG_READ`, `SDMA4_MMHUB_CNTL`, `SDMA4_PHYSICAL_ADDR_LO`, `SDMA4_PHYSICAL_ADDR_HI`.
- Status and diagnostics: `SDMA4_STATUS_REG`, `SDMA4_STATUS1_REG`, `SDMA4_STATUS2_REG`, `SDMA4_STATUS3_REG`, `SDMA4_ERROR_LOG`, `SDMA4_GPU_IOV_VIOLATION_LOG`, `SDMA4_GPU_IOV_VIOLATION_LOG2`, `SDMA4_UCODE_CHECKSUM`.
- EDC/ECC and performance monitoring: `SDMA4_EDC_CONFIG`, `SDMA4_EDC_COUNTER`, `SDMA4_EDC_COUNTER_CLEAR`, `SDMA4_PERFMON_CNTL`, `SDMA4_PERFCOUNTER0_RESULT`, `SDMA4_PERFCOUNTER1_RESULT`, `SDMA4_PERFCOUNTER_TAG_DELAY_RANGE`, `SDMA4_F32_COUNTER`.
- Atomic operation control: `SDMA4_ATOMIC_CNTL`, `SDMA4_ATOMIC_PREOP_LO`, `SDMA4_ATOMIC_PREOP_HI`.

The UTCL1-related API surface defines masks for translation/cache behavior and fault/XNACK state:

- `SDMA4_UTCL1_CNTL`, `SDMA4_UTCL1_WATERMK`, `SDMA4_UTCL1_RD_STATUS`, `SDMA4_UTCL1_WR_STATUS`.
- Invalidation registers `SDMA4_UTCL1_INV0`, `SDMA4_UTCL1_INV1`, `SDMA4_UTCL1_INV2`.
- Read/write XNACK address/vector reporting through `SDMA4_UTCL1_RD_XNACK0`, `SDMA4_UTCL1_RD_XNACK1`, `SDMA4_UTCL1_WR_XNACK0`, `SDMA4_UTCL1_WR_XNACK1`.
- Timeout and page status registers `SDMA4_UTCL1_TIMEOUT` and `SDMA4_UTCL1_PAGE`.

The second major API family is queue-context state. The chunk contains full macro sets for the `GFX` and `PAGE` queue contexts, plus repeated RLC context families `RLC0` through most of `RLC5`:

- Ring buffer control/base/pointers: `*_RB_CNTL`, `*_RB_BASE`, `*_RB_BASE_HI`, `*_RB_RPTR`, `*_RB_RPTR_HI`, `*_RB_WPTR`, `*_RB_WPTR_HI`, `*_RB_WPTR_POLL_CNTL`, `*_RB_RPTR_ADDR_HI`, `*_RB_RPTR_ADDR_LO`.
- Indirect buffer state: `*_IB_CNTL`, `*_IB_RPTR`, `*_IB_OFFSET`, `*_IB_BASE_LO`, `*_IB_BASE_HI`, `*_IB_SIZE`, `*_IB_SUB_REMAIN`.
- Scheduling/context state: `*_SKIP_CNTL`, `*_CONTEXT_STATUS`, `*_PREEMPT`, `*_MINOR_PTR_UPDATE`.
- Doorbell/watermark/state reporting: `*_DOORBELL`, `*_STATUS`, `*_DOORBELL_LOG`, `*_WATERMARK`, `*_DOORBELL_OFFSET`.
- Context save area and polling addresses: `*_CSA_ADDR_LO`, `*_CSA_ADDR_HI`, `*_RB_WPTR_POLL_ADDR_HI`, `*_RB_WPTR_POLL_ADDR_LO`.
- AQL and mid-command state: `*_RB_AQL_CNTL`, `*_MIDCMD_DATA0` through `*_MIDCMD_DATA8`, and `*_MIDCMD_CNTL`.

For `GFX`, `PAGE`, and RLC0-RLC4, the queue-context families are complete within this chunk, including their `MIDCMD_CNTL` field masks. For RLC5, the chunk includes `RLC5_RB_CNTL` through `RLC5_MIDCMD_DATA8`, then ends at the `//SDMA4_RLC5_MIDCMD_CNTL` marker without the field macros for that final register.

## Control Flow

There is no runtime control flow. The only preprocessor control flow is the include guard:

- `#ifndef _sdma4_4_2_2_SH_MASK_HEADER`
- `#define _sdma4_4_2_2_SH_MASK_HEADER`

The closing `#endif` is outside this chunk because the full source file continues past line 2570. Include behavior therefore depends on later chunks preserving the guard close.

Consumers use the macros at compile time to construct or extract register fields. Typical downstream control flow is external to this header: call sites read a register, mask and shift fields, or compose a register value by shifting user-chosen field values and applying masks. This header does not enforce value ranges or sequencing.

## State Model

No state is allocated in this chunk. The state represented by the macro names is hardware state in the SDMA engine:

- Microcode address/data and checksum state.
- VM context address/control state and VF/PF virtualization state.
- Public engine control, power, clock, freeze, context-switch, interrupt, and diagnostic state.
- UTCL1 translation, invalidation, fault, XNACK, and waterline state.
- Per-queue ring, indirect-buffer, doorbell, context status, AQL, preemption, and mid-command snapshot state for GFX, PAGE, and RLC queues.

Queue contexts share a repeated layout. `GFX`, `PAGE`, and each `RLCn` family have equivalent bit meanings for ring enable/size, pointer writeback, write-pointer polling, context status, doorbells, IB controls, AQL, and mid-command data/control. This repetition is a useful invariant for consumers that generate per-queue handling, but the macros remain distinct names rather than parametrized definitions.

## Dependencies and Integration Points

This header depends only on the C preprocessor. It does not include other headers in this chunk and has no type dependencies.

Practical integration dependencies are external:

- Register address headers in the same AMDGPU ASIC register tree provide offsets/addresses for the `SDMA4_*` register names; this file only provides bit shifts and masks.
- AMDGPU driver helpers commonly combine `*_MASK` and `*_SHIFT` macros with register read/write helpers such as `RREG32`, `WREG32`, or generated `REG_SET_FIELD`-style macros. Those helpers are not present in this chunk.
- Hardware documentation or the generator source is the authority for field semantics. This chunk exposes symbolic names but not descriptions beyond field names.
- Later chunks of the same file are required for the remaining RLC5 field macros, RLC6/RLC7 queue context macros, and the final include-guard close.

## Risks and Edge Cases

- The constants are generated hardware ABI data. A single incorrect mask or shift can silently program the wrong hardware bit, especially in control registers such as `SDMA4_CNTL`, UTCL1 invalidation/XNACK registers, ring buffer controls, and context status fields.
- Many masks use signed `long` suffix constants such as `0x80000000L` and `0xFFFFFFFFL`. This matches the surrounding generated style, but consumers should treat them as bit patterns and avoid signed arithmetic assumptions on platforms where `long` width or signedness conversions matter.
- The repeated queue-context families invite copy/paste mistakes. The visible repetition suggests intentional structural parity across `GFX`, `PAGE`, and `RLC0`-`RLC5`, but downstream code must not substitute one family prefix for another accidentally because each prefix targets a distinct hardware context/register address.
- Reserved fields are exposed as macros in several selector/status registers. Writing reserved bits can be unsafe unless the hardware programming sequence explicitly requires preserving or setting them.
- Some masks represent multi-bit packed fields that must be range-checked before shifting into place. This header does not provide range validation, so invalid values can overflow into neighboring fields if callers do not mask correctly.
- The chunk boundary splits a register section at `SDMA4_RLC5_MIDCMD_CNTL`. Any per-file synthesis must avoid treating RLC5 mid-command control as absent; its field definitions are expected immediately after this chunk.

## Unresolved Cross-Chunk References

- The include guard is opened in this chunk but not closed in the requested range. The closing `#endif` must be verified in a later chunk.
- `//SDMA4_RLC5_MIDCMD_CNTL` appears at line 2570, but its `DATA_VALID`, `COPY_MODE`, `SPLIT_STATE`, and `ALLOW_PREEMPT` shift/mask definitions are outside the range. The equivalent fields are visible for GFX, PAGE, and RLC0-RLC4 and likely continue for RLC5 in the next chunk.
- RLC6 and RLC7 queue-context macro families are not part of this chunk except as future continuation in the same full file; later chunks are needed to confirm whether they match the RLC0-RLC5 pattern.
- The companion register-offset/address file is not in this chunk. Consumers need that file to map these field masks to actual MMIO register numbers.


### chunk_0dbad6a94097_0002 lines 2571-2956

# Chunk Research: chunk_0dbad6a94097_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma4/sdma4_4_2_2_sh_mask.h`
Line range: 2571-2956

## Scope

This chunk is the final section of a generated AMD SDMA4 4.4.2.2 register shift/mask header. It contains preprocessor constants only: no functions, structs, storage, or runtime logic. The chunk starts in the middle of the `SDMA4_RLC5_MIDCMD_CNTL` macro group, defines the complete `SDMA4_RLC6_*` and `SDMA4_RLC7_*` RLC queue/channel field masks, and ends the file with the header guard `#endif`.

The API surface exposed by the chunk is a set of `#define` names following the generated pattern:

- `SDMA4_<REGISTER>__<FIELD>__SHIFT`: bit shift for packing or extracting a hardware register field.
- `SDMA4_<REGISTER>__<FIELD>_MASK`: mask for the same hardware register field.

Consumers pair these field masks with matching MMIO address macros from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma4/sdma4_4_2_2_offset.h`.

## APIs And Macro Surface

The visible source range provides the tail of `SDMA4_RLC5_MIDCMD_CNTL`, specifically `DATA_VALID`, `COPY_MODE`, `SPLIT_STATE`, and `ALLOW_PREEMPT` shift/mask constants.

For `SDMA4_RLC6_*`, the chunk defines field constants for:

- Ring buffer setup and pointers: `RB_CNTL`, `RB_BASE`, `RB_BASE_HI`, `RB_RPTR`, `RB_RPTR_HI`, `RB_WPTR`, `RB_WPTR_HI`, `RB_RPTR_ADDR_HI`, `RB_RPTR_ADDR_LO`, `RB_WPTR_POLL_CNTL`, `RB_WPTR_POLL_ADDR_HI`, and `RB_WPTR_POLL_ADDR_LO`.
- Indirect buffer state: `IB_CNTL`, `IB_RPTR`, `IB_OFFSET`, `IB_BASE_LO`, `IB_BASE_HI`, `IB_SIZE`, and `IB_SUB_REMAIN`.
- Queue/context status and signaling: `SKIP_CNTL`, `CONTEXT_STATUS`, `DOORBELL`, `STATUS`, `DOORBELL_LOG`, `DOORBELL_OFFSET`, `PREEMPT`, and `MINOR_PTR_UPDATE`.
- Context save and diagnostics: `CSA_ADDR_LO`, `CSA_ADDR_HI`, `DUMMY_REG`, `WATERMARK`, and `RB_AQL_CNTL`.
- Mid-command capture/restart state: `MIDCMD_DATA0` through `MIDCMD_DATA8` plus `MIDCMD_CNTL`.

For `SDMA4_RLC7_*`, the chunk repeats the same register families and field layout as `RLC6`, but for the next RLC instance.

Notable field categories include:

- Enable/control bits: `RB_ENABLE`, `IB_ENABLE`, `ENABLE`, `AQL_ENABLE`, `IB_PREEMPT`, `DATA_VALID`, `ALLOW_PREEMPT`.
- Address and offset fields: `ADDR`, `OFFSET`, `SIZE`, `SKIP_COUNT`, `DATA`, and `DUMMY`.
- Endian/swap and polling controls: `RB_SWAP_ENABLE`, `RPTR_WRITEBACK_SWAP_ENABLE`, `SWAP_ENABLE`, `F32_POLL_ENABLE`, `FREQUENCY`, and `IDLE_POLL_COUNT`.
- Context and preemption status bits: `SELECTED`, `IDLE`, `EXPIRED`, `EXCEPTION`, `CTXSW_ABLE`, `CTXSW_READY`, `PREEMPTED`, and `PREEMPT_DISABLE`.
- Doorbell and write-pointer status bits: `CAPTURED`, `BE_ERROR`, `WPTR_UPDATE_FAIL_COUNT`, and `WPTR_UPDATE_PENDING`.

## Control Flow

There is no executable control flow in this chunk. The order is declarative and mirrors the hardware register layout:

1. Finish `SDMA4_RLC5_MIDCMD_CNTL` field definitions that began before this range.
2. Define the complete `SDMA4_RLC6_*` mask/shift table from ring-buffer control through mid-command control.
3. Define the complete `SDMA4_RLC7_*` mask/shift table with the same field structure as `RLC6`.
4. Close the header guard.

Runtime sequencing is external. Driver code or generated access helpers must decide when to program ring buffer base/pointer registers, enable polling/writeback, arm doorbells, inspect status, trigger preemption, or restore mid-command state.

## State Modeled By This Chunk

The macros model hardware register state for two SDMA RLC queues or channels:

- Ring buffer state includes enablement, ring size, VMID, privilege, base address, read pointer, write pointer, pointer writeback address, polling address, and writeback timer settings.
- Indirect buffer state includes enablement, base address, current read pointer, current offset, command VMID, size, remaining sub-IB size, and switch-inside-IB behavior.
- Context scheduling state includes selected/idle/expired flags, exception encoding, context-switch ability/readiness, preempted state, and preempt-disable state.
- Doorbell state includes enable/captured bits, doorbell offset, logged backend errors, and logged data.
- Watermark state controls read and write outstanding limits.
- Context save area state is represented by low/high address fields.
- AQL state includes AQL enablement, packet size, and packet step.
- Mid-command state is represented by nine 32-bit data registers and control flags for data validity, copy mode, split state, and preemption allowance.

## Dependencies

The masks in this chunk depend on matching register address macros in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma4/sdma4_4_2_2_offset.h`. For this range, the companion offset header maps:

- `mmSDMA4_RLC5_MIDCMD_CNTL` at `0x0331`, with base index `1`.
- `mmSDMA4_RLC6_RB_CNTL` through `mmSDMA4_RLC6_MIDCMD_CNTL`, spanning `0x0340` through `0x0389`, with base index `1`.
- `mmSDMA4_RLC7_RB_CNTL` through `mmSDMA4_RLC7_MIDCMD_CNTL`, spanning `0x0398` through `0x03e1`, with base index `1`.

The same symbol names also appear in broader SDMA generated headers, such as `sources/linux/drivers/gpu/drm/amd/include/asic_reg/sdma/sdma_4_4_0_sh_mask.h` and `sdma_4_4_0_offset.h`, but those are a different generated register namespace. Cross-file analysis must keep `sdma4/sdma4_4_2_2_*` separate from `sdma/sdma_4_4_0_*`.

The chunk assumes the usual AMDGPU register access machinery outside this file: callers combine these masks/shifts with `RREG32`, `WREG32`, or generated register helpers. This header does not include those helper definitions.

## Risks And Edge Cases

- The range starts mid-register at `SDMA4_RLC5_MIDCMD_CNTL`; a complete RLC5 mid-command summary requires the preceding chunk for the comment marker and any earlier field definitions in that group.
- The range ends with a bare `#endif` for `_sdma4_4_2_2_SH_MASK_HEADER`. The opening guard and copyright/header comments are outside this chunk.
- Address-like fields have alignment encoded by their masks and shifts. For example, ring read-pointer writeback low addresses and doorbell offsets use low-bit masking; indirect-buffer base low addresses start at bit 5. Callers that pass byte addresses without applying the expected alignment can silently lose low bits.
- Many `*_HI` fields are full 32-bit masks, while `RB_BASE_HI` is limited to `0x00FFFFFFL`. Treating all high-address fields as equivalent may misprogram the effective address.
- `CONTEXT_STATUS__EXCEPTION_MASK` spans bits `0x4` through `0x6`; it is not a single flag. Code must extract and decode the field rather than treat it as boolean if exception reason matters.
- Doorbell and pointer-polling fields describe hardware handshakes. This header does not provide ordering, flushing, or polling rules for `CAPTURED`, `WPTR_UPDATE_PENDING`, `RPTR_WB_IDLE`, or writeback timer behavior.
- `MIDCMD_DATA0..8` are opaque 32-bit payload fields. Their packet-specific interpretation is not recoverable from this chunk.
- `DUMMY_REG` is a full-width scratch/debug-looking register; generated masks do not prove it is safe for arbitrary runtime use.

## Unresolved Cross-Chunk References

- `SDMA4_RLC5_MIDCMD_CNTL` begins before line 2571; this chunk only contains the final field definitions for that register.
- Earlier chunks define `RLC0` through `RLC5` register groups. The strong repetition suggests `RLC6` and `RLC7` should be compared against those earlier groups for generated consistency, but this chunk alone cannot prove all instances are identical.
- The semantic values for multi-bit fields such as `RB_SIZE`, `RPTR_WRITEBACK_TIMER`, `FREQUENCY`, `IDLE_POLL_COUNT`, `CMD_VMID`, `EXCEPTION`, `RD_OUTSTANDING`, `WR_OUTSTANDING`, `AQL_PACKET_SIZE`, `PACKET_STEP`, `COPY_MODE`, and `SPLIT_STATE` are not enumerated here.
- The companion offset header gives MMIO addresses, but no runtime programming order. Setup/teardown sequencing for ring buffers, IB execution, doorbell enablement, polling writeback, AQL mode, context save area, and preemption must be resolved in driver code or hardware documentation.
- Any generated-file provenance and regeneration tooling for `sdma4_4_2_2_sh_mask.h` is outside this chunk.

