# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mp/mp_13_0_8_sh_mask.h

## Purpose

This generated AMDGPU register header defines field shifts and masks for MP 13.0.8 management-processor registers. It is paired with `mp_13_0_8_offset.h` so driver code can locate a register and then pack, update, or decode its fields.

## Important APIs/Data Structures

- Header guard: `_mp_13_0_8_SH_MASK_HEADER`.
- Field macros use the generated convention `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- MP0 C2PMSG 32-103 and MP1 C2PMSG 32-127 each define a full-width `CONTENT` field with shift `0x0` and mask `0xFFFFFFFFL`.
- MP0 and MP1 interrupt helper registers define identical fields: `IH_CREDIT` has `CREDIT_VALUE` and `CLIENT_ID`, `IH_SW_INT` has `ID` and `VALID`, and `IH_SW_INT_CTRL` has `INT_MASK` and `INT_ACK`.
- MP1-only fields include `MP1_SMN_FPS_CNT__COUNT` and `MP1_SMN_EXT_SCRATCH0` through `MP1_SMN_EXT_SCRATCH7` `DATA` fields.
- `MP1_FIRMWARE_FLAGS` defines `INTERRUPTS_ENABLED` at bit `0` and `RESERVED` for the remaining high bits.

## Control Flow

The header has no functions or executable statements. It participates in control flow indirectly when driver code performs register field operations: select an offset macro, read or prepare a value, clear bits with the `_MASK`, shift the new field value by `_SHIFT`, and write or compare the result. The mailbox registers use whole-register fields, while interrupt and firmware flag registers require bit-level updates.

## Dependencies

- Depends conceptually on `mp_13_0_8_offset.h` for register addresses.
- Requires only the C preprocessor; all behavior comes from consuming code and register helpers.
- The masks are AMD hardware ABI values and must stay synchronized with the MP 13.0.8 register database.
- Consumers should use 32-bit-capable integer types for most fields; all masks in this file are 32-bit-sized with an `L` suffix.

## Integration Points

- Mailbox command code can use the `CONTENT` masks for raw 32-bit command and data payloads.
- Interrupt code can encode a software interrupt ID, set the valid bit, track credits, mask interrupts, or acknowledge them.
- Firmware monitoring code can read `FPS_CNT` as a full 32-bit count and scratch registers as full 32-bit data words.
- Firmware status checks can use `MP1_FIRMWARE_FLAGS__INTERRUPTS_ENABLED_MASK` to test whether firmware-side interrupts are enabled.

## Risks

- The MP 13.0.8 scratch coverage is narrow, only scratch registers 0-7. Code ported from MP 13.0.6 could reference masks that do not exist here.
- Whole-register `CONTENT` and `DATA` masks make it easy to overwrite all bits when a narrower protocol field was intended by higher-level firmware code.
- Reserved firmware flag bits are explicitly represented as a mask; write paths should preserve them unless the hardware specification says otherwise.
- Matching this mask header with the wrong offset header can still compile if macro names overlap, but field interpretation can be wrong for the selected ASIC.

## Test/Build Signals

- Build signal: C code using MP 13.0.8 field names should compile without missing macro definitions.
- Static signal: C2PMSG content masks should be full-width, and interrupt field masks should match `ID=0x000000FFL`, `VALID=0x00000100L`, `INT_MASK=0x00000001L`, and `INT_ACK=0x00000100L`.
- Runtime signal: software interrupts should be acknowledged when `INT_ACK` is written according to the mask, and firmware flag bit `0` should track interrupt enablement.
- Failure signal: misapplied masks commonly show up as stuck firmware interrupts, incorrect mailbox payloads, or misleading scratch/FPS diagnostic values.
