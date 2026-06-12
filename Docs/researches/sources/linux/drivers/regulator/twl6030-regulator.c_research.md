# Research: sources/linux/drivers/regulator/twl6030-regulator.c

## Purpose
This file contains regulator support for TWL6030 and TWL6032-family PMICs, split from the older TWL4030 regulator driver. It supports TWL6030 LDO/fixed/core-SMPS descriptors and TWL6032 adjustable LDO/SMPS variants with offset and extended voltage modes.

## Important APIs and Data Structures
- `struct twlreg_info` stores PM receiver register base, resource ID, flags, descriptor, feature bits, and board data.
- Flags include `SMPS_OFFSET_EN`, `SMPS_EXTENDED_EN`, and `TWL_6030_WARM_RESET`.
- `twl6030ldo_ops`, `twl6030fixed_ops`, `twl6030coresmps_ops`, and `twlsmps_ops` separate LDO, fixed, placeholder core SMPS, and TWL6032 SMPS behavior.
- `twl6030ldo_linear_range` models the shared LDO selector range.
- Macro-generated `TWL6030_INFO_*`, `TWL6032_INFO_*`, `TWLFIXED_INFO_*`, and `TWLSMPS_INFO_*` templates feed `twl_of_match[]`.

## Control Flow
Enable and disable write `VREG_STATE`, encoding group bits and TWL6030 state values. TWL6032 subclass handling differs from TWL6030 by reading state directly rather than through application state bits. Status and mode operations decode the same state register into regulator status or write ON/SLEEP states.

LDO voltage set optionally ORs the warm-reset retention bit before writing `VREG_VOLTAGE`. TWL6032 SMPS voltage listing and mapping choose one of four formula families based on EPROM offset and multiplier bits. Probe reads those EPROM bits for SMPS3, SMPS4, and VIO, applies `ti,retain-on-reset`, tightens constraints, and registers the selected descriptor.

## Dependencies
- TWL MFD I2C accessors and class/subclass helpers.
- Device tree compatibles for TWL6030, TWL6032, fixed rails, and SMPS rails.
- Regulator OF parsing and core registration.
- EPROM registers `TWL6030_SMPS_OFFSET` and `TWL6030_SMPS_MULT` for TWL6032 voltage formulas.

## Integration Points
- Platform driver name and alias are `twl6030_reg`.
- The driver binds one platform device per regulator-compatible node.
- `ti,retain-on-reset` integrates DT power-retention policy into the voltage selector write path.
- SMPS offset/multiplier state connects factory-programmed PMIC configuration to regulator voltage translation.

## Risks
- `twl_get_smps_offset()` and `twl_get_smps_mult()` ignore I2C read errors and return the local variable, so EPROM read failures could produce bad flags.
- Core SMPS operations return `-ENODEV`, leaving some TWL6030 SMPS descriptors intentionally nonfunctional.
- SMPS mapping has several non-linear selectors; incorrect boundary handling can reject valid voltages or choose unexpected rails.
- Group/state handling differs between TWL6030 and TWL6032, making subclass detection critical.

## Test and Build Signals
- Build requires TWL MFD support and regulator OF support.
- Probe tests should cover TWL6030 LDOs, TWL6032 LDOs, fixed rails, and TWL6032 SMPS rails.
- Voltage tests should validate all four SMPS offset/extended combinations.
- Suspend/reset tests should verify `ti,retain-on-reset` preserves the intended selector bit behavior.
