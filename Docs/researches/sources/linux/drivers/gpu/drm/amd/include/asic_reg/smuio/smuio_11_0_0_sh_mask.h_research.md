# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_11_0_0_sh_mask.h

## Purpose
This generated AMD SMUIO 11.0.0 register header defines bit shifts and masks for fields inside SMUIO registers. It does not define register addresses; instead, it supplies the field-level constants that driver code combines with the matching offset header for SMUIO MMIO access.

## Important APIs/Data Structures
- Include guard: `_smuio_11_0_0_SH_MASK_HEADER`.
- Field convention: every defined field has a `REGISTER__FIELD__SHIFT` constant and a `REGISTER__FIELD_MASK` constant.
- SMU telemetry and package fields: `SMUSVI0_TEL_PLANE0` exposes current and voltage telemetry fields, while `SMUIO_MCM_CONFIG` exposes die, package, socket, and subtype bits.
- I2C controller fields: `CKSVII2C_IC_*` and `CKSVII2C1_IC_*` define configuration, target address, data command, timing, interrupt, enable, status, abort, setup, component-version, and component-type fields for two CKSVI I2C instances.
- SMUIO control fields: `SMUIO_MP_RESET_INTR`, `SMUIO_SOC_HALT`, `SMUIO_PWRMGT`, and `SMUIO_GFX_MISC_CNTL` cover reset interrupt, watchdog halt behavior, I2C clock gating, and GFXOFF status.
- ROM and SPI fields: `ROM_CNTL`, `PAGE_MIRROR_CNTL`, `ROM_STATUS`, `ROM_INDEX`, `ROM_DATA`, `ROM_START`, `ROM_SW_CNTL`, `ROM_SW_STATUS`, `ROM_SW_COMMAND`, and `ROM_SW_DATA_1` through `ROM_SW_DATA_64`.
- GPIO and pinstrap fields: `SMU_GPIOPAD_*`, `ROM_CC_BIF_PINSTRAP`, `IO_SMUIO_PINSTRAP`, `SMUIO_PCC_*`, `SMUIO_GPIO_INT*_SELECT`, `SMIO_INDEX`, `S0_VID_SMIO_CNTL`, `S1_VID_SMIO_CNTL`, `OPEN_DRAIN_SELECT`, and `SMIO_ENABLE`.
- Power address block fields: `IP_DISCOVERY_VERSION`, gap PWROK registers, golden TSC increment/count/shadow registers, `PWR_VIRT_RESET_REQ`, and scratch registers.

## Control Flow
There is no runtime control flow in this header. The effective access flow is driven by callers: include this header, read or compose a 32-bit register value from an address supplied elsewhere, isolate fields with `MASK`, and align values with `SHIFT`. For write paths, callers are expected to clear the masked field and OR in the shifted replacement value.

## Dependencies
- Requires only the C preprocessor; it does not include other headers.
- Depends conceptually on a matching SMUIO 11.0.0 offset header that names register addresses.
- The constants are hardware ABI data generated from AMD register descriptions, so their consumers must use the correct ASIC-version pairing.

## Integration Points
- Integrated by AMDGPU SMUIO, power-management, ROM, GPIO, and I2C-related code that uses symbolic register fields instead of hard-coded bit literals.
- The `CKSVII2C` and `CKSVII2C1` groups align with repeated I2C register instances, enabling shared driver logic to apply equivalent field semantics to both buses.
- The ROM and GPIO groups match offset headers for MMIO register selection, while this file supplies field extraction and update details.
- The power block fields use the same macro naming scheme as the main SMUIO block, letting low-level register helpers treat both as normal `SHIFT`/`MASK` pairs.

## Risks
- Generated-register drift is the main risk: a wrong mask or shift can silently corrupt hardware programming even though C compilation succeeds.
- The file contains at least one suspiciously named raw interrupt macro, `CKSVII2C_IC__RAW_INTR_STAT__R_TX_EMPTY__SHIFT`, whose double underscore after `IC` does not match the surrounding `CKSVII2C_IC_RAW_INTR_STAT__...` pattern. Consumers using the regular spelling for that shift would not find it here.
- Several commented register headings have no field macros beneath them. That is valid for registers consumed as full words or clear-on-read locations, but it can mislead readers expecting complete field coverage.
- ASIC-version pairing matters: reusing these 11.0.0 masks with a different SMUIO offset map can decode or program the wrong bits.

## Test/Build Signals
- No executable tests are present in this header.
- Basic build coverage comes from compiling AMDGPU code that includes these macros; missing names fail at compile time, but wrong numeric values generally require hardware validation.
- A static consistency check can compare every field name against generated register specifications and verify that masks match their documented shifts and widths.
