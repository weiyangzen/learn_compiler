# Research: sources/linux/sound/hda/codecs/side-codecs/cs35l41_hda_i2c.c

## Purpose

`cs35l41_hda_i2c.c` is the I2C bus binding for the Cirrus Logic CS35L41 HDA side-codec amplifier. It identifies supported ACPI-created I2C instances, creates an I2C regmap, and delegates all codec-specific initialization and teardown to the shared CS35L41 HDA core.

## Important APIs and Data Structures

- `cs35l41_hda_i2c_probe()` maps the physical I2C client into the shared driver by choosing a HID-derived device name and calling `cs35l41_hda_probe()`.
- `cs35l41_hda_i2c_remove()` calls `cs35l41_hda_remove()`.
- `cs35l41_hda_i2c_id[]` exposes the module ID `cs35l41-hda`.
- `cs35l41_acpi_hda_match[]` supports `CLSA0100`, `CLSA0101`, and `CSC3551`.
- `cs35l41_i2c_driver` wires probe/remove, the ACPI match table, ID table, and `cs35l41_hda_pm_ops`.

## Control Flow

On probe, the driver inspects `dev_name(&clt->dev)` instead of relying only on the I2C ID. That handles normal ACPI enumeration and serial-multi-instantiate naming. If the name contains a supported HID, the probe passes the device pointer, selected device name, I2C address, IRQ, `devm_regmap_init_i2c()` result, and the `I2C` bus selector into `cs35l41_hda_probe()`. Unsupported names fail with `-ENODEV`. Removal is a direct handoff to shared cleanup.

## Dependencies

This file depends on Linux I2C, module, and device table APIs plus `cs35l41_hda.h` for the shared probe/remove functions, PM ops, bus enum, and `cs35l41_regmap_i2c`. The actual hardware setup, ACPI parsing, component binding, DSP handling, and ALSA integration are outside this file.

## Integration Points

The driver is registered through `module_i2c_driver()`. It imports namespace `SND_HDA_SCODEC_CS35L41`, so it expects the CS35L41 HDA common implementation to export the referenced symbols. Runtime and system PM are integrated by assigning `&cs35l41_hda_pm_ops` to the driver.

## Risks

The device-name substring matching is intentionally broad, but it makes correct ACPI/serial-multi-instantiate names critical. A new HID or naming form will be rejected until added here. `devm_regmap_init_i2c()` is passed directly to the common probe, so common code must validate any error pointer. Incorrect address or IRQ propagation would affect amplifier index selection and interrupt handling downstream.

## Test and Build Signals

Build signals include successful compilation with I2C support and exported CS35L41 HDA symbols available in `SND_HDA_SCODEC_CS35L41`. Runtime signals include probes only for supported ACPI names, successful regmap creation, common probe success, clean remove, and PM callbacks reaching the shared driver without bus-specific crashes.
