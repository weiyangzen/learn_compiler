# Research: sources/linux/drivers/regulator/lp87565-regulator.c

## Purpose
This platform driver registers buck regulators for TI LP87565-family PMICs. It supports single and multi-phase buck configurations, linear voltage ranges, current-limit selection, and a custom ramp-delay setter with a conservative margin.

## Important APIs/Data Structures
`enum LP87565_regulator_id` includes BUCK0-3 and combined BUCK10, BUCK23, BUCK3210 configurations. `struct lp87565_regulator` embeds a descriptor plus `ctrl2_reg`. `LP87565_REGULATOR()` populates descriptors with enable values, selector masks, voltage ranges, current tables, and CTRL_2 register addresses.

## Control Flow
Probe obtains the parent `struct lp87565`, prepares config with parent OF node and regmap, chooses descriptor index bounds based on `lp87565->dev_type`, and registers the relevant buck descriptors. `lp87565_buck_set_ramp_delay()` maps requested ramp delay to a register code, writes the slew-rate field, and updates constraints to 85 percent of the nominal selected value.

## Dependencies
The driver depends on `linux/mfd/lp87565.h`, platform-device creation by the MFD, regmap, bitfield macros, and generic regulator current-limit helpers.

## Integration Points
OF nodes under `"regulators"` match descriptor names such as `"buck0"` or `"buck3210"`. Parent device type determines whether single or combined buck rails are registered.

## Risks
The ramp setter assumes `rdev->constraints` exists. Combined buck descriptors reuse BUCK0 or BUCK2 vsel/control registers, so consumers must use the descriptor set matching hardware phase configuration. Enable masks include pin-control bits while `enable_val` may intentionally set only a subset.

## Test/Build Signals
Build requires LP87565 MFD definitions. Runtime checks should cover device-type-based descriptor selection, current-limit selector mapping, linear voltage range boundaries, ramp-delay constraint updates, and enable/is-enabled behavior with non-default `enable_val`.
