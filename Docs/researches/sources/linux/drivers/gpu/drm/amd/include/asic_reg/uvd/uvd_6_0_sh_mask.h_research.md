# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/uvd/uvd_6_0_sh_mask.h

## Purpose

`uvd_6_0_sh_mask.h` is the UVD 6.0 companion field header for register addresses in `uvd_6_0_d.h`. It defines the bit masks and shifts used to encode or decode fields in UVD 6.0 hardware registers.

The file contains 1,007 `#define` entries: 503 mask definitions, 503 shift definitions, and the include guard. It covers the same broad register families as the UVD 5.0 field header, with UVD 6.0-specific coverage such as `UVD_POWER_STATUS_U`.

## Important APIs/Data Structures

The header exports preprocessor constants only:

- `REGISTER__FIELD_MASK` marks the bits occupied by a field.
- `REGISTER__FIELD__SHIFT` gives the field's low-bit position.

Important register-field families include:

- command and synchronization fields: `UVD_SEMA_ADDR_LOW`, `UVD_SEMA_ADDR_HIGH`, `UVD_SEMA_CMD`, `UVD_SEMA_CNTL`, and timeout-control registers;
- host/firmware communication fields: `UVD_GPCOM_VCPU_CMD`, `UVD_GPCOM_VCPU_DATA0`, `UVD_GPCOM_VCPU_DATA1`, and `UVD_ENGINE_CNTL`;
- memory and address layout fields: `UVD_UDEC_ADDR_CONFIG`, `UVD_UDEC_DB_ADDR_CONFIG`, `UVD_UDEC_DBW_ADDR_CONFIG`, `UVD_MIF_*_ADDR_CONFIG`, `UVD_JPEG_ADDR_CONFIG`, and LMI BAR/VMID/address-extension registers;
- clock/power/reset fields: `UVD_CGC_GATE`, `UVD_CGC_STATUS`, `UVD_CGC_CTRL`, `UVD_CGC_UDEC_STATUS`, `UVD_CGC_MEM_CTRL`, `UVD_SUVD_CGC_*`, `UVD_PGFSM_*`, `UVD_POWER_STATUS`, `UVD_POWER_STATUS_U`, `UVD_VCPU_CNTL`, and `UVD_SOFT_RESET`;
- ring-buffer and status fields: `UVD_RBC_RB_CNTL`, `UVD_RBC_IB_SIZE`, `UVD_RBC_RB_RPTR`, `UVD_RBC_RB_WPTR`, `UVD_STATUS`, `UVD_CONTEXT_ID`, and related LMI/RBC VMID fields.

There are no structs or functions; the macros are consumed by register access helper code.

## Control Flow

This file has no runtime control flow. The only control structure is the include guard `UVD_6_0_SH_MASK_H`.

The typical programming flow in consumers is:

1. Choose a UVD 6.0 register address from `uvd_6_0_d.h`.
2. Choose one or more field masks and shifts from this file.
3. Optionally choose encoded values from `uvd_6_0_enum.h`.
4. Construct the register value through mask/shift operations.
5. Write or read the register through AMDGPU MMIO or indexed-register helpers.

## Dependencies

This header has no direct includes. It depends semantically on the UVD 6.0 register layout and on correct pairing with `uvd_6_0_d.h` addresses. Enum values from `uvd_6_0_enum.h` are often the natural inputs to fields described here.

Several fields describe paired 64-bit addresses split into low and high 32-bit registers, so callers must coordinate both halves. Address tiling fields also depend on the same enum encodings used by memory layout code.

## Integration Points

The file integrates with UVD 6.0 initialization, decode submission, and power-management code:

- firmware boot and control paths use VCPU, cache, GP command, and soft-reset fields;
- ring-buffer setup uses RBC/RB control, pointer, VMID, and address fields;
- memory layout and decode-surface setup use UDEC, MIF, JPEG, LMI, and swap-control fields;
- power and clock management use CGC, SUVD, PGFSM, power status, and memory power-control fields;
- interrupt and status handling use master interrupt enable, context ID, status, and semaphore timeout fields.

This header is most useful when included together with the UVD 6.0 address and enum headers for a complete address-field-value contract.

## Risks

Wrong masks and shifts can compile cleanly but corrupt hardware state. Risks include writing a field at the wrong bit position, failing to clear stale bits before insertion, using UVD 5.0 or UVD 7.0 field definitions with UVD 6.0 addresses, or pairing a mask with an enum value from the wrong generation.

Because many registers control power gating, reset, clock gating, VMIDs, and BAR addresses, field mistakes may present as hangs, memory faults, firmware boot failures, missed interrupts, or intermittent decode corruption.

Manual edits are especially risky because the file is dense and generated-style. Any change should be checked against the canonical ASIC register description and exercised on matching hardware.

## Test/Build Signals

Build validation comes from compiling AMDGPU with UVD 6.0 support and confirming consumers can resolve all `UVD_*__*_MASK` and `UVD_*__*__SHIFT` macros. Static review can also check that each field has a mask/shift pair.

Runtime validation includes successful UVD firmware bring-up, correct ring-buffer read/write pointer behavior, working video decode, valid VMID and LMI address handling, correct clock-gating and power-gating transitions, and clean reset/recovery paths.
