# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/xgmi/xgmi_4_0_0_sh_mask.h

## Purpose

`xgmi_4_0_0_sh_mask.h` defines the shift positions and masks for the XGMI 4.0.0 `XGMI0_PCS_GOPX16_PCS_ERROR_STATUS` register. It describes how to interpret a 32-bit PCS error-status value for an XGMI GOPX16 link.

The header is a generated-style register bitfield companion. It does not locate the register; it names the bit layout used after the register is accessed through the matching SMN address header.

## Important APIs/Data Structures

There are no C functions, structs, enums, or state. The public API is the macro set guarded by `_xgmi_4_0_0_SH_MASK_HEADER`.

The macros follow the generated AMD register convention: `XGMI0_PCS_GOPX16_PCS_ERROR_STATUS__<FIELD>__SHIFT` gives the field's low bit, and `XGMI0_PCS_GOPX16_PCS_ERROR_STATUS__<FIELD>_MASK` gives the full 32-bit mask.

Defined fields include link/data errors such as `DataLossErr`, `TrainingErr`, `CRCErr`, and `BERExceededErr`; transaction or buffering errors such as `TxMetaDataErr`, `ReplayBufParityErr`, `DataParityErr`, replay FIFO overflow/underflow, and elastic FIFO overflow; lane/link recovery errors such as `DeskewErr`, startup-limit, flow-control init timeout, recovery timeout, ready-serial timeout/attempt, recovery-attempt, and recovery-relock-attempt errors; and BER maintenance fields `ClearBERAccum` and `BERAccumulator`.

## Control Flow

There is no executable control flow. Consumers include this header, read `XGMI0_PCS_GOPX16_PCS_ERROR_STATUS` through the address macro from `xgmi_4_0_0_smn.h`, then use the masks and shifts to test or extract individual fields.

The register layout places most errors as single-bit flags and the BER accumulator as an 8-bit field in bits 31:24. That shape guides consumer control flow: boolean error checks can use masks directly, while BER reporting should mask and shift.

## Dependencies

The header has no direct includes. It depends conceptually on `xgmi_4_0_0_smn.h` for the matching register address and on AMDGPU SMN/register helpers in consuming code.

The constants use the `L` suffix and assume consumers treat register values as 32-bit quantities. The header does not encode access permissions, reset values, or write-one-to-clear behavior.

## Integration Points

This header integrates with XGMI link monitoring, error reporting, RAS collection, debug logging, and any recovery path that needs to inspect the XGMI0 GOPX16 PCS error-status register.

It is also part of the generated ASIC register-map boundary: handwritten driver code can stay stable against raw bit numbers by using these symbolic field names.

## Risks

Incorrect masks or shifts can cause false link diagnostics or hide conditions such as CRC, deskew, or recovery failures. Since the register contains both status flags and BER-related maintenance fields, careless read-modify-write code could unintentionally clear or alter state.

The XGMI generation is encoded in the filename and macro names. Reusing this XGMI 4.0.0 bit layout for XGMI 6.1.0 would miss newer fields such as flow-control, replay-timeout, sync-header, and command-packet errors.

## Test/Build Signals

Build signals are successful inclusion and macro resolution in XGMI 4.0.0 consumers. There are no local runtime tests in the header.

Higher-value validation includes generated-register comparisons, static checks that each mask matches its shift, and hardware diagnostics where injected or observed XGMI PCS errors decode to the expected field names and BER accumulator values.
