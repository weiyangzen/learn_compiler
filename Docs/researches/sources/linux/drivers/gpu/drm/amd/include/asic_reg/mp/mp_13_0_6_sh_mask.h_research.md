# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mp/mp_13_0_6_sh_mask.h

## Purpose

This generated AMDGPU register header defines bit shifts and masks for MP 13.0.6 management-processor registers. It complements `mp_13_0_6_offset.h`: the offset header locates registers, while this header describes how to pack and extract fields from those registers.

## Important APIs/Data Structures

- Header guard: `_mp_13_0_6_SH_MASK_HEADER`.
- Field macros use `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` naming.
- `MP0_SMN_C2PMSG_32` through `MP0_SMN_C2PMSG_103` and `MP1_SMN_C2PMSG_32` through `MP1_SMN_C2PMSG_127` expose a single `CONTENT` field at shift `0x0` with mask `0xFFFFFFFFL`.
- `MP0_SMN_IH_CREDIT` and `MP1_SMN_IH_CREDIT` define `CREDIT_VALUE` at bits `[1:0]` and `CLIENT_ID` at bits `[23:16]`.
- `MP0_SMN_IH_SW_INT` and `MP1_SMN_IH_SW_INT` define an interrupt `ID` in bits `[7:0]` and a `VALID` bit at bit `8`.
- `MP0_SMN_IH_SW_INT_CTRL` and `MP1_SMN_IH_SW_INT_CTRL` define `INT_MASK` at bit `0` and `INT_ACK` at bit `8`.
- MP1-specific fields include `MP1_SMN_FPS_CNT__COUNT`, `MP1_SMN_PUB_CTRL__LX3_RESET`, `MP1_SMN_EXT_SCRATCH*__DATA`, and `MP1_FIRMWARE_FLAGS__INTERRUPTS_ENABLED`.
- The file also defines 64-bit machine-check style masks for `MCMP1_IPIDT0`, `MCMP1_STATUST0`, and `MCMP1_MISC0T0`.

## Control Flow

The header has no executable control flow. Runtime code uses these macros in read-modify-write or field extraction sequences: read a register selected from the offset header, mask and shift the relevant field, then write back or interpret the value. For mailbox registers, the entire 32-bit value is treated as `CONTENT`; for interrupt control and firmware flags, consumers must preserve unrelated bits with masks.

## Dependencies

- Depends conceptually on `mp_13_0_6_offset.h` for register addresses, though this header itself only contains preprocessor definitions.
- Consumers depend on AMDGPU helper macros or local bit operations to apply `_SHIFT` and `_MASK` pairs correctly.
- The `L` suffix on masks means consumers should use integer types wide enough for 32-bit and 64-bit masks, especially for the `MCMP1_*` definitions.
- The address block comments mirror the MP0, MP1, and MP1 public CRU regions from the offset header.

## Integration Points

- SMU mailbox protocol code can write or read full C2PMSG words through the `CONTENT` masks.
- Interrupt handling code can construct software interrupt requests with `ID` and `VALID`, manage credits with `CREDIT_VALUE` and `CLIENT_ID`, and acknowledge or mask interrupts through `INT_ACK` and `INT_MASK`.
- MP1 reset or firmware-control paths can use `MP1_SMN_PUB_CTRL__LX3_RESET`.
- Firmware status consumers can inspect `MP1_FIRMWARE_FLAGS__INTERRUPTS_ENABLED`.
- Diagnostic or error-reporting paths can decode `MCMP1_IPIDT0`, `MCMP1_STATUST0`, and `MCMP1_MISC0T0` fields.

## Risks

- Shift/mask pairs must match the selected ASIC offset header. Mixing MP 13.0.6 masks with another revision's offsets can produce plausible but wrong register operations.
- Full-width `CONTENT` and `DATA` masks make mailbox and scratch writes overwrite all bits; callers must know when whole-register writes are intended.
- The 64-bit `MCMP1_*` masks exceed 32 bits. Truncating them into `u32` or `unsigned long` on an unexpected ABI would lose high status bits.
- Interrupt fields share registers with reserved bits. Write paths that do not preserve reserved bits can alter hardware behavior outside the intended field.

## Test/Build Signals

- Build signal: users of field macros should compile cleanly with the corresponding offset macros and register access helpers.
- Static sanity signal: all C2PMSG `CONTENT` fields should remain shift `0x0` and mask `0xFFFFFFFFL`; deviations would indicate a generated-register change.
- Runtime signal: software interrupts should present the expected ID/valid encoding, and firmware flag reads should show bit `0` as the interrupt-enabled state.
- Failure signal: wrong masks may surface as firmware command failures, unacknowledged interrupts, stuck reset/control bits, or decoded error records with impossible high-bit fields.
