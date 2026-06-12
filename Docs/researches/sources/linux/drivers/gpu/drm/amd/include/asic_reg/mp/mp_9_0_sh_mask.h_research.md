# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/mp/mp_9_0_sh_mask.h

## Purpose

This generated AMDGPU register header defines field shifts and masks for MP 9.0 management-processor registers. It is the bit-field companion to `mp_9_0_offset.h`, although it also contains fields for related public MP0/MP1 registers that are not all present in the offset header.

The file lets driver code extract and compose register fields using generated names rather than hand-written bit constants.

## Important APIs/Data Structures

- Include guard: `_mp_9_0_SH_MASK_HEADER`.
- Field macros follow `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- MP0 SMN fields:
  - `MP0_SMN_C2PMSG_32` through `MP0_SMN_C2PMSG_103` expose full-width `CONTENT`.
  - `MP0_SMN_ACTIVE_FCN_ID` exposes `VFID` at bits `3:0` and `VF` at bit `31`.
  - `MP0_SMN_IH_CREDIT` exposes `CREDIT_VALUE` at bits `1:0` and `CLIENT_ID` at bits `23:16`.
  - `MP0_SMN_IH_SW_INT` exposes `VALID` at bit `0` and `ID` at bits `8:1`.
  - `MP0_SMN_IH_SW_INT_CTRL` exposes `SW_TRIG_MASK` at bit `0` and `SW_INT_ACK` at bit `8`.
- MP1 SMN fields:
  - MP1 response registers (`ACP2MP_RESP`, `DC2MP_RESP`, `UVD2MP_RESP`, `VCE2MP_RESP`, and `RLC2MP_RESP`) expose full-width `CONTENT`.
  - `MP1_SMN_C2PMSG_32` through `MP1_SMN_C2PMSG_103` expose full-width `CONTENT`.
  - `MP1_SMN_ACTIVE_FCN_ID`, `MP1_SMN_IH_CREDIT`, `MP1_SMN_IH_SW_INT`, `MP1_SMN_IH_SW_INT_CTRL`, `MP1_SMN_FPS_CNT`, and `MP1_SMN_EXT_SCRATCH0..8` provide function, interrupt, counter, and scratch fields.
- Public MP0/MP1 fields include:
  - `MP0_SOC_INFO` fields for die ID and package type.
  - `MP0_FW_INTF__SS_SECURE`.
  - Public `MP0_C2PMSG_0..103`, `MP1_C2PMSG_0..103`, public scratch fields, firmware flags, interrupt-status/enables, and P2C/P2S/S2P message fields.
  - Clock/power fields such as `CGTT_DRM_CLK_CTRL0` and `DRM_LIGHT_SLEEP_CTRL`.
  - `MP1_SMN_PUB_CTRL__RESET` and `MP1_PUB_CTRL__RESET`.

## Control Flow

There is no executable control flow. The file contributes constants to expressions in downstream C code. A typical runtime path reads an MP register, masks with a generated `_MASK`, shifts by the corresponding `__SHIFT`, and then decides how to proceed in the caller's firmware, interrupt, or power-management logic.

The file is organized by address blocks and related register groups: MP0 SMN, MP1 SMN, MP0 public CRU, and MP1 public CRU fields.

## Dependencies

This header has no includes and only requires the C preprocessor. It is normally paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mp/mp_9_0_offset.h` for offset constants. Some public fields in this file correspond to related register definitions outside the provided offset header or to aliases in broader generated register sets; consumers must include the correct offset source for those fields.

## Integration Points

The main integration surface is firmware mailbox communication. `C2PMSG`, `P2CMSG`, `P2SMSG`, and response fields are the data channels between host software and MP firmware agents. Interrupt integration uses `IH_CREDIT`, `IH_SW_INT`, `IH_SW_INT_CTRL`, `P2CMSG_INTEN`, `P2CMSG_INTSTS`, and `P2SMSG_INTSTS`. Virtualization-aware code can use `ACTIVE_FCN_ID` fields. Power-management or clock-gating code can use `CGTT_DRM_CLK_CTRL0` and `DRM_LIGHT_SLEEP_CTRL` fields. Security/status code can inspect `MP0_FW_INTF__SS_SECURE` and firmware flags.

The file bridges two naming scopes: `MP*_SMN_*` fields for SMN offsets and `MP*_*` fields for public block registers. Callers must match the field namespace to the offset namespace they are using.

## Risks

- MP0 and MP1 software-interrupt bit layouts differ between some SMN and public forms. For example, `MP0_SMN_IH_SW_INT` uses `VALID` at bit `0` and `ID` starting at bit `1`, while public `MP0_IH_SW_INT` uses `ID` at bits `7:0` and `VALID` at bit `8`.
- The header contains many full-width `CONTENT` fields with identical masks. A typo in the register prefix may still compile if another full-width field exists, but it can drive the wrong mailbox.
- Public fields may not have offsets in the paired `mp_9_0_offset.h`; integration code must not assume every field macro in this file has a local `mm...` offset macro.
- Reserved fields and control bits are not protected by types or helper functions. Read-modify-write paths must preserve reserved bits and honor hardware side effects.

## Test/Build Signals

- Build signal: consumers should compile with all referenced MP 9.0 `__SHIFT` and `_MASK` macros defined.
- Static signal: field usage should pair `MP*_SMN_*` masks with SMN offsets and public `MP*_*` masks with public offsets.
- Runtime signal: mailbox data should round-trip as full 32-bit content where expected, while interrupt ID/valid fields should be encoded according to the exact SMN or public layout.
- Power/clock signal: changes using `CGTT_DRM_CLK_CTRL0` or `DRM_LIGHT_SLEEP_CTRL` fields should not regress clock gating, light sleep, or firmware responsiveness.
