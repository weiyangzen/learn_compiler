# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mp/mp_13_0_5_sh_mask.h

## Purpose

This generated AMDGPU register header defines shift and mask macros for MP 13.0.5 management processor registers. It is the field-layout companion to `mp_13_0_5_offset.h`, covering MP0/MP1 mailboxes, interrupt-control registers, frame count, scratch registers, and MP1 firmware flags.

Most mailbox and scratch registers use a full 32-bit field, while interrupt and firmware flag registers expose smaller named bit fields. The file lets driver code avoid hard-coded bit positions when composing register values.

## Important APIs/Data Structures

There are no functions, structs, or enums. The API surface is macro definitions under `_mp_13_0_5_SH_MASK_HEADER`.

Important macro groups:

- `MP0_SMN_C2PMSG_*__CONTENT__SHIFT` and `MP0_SMN_C2PMSG_*__CONTENT_MASK` define full-width MP0 mailbox payload fields.
- `MP1_SMN_C2PMSG_*__CONTENT__SHIFT` and `MP1_SMN_C2PMSG_*__CONTENT_MASK` define full-width MP1 mailbox payload fields.
- `MP1_SMN_IH_CREDIT__CREDIT_VALUE_*` covers bits 0-1, and `MP1_SMN_IH_CREDIT__CLIENT_ID_*` covers bits 16-23.
- `MP1_SMN_IH_SW_INT__ID_*` defines the low 8-bit software interrupt ID; `MP1_SMN_IH_SW_INT__VALID_*` defines bit 8.
- `MP1_SMN_IH_SW_INT_CTRL__INT_MASK_*` defines bit 0 and `MP1_SMN_IH_SW_INT_CTRL__INT_ACK_*` defines bit 8.
- `MP1_SMN_FPS_CNT__COUNT_*` defines a full-width frame/count field.
- `MP1_SMN_EXT_SCRATCH0__DATA_*` through `MP1_SMN_EXT_SCRATCH8__DATA_*`, and `MP1_SMN_EXT_SCRATCH10__DATA_*` through `MP1_SMN_EXT_SCRATCH31__DATA_*`, define full-width scratch-register data fields. `EXT_SCRATCH9` is not defined.
- `MP1_FIRMWARE_FLAGS__INTERRUPTS_ENABLED_*` defines bit 0, while `MP1_FIRMWARE_FLAGS__RESERVED_*` covers the remaining bits with mask `0xFFFFFFFEL`.

## Control Flow

This file has no executable control flow. It contributes constants at preprocessing time.

The practical flow for consumers is:

1. Select a register offset from `mp_13_0_5_offset.h`.
2. Use this header's shift and mask macros to isolate, set, or test the target field.
3. Read or write the register through the AMDGPU MP/SMU register-access path.

For full-width registers, the shift is zero and the mask is `0xFFFFFFFFL`; for interrupt and firmware flag registers, callers must apply specific masks to avoid touching unrelated bits.

## Dependencies

The header has no direct includes and no local type dependencies. It depends on callers pairing it with MP 13.0.5 offsets and using AMDGPU's generated-register macro conventions.

Field values should be composed with standard kernel integer widths and bit operations. The macros do not validate that supplied values fit into the named field before shifting.

## Integration Points

The C2PMSG macros integrate with SMU firmware command and response mailboxes. The interrupt-credit and software-interrupt macros integrate with the MP interrupt path. Scratch and FPS counter macros support firmware status, diagnostics, or telemetry exchange.

`MP1_FIRMWARE_FLAGS__INTERRUPTS_ENABLED_MASK` is a notable public firmware status/control integration point. It pairs with `regMP1_FIRMWARE_FLAGS` in the offset header and identifies whether firmware interrupts are enabled without requiring callers to hard-code bit 0.

## Risks

- Pairing this sh/mask header with an offset header for another ASIC version can compile but produce invalid register accesses or field assumptions.
- The absence of `MP1_SMN_EXT_SCRATCH9__DATA_*` means sequential scratch handling must account for a hole in the generated map.
- Full-width `CONTENT` and `DATA` masks do not encode firmware protocol semantics; invalid mailbox payloads remain possible.
- The `RESERVED` firmware-flags mask documents reserved bits but does not prevent writes to them. Callers should preserve reserved bits unless the hardware specification says otherwise.
- Interrupt fields are narrow and adjacent to reserved space; unmasked writes can acknowledge, mask, or signal interrupts unintentionally.

## Test/Build Signals

Compile-time validation comes from AMDGPU builds that include MP 13.0.5 register definitions and reference the expected field macros. There are no standalone unit tests for these macros.

Runtime validation should exercise firmware mailbox commands, software interrupt generation and acknowledgement, MP1 scratch reads, FPS counter reads, and firmware flag reads on MP 13.0.5 hardware. Failure modes include SMU command timeouts, unexpected interrupt masking, bad firmware-flag interpretation, or missing scratch data.
