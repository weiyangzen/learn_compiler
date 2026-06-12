# Research: sources/linux/drivers/regulator/tps6105x-regulator.c

## Purpose
This file implements the regulator child driver for TPS61050/TPS61052 boost converters when the parent MFD configures the chip for voltage-regulator mode. It exposes the boost output as a table-based voltage regulator.

## Important APIs and Data Structures
- `tps6105x_voltages` lists the selectable boost output voltages, including two selectors for 5 V.
- `tps6105x_regulator_ops` delegates enable, disable, status, get/set selector, and list-voltage behavior to regulator regmap helpers.
- `tps6105x_regulator_desc` defines one voltage regulator named `tps6105x-boost`, using `TPS6105X_REG_0` for both voltage selection and enable mode bits.
- Parent `struct tps6105x` and `struct tps6105x_platform_data` provide regmap, I2C client, regulator init data, and operating mode.

## Control Flow
`tps6105x_regulator_probe()` obtains parent platform data, checks whether the chip mode is `TPS6105X_MODE_VOLTAGE`, and returns success without registering anything when another function is selected. In voltage mode it fills `regulator_config` with parent device, init data, driver data, OF node, and regmap, then calls `devm_regulator_register()`.

Runtime operations are entirely descriptor-driven. Enabling writes the voltage-mode value into the mode field, voltage changes update the voltage field, and status reads use the same register/mask metadata.

## Dependencies
- Parent TPS6105x MFD driver must instantiate this platform device and provide `struct tps6105x`.
- Register definitions and mode constants come from `linux/mfd/tps6105x.h`.
- Regulator framework and regmap helpers implement all runtime behavior.

## Integration Points
- Platform driver name and alias are `tps6105x-regulator`.
- OF matching for the child regulator uses the parent node via `config.of_node = pdev->dev.parent->of_node` and descriptor `of_match = "regulator"`.
- The parent MFD owns the actual I2C device and regmap.

## Risks
- Probe returns `0` when not in voltage mode, so absence of a registered regulator is intentional and can be mistaken for a probe failure by board bring-up code.
- The duplicate 5 V table entry may surprise consumers that assume unique selector-to-voltage mappings.
- Enable and voltage selection share one hardware register; descriptor masks must remain non-overlapping with the MFD definitions.

## Test and Build Signals
- Build with TPS6105x MFD and regulator support.
- Probe tests should cover both voltage mode and non-regulator modes.
- Runtime tests should enable the rail and cycle all four voltage selectors.
- Device-tree or platform-data tests should confirm regulator constraints are passed through from the parent configuration.
