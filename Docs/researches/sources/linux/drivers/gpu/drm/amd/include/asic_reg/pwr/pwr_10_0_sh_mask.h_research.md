# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/pwr/pwr_10_0_sh_mask.h

## Purpose
This generated AMDGPU register-field header defines the bit layout for the PWR 10.0 `PWR_MISC_CNTL_STATUS` register. It lets driver code extract or compose named power-management status fields without hard-coding bit shifts and masks.

## Important APIs/Data Structures
- `PWR_MISC_CNTL_STATUS__PWR_GFX_RLC_CGPG_EN__SHIFT` defines bit 0 as the shift for the `PWR_GFX_RLC_CGPG_EN` field.
- `PWR_MISC_CNTL_STATUS__PWR_GFXOFF_STATUS__SHIFT` defines bit 1 as the starting shift for the `PWR_GFXOFF_STATUS` field.
- `PWR_MISC_CNTL_STATUS__PWR_GFX_RLC_CGPG_EN_MASK` defines the one-bit mask `0x00000001L`.
- `PWR_MISC_CNTL_STATUS__PWR_GFXOFF_STATUS_MASK` defines the two-bit field mask `0x00000006L`.
- The include guard `_pwr_10_0_SH_MASK_HEADER` wraps preprocessor constants only; the header declares no functions or data objects.

## Control Flow
This header has no executable control flow. It affects compile-time expression expansion when callers shift, mask, test, or update fields in a value read from `PWR_MISC_CNTL_STATUS`.

## Dependencies
- The file has no direct includes.
- It is intended to be used with `pwr_10_0_offset.h`, which supplies the `mmPWR_MISC_CNTL_STATUS` register offset and base index.
- Consumers depend on register helper code elsewhere to read the register value before applying these field masks.

## Integration Points
- Power and graphics power-gating code can check `PWR_GFX_RLC_CGPG_EN` to determine whether RLC-controlled GFX clock/power gating is enabled.
- GFXOFF handling can decode `PWR_GFXOFF_STATUS` by applying `PWR_MISC_CNTL_STATUS__PWR_GFXOFF_STATUS_MASK` and shifting by `PWR_MISC_CNTL_STATUS__PWR_GFXOFF_STATUS__SHIFT`.
- The naming convention aligns with the paired offset macro, making the offset header and this field header a generated register description pair.

## Risks
- The `PWR_GFXOFF_STATUS` mask spans bits 1 and 2; consumers must mask before shifting or they may misinterpret neighboring bits.
- Field width is implicit in the mask, so changes to the hardware definition require synchronized updates to both mask and shift constants.
- Any stale generated value can silently produce wrong status decoding while still compiling cleanly.

## Test/Build Signals
- Compile-time signal comes from successful expansion of all field macros in consumers of `PWR_MISC_CNTL_STATUS`.
- Runtime signal comes from decoded GFXOFF and RLC power-gating status values matching hardware state transitions.
- There is no independent test harness for this header; verification is typically through AMDGPU register-access paths and power-management behavior on the matching ASIC generation.
