# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mp/mp_11_0_8_sh_mask.h

## Purpose

This header defines bitfield shifts and masks for MP 11.0.8 SMN registers. It is the field-layout companion to `mp_11_0_8_offset.h`, allowing AMDGPU code to pack and decode mailbox payloads, interrupt fields, counters, and scratch-register data for this ASIC variant.

## Important APIs/Data Structures

- Header guard: `_mp_11_0_8_SH_MASK_HEADER`.
- Field masks use `<REGISTER>__<FIELD>_MASK`; field shifts use `<REGISTER>__<FIELD>__SHIFT`.
- MP0 and MP1 `SMN_C2PMSG_32..103` expose a single full-width `CONTENT` field with mask `0xFFFFFFFFL` and shift `0x0`.
- `MP0_SMN_IH_CREDIT` and `MP1_SMN_IH_CREDIT` expose:
  - `CREDIT_VALUE`: shift `0x0`, mask `0x00000003L`.
  - `CLIENT_ID`: shift `0x10`, mask `0x00FF0000L`.
- `MP0_SMN_IH_SW_INT` and `MP1_SMN_IH_SW_INT` expose:
  - `ID`: shift `0x0`, mask `0x000000FFL`.
  - `VALID`: shift `0x8`, mask `0x00000100L`.
- `MP0_SMN_IH_SW_INT_CTRL` and `MP1_SMN_IH_SW_INT_CTRL` expose:
  - `INT_MASK`: shift `0x0`, mask `0x00000001L`.
  - `INT_ACK`: shift `0x8`, mask `0x00000100L`.
- `MP1_SMN_FPS_CNT__COUNT` is a full 32-bit field.
- `MP1_SMN_EXT_SCRATCH0..7__DATA` are full 32-bit fields.

There are no functions or structs. The macro list is the field schema used by register helpers and hand-written bit manipulation.

## Control Flow

There is no runtime control flow in this file. Consumers use these constants in read/modify/write sequences and in register decoding paths. The order of definitions is not a hardware ordering requirement.

## Dependencies

The file has no direct includes. It depends on matching register names from `mp_11_0_8_offset.h` and on AMDGPU bitfield helper conventions. It also depends on callers choosing the MP 11.0.8 variant rather than a similar MP 10.0 or MP 11.0 header with subtly different fields.

## Integration Points

This header integrates with firmware mailbox protocols through the full-width `C2PMSG` content fields. It integrates with interrupt logic through `IH_CREDIT`, `IH_SW_INT`, and `IH_SW_INT_CTRL`. It integrates with firmware or diagnostics through `FPS_CNT` and MP1 external scratch registers.

The interrupt field layout matches the public-style layout seen in the MP 10.0 shift/mask header, where `ID` occupies bits 0..7 and `VALID` sits at bit 8. That differs from the MP 10.0 SMN interrupt layout, so ASIC-specific field selection is important.

## Risks

- Using MP 10.0 SMN `IH_SW_INT` masks with MP 11.0.8 registers would place `VALID` and `ID` bits incorrectly.
- The full-width `CONTENT` and `DATA` fields provide no local validation; mailbox and scratch semantics must be enforced by the surrounding driver/firmware protocol.
- Macro ordering is generated and not numerically sorted for all C2PMSG entries, so consumers should rely on names rather than textual order.
- Because there are no default values in this file, reset assumptions must come from other generated metadata or hardware documentation.

## Test/Build Signals

Build signals are successful preprocessing and compilation of MP 11.0.8 AMDGPU code using the field symbols. Runtime signals include correct interrupt ID/valid decoding, correct software interrupt acknowledgement behavior, successful mailbox command exchange, expected `FPS_CNT` values, and valid scratch-register communication.
