# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mp/mp_11_5_0_sh_mask.h

## Purpose

This header defines bit shifts and masks for MP 11.5.0 management processor registers. It complements `mp_11_5_0_offset.h`: the offset header identifies where a register is, while this file identifies how to interpret or construct the 32-bit value stored in that register.

The file describes MP0 and MP1 SMN message/interrupt registers, MP1 extended scratch and FPS fields, and a separate `mp_SmuMp1Pub_CruDec` public MP1 register block with firmware flags, scratch registers, C2P message registers, interrupt registers, FPS count, and extended scratch fields.

## Important APIs/Data Structures

There are no C functions or data structures. The API is the generated macro set:

- `MP0_SMN_C2PMSG_32__CONTENT__SHIFT` through `MP0_SMN_C2PMSG_103__CONTENT_MASK` expose MP0 C2P message content as full 32-bit fields.
- `MP1_SMN_C2PMSG_32__CONTENT__SHIFT` through `MP1_SMN_C2PMSG_103__CONTENT_MASK` expose MP1 SMN C2P message content as full 32-bit fields.
- `MP0_SMN_IH_CREDIT` and `MP1_SMN_IH_CREDIT` split credit registers into `CREDIT_VALUE` at shift `0` with mask `0x00000003L`, and `CLIENT_ID` at shift `0x10` with mask `0x00FF0000L`.
- `MP0_SMN_IH_SW_INT` and `MP1_SMN_IH_SW_INT` expose `ID` in bits 7:0 and `VALID` in bit 8.
- `MP0_SMN_IH_SW_INT_CTRL` and `MP1_SMN_IH_SW_INT_CTRL` expose `INT_MASK` in bit 0 and `INT_ACK` in bit 8.
- `MP1_SMN_FPS_CNT__COUNT_MASK` and `MP1_SMN_EXT_SCRATCH0..7__DATA_MASK` are full-word MP1 SMN fields.
- `MP1_CRU1_MP1_FIRMWARE_FLAGS` exposes bit 0 `INTERRUPTS_ENABLED` and masks all remaining bits as `RESERVED`.
- `MP1_CRU1_MP1_PUB_SCRATCH0..3`, `MP1_CRU1_MP1_C2PMSG_*`, `MP1_CRU1_MP1_FPS_CNT`, and `MP1_CRU1_MP1_EXT_SCRATCH0..7` expose public CRU block fields, mostly as full 32-bit values.
- `MP1_CRU1_MP1_IH_*` mirrors the interrupt field layout used by the SMN interrupt registers.

## Control Flow

The file has no runtime control flow. Inclusion is protected by `_mp_11_5_0_SH_MASK_HEADER`; after preprocessing, consumers see a flat namespace of field constants.

Typical use is:

1. Read a register using the matching `mm...` offset for MP 11.5.0.
2. Extract a field with `(value & FIELD_MASK) >> FIELD__SHIFT`.
3. Build a field value with `(field << FIELD__SHIFT) & FIELD_MASK`.
4. Write the result back through the register access layer when appropriate.

Most `C2PMSG`, scratch, and FPS count fields are full-width fields with shift `0` and mask `0xFFFFFFFFL`. Interrupt and firmware-flag fields require selective bit manipulation.

## Dependencies

This file depends only on the C preprocessor. It does not include other headers and does not declare symbols that require linking.

Correctness depends on consumers pairing these field constants with MP 11.5.0 register offsets, especially the paired `mp_11_5_0_offset.h` file. The public CRU block macros have a different prefix from the SMN block macros, so they must be paired with the corresponding public-block offsets, not SMN offsets with similar message-register numbers.

## Integration Points

The header integrates with MP 11.5.0 AMD GPU driver paths that need symbolic bitfield definitions:

- Mailbox protocol code can treat `C2PMSG` content fields as full 32-bit command, status, argument, or payload slots.
- Interrupt code can program credit, generate software interrupts, mask interrupts, or acknowledge interrupts through the `IH_*` fields.
- Firmware status and boot/handshake code can inspect `MP1_CRU1_MP1_FIRMWARE_FLAGS__INTERRUPTS_ENABLED`.
- Diagnostic, firmware handoff, or debug paths can read and write public scratch and extended scratch registers.
- Generation-specific register headers can use this file alongside MP 11.5.0 offsets to avoid hard-coded bit numbers in C code.

## Risks

- The file is repetitive and generated-looking; manual maintenance can easily introduce an off-by-one register name, wrong prefix, or mismatched mask.
- There are multiple similarly named message-register families: `MP1_SMN_C2PMSG_*` and `MP1_CRU1_MP1_C2PMSG_*`. Using the right family matters because the underlying address block differs.
- Most fields are full-width, but interrupt and firmware flag fields are not. Treating all macros as full-word fields can clobber unrelated bits.
- Reserved firmware-flag bits are explicitly masked by `MP1_CRU1_MP1_FIRMWARE_FLAGS__RESERVED_MASK`; code should avoid writing arbitrary values into reserved space.
- `0x80000000L`-style bit-31 values are not prominent in this file, but all `L`-suffixed masks should still be handled as register-width values to avoid signedness surprises in generic helpers.
- This header does not define mailbox command semantics, ordering, timeout behavior, or locking; it only defines bit positions.

## Test/Build Signals

Validation signals include:

- Clean compilation of translation units that include the MP 11.5.0 register headers, with no macro redefinition or undefined-field errors.
- Static consistency checks against the offset header for register name coverage, especially `MP0_SMN_C2PMSG_32..103`, `MP1_SMN_C2PMSG_32..103`, and the `IH_*` families.
- Hardware or simulator tests that exercise mailbox transactions and interrupt mask/ack paths are needed to validate practical behavior.
- No runtime test was run for this research item; this is a pure preprocessor field-definition header.
