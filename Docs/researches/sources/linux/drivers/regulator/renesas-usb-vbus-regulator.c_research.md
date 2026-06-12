# Research: sources/linux/drivers/regulator/renesas-usb-vbus-regulator.c

## Purpose
This file implements a small platform regulator driver for the Renesas RZ/G2L USB VBUS output. It exposes a fixed 5 V regulator named `vbus` whose enable bit is controlled through the parent device's regmap.

## Important APIs/Data Structures
- `rzg2l_usb_vbus_reg_ops` uses standard regmap-backed regulator enable, disable, and status helpers.
- `rzg2l_usb_vbus_rdesc` describes one fixed-voltage regulator with `fixed_uV = 5000000`, one voltage, enable register offset `0`, and inverted enable semantics.
- `rzg2l_usb_vbus_regulator_probe()` builds a `regulator_config` from the parent regmap and parent child node `regulator-vbus`.

## Control Flow
Probe retrieves the parent regmap with `dev_get_regmap()`, finds the parent OF child named `regulator-vbus`, and registers the fixed regulator with `devm_regulator_register()`. The OF node reference is released immediately after registration. All runtime operations are delegated to the regulator core's regmap helpers.

## Dependencies
The driver depends on a parent platform/MFD-style device that provides a regmap and an OF child node. It uses `linux/regulator/driver.h`, `linux/regmap.h`, OF helpers, and platform driver registration.

## Integration Points
It binds as the platform driver `rzg2l-usb-vbus-regulator`. Device tree consumers should reference the child `regulator-vbus` node matching the descriptor's `of_match`. The parent must create this child platform device and expose the relevant register map.

## Risks
The enable register is hard-coded as offset `0`, so correctness relies entirely on the parent regmap scope. The `enable_is_inverted` flag means a set bit disables the rail; a mismatched hardware definition would invert VBUS behavior. Missing child nodes fail probe with `-ENODEV`.

## Test/Build Signals
Build coverage comes from compiling this regulator driver with platform, OF, regmap, and regulator core support. Runtime validation should confirm that the parent regmap exists, the `regulator-vbus` node is present, and enable/disable operations toggle the expected hardware bit while reporting 5 V as the only supported voltage.
