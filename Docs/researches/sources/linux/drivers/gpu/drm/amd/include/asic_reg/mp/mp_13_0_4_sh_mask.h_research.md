# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mp/mp_13_0_4_sh_mask.h

## Purpose

This generated AMDGPU register header defines MP 13.0.4 shift and mask macros for management processor register fields. It complements `mp_13_0_4_offset.h`: the offset file locates registers, while this file describes how to pack and extract fields inside those registers.

Most C2PMSG registers are modeled as a single full-width `CONTENT` field. The non-mailbox registers expose smaller fields for interrupt credit, software interrupt identity/validity, interrupt mask/acknowledge state, FPS count, and MP1 external scratch data.

## Important APIs/Data Structures

There are no functions, structs, or enums. The public API is preprocessor macros under `_mp_13_0_4_SH_MASK_HEADER`.

Important macro groups:

- `MP0_SMN_C2PMSG_32__CONTENT__SHIFT` through the MP0 C2PMSG range define shift `0x0`; corresponding `_CONTENT_MASK` macros use `0xFFFFFFFFL`.
- `MP1_SMN_C2PMSG_32__CONTENT__SHIFT` through the MP1 C2PMSG range provide the same full-width mailbox field model.
- `MP1_SMN_IH_CREDIT__CREDIT_VALUE__SHIFT` and `MP1_SMN_IH_CREDIT__CREDIT_VALUE_MASK` define bits 0-1 as credit value; `CLIENT_ID` is shifted by `0x10` and masked by `0x00FF0000L`.
- `MP1_SMN_IH_SW_INT__ID_*` defines an 8-bit interrupt ID, and `MP1_SMN_IH_SW_INT__VALID_*` defines the valid bit at bit 8.
- `MP1_SMN_IH_SW_INT_CTRL__INT_MASK_*` and `MP1_SMN_IH_SW_INT_CTRL__INT_ACK_*` define bit 0 interrupt masking and bit 8 acknowledgement.
- `MP1_SMN_FPS_CNT__COUNT_*` is a full 32-bit count field.
- `MP1_SMN_EXT_SCRATCH0__DATA_*` through `MP1_SMN_EXT_SCRATCH7__DATA_*` define full-width data fields for MP1 scratch registers.

## Control Flow

The header has no executable control flow. It is included by C translation units and contributes macro definitions during preprocessing.

The effective access flow is:

1. Read or write an MP 13.0.4 register selected from `mp_13_0_4_offset.h`.
2. For mailbox, FPS, and scratch registers, use the full-width mask and zero shift to treat the entire register as payload.
3. For interrupt registers, mask and shift the specific field before writing or after reading.

## Dependencies

There are no direct include dependencies. The file relies on the generated AMDGPU register naming convention and should be used with `mp_13_0_4_offset.h` for actual addresses.

The macros also depend on callers using ordinary kernel bit-manipulation discipline: values should be shifted into position and masked to avoid touching adjacent or reserved bits.

## Integration Points

The main integration point is AMDGPU MP/SMU firmware communication. C2PMSG registers are command and payload mailboxes, while the IH and software interrupt registers connect firmware messaging to interrupt delivery. MP1 scratch registers expose firmware-owned or diagnostic state as full-width data words.

Because this file uses the same field macro names as neighboring ASIC headers, higher-level code can often switch register maps by including the correct ASIC-specific header rather than changing field-operation logic.

## Risks

- This header should not be mixed with MP 13.0.5 offsets just because many field names look identical; ASIC-version pairing matters.
- Most registers are defined as full-width payloads, so protocol-level mistakes are invisible to the type system and macro layer.
- Writing interrupt-control registers without applying the defined masks can set reserved bits or accidentally acknowledge/mask interrupts.
- The MP1 mailbox range in the matching offset header stops earlier than the MP0 range; code should not infer valid offsets from the existence of similarly patterned sh/mask names alone.
- Generated repetitive macros make manual review difficult; correctness depends on generation inputs and hardware specifications.

## Test/Build Signals

Compile-time signals are successful inclusion with no macro conflicts and successful builds of AMDGPU code paths that use MP 13.0.4 field names. This header has no direct unit tests.

Runtime signals include successful SMU mailbox command exchange, correctly delivered and acknowledged software interrupts, sensible FPS counter reads, and scratch-register reads/writes on MP 13.0.4 hardware. Register-level failures would usually appear as firmware communication timeouts, missing interrupts, or bad decoded field values.
