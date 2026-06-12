# Research: sources/linux/sound/hda/codecs/side-codecs/cs35l56_hda_i2c.c

## Purpose

`cs35l56_hda_i2c.c` is the I2C transport binding for CS35L54/CS35L56/CS35L57 HDA side-codec amplifiers. It allocates shared CS35L56 HDA state, creates an I2C regmap, invokes common probe, and requests the device IRQ.

## Important APIs and Data Structures

- `cs35l56_hda_i2c_probe()` allocates `struct cs35l56_hda`, initializes `base.dev` and `base.regmap`, calls `cs35l56_hda_common_probe()`, and requests IRQ handling through `cs35l56_irq_request()`.
- `cs35l56_hda_i2c_remove()` calls `cs35l56_hda_remove()`.
- `cs35l56_hda_i2c_id[]` maps module IDs to driver data chip IDs `0x3554`, `0x3556`, and `0x3557`.
- `cs35l56_acpi_hda_match[]` recognizes `CSC3554`, `CSC3556`, and `CSC3557`.
- `cs35l56_hda_i2c_driver` registers I2C callbacks and `cs35l56_hda_pm_ops`.

## Control Flow

Probe retrieves the matched I2C ID, allocates zeroed state with devres, stores the device pointer, optionally enables hibernation support when the wake-hold macro exists, and creates the I2C regmap. It passes the chip type from `id->driver_data` and the I2C address to common probe. After common probe succeeds, it requests the IRQ; if IRQ setup fails, it calls common remove to unwind component/PM/DSP state before returning the error.

## Dependencies

This file depends on Linux I2C, module, regmap, and the CS35L56 HDA/common shared support. It uses `cs35l56_regmap_i2c`, `cs35l56_irq_request()`, and `cs35l56_hda_pm_ops`, so it imports both HDA side-codec and shared CS35L56 namespaces.

## Integration Points

The driver is registered with `module_i2c_driver()`. It feeds common probe with the I2C address used by ACPI index parsing, then separately attaches IRQ handling to the shared base object. PM callbacks are shared with the SPI binding and common driver.

## Risks

The call to `i2c_client_get_device_id()` assumes the device has a matching ID table entry; mismatch between ACPI IDs and I2C IDs could break chip-type selection. IRQ request happens after common probe, so error unwind must remain correct as common probe grows. The I2C address is used for amp index lookup; alias or broadcast addresses are rejected by common ACPI logic.

## Test and Build Signals

Build signals include `cs35l56_regmap_i2c`, common HDA symbols, and IRQ helpers resolving. Runtime signals include successful regmap allocation, correct chip-type driver data for each HID, common probe success, IRQ request success or clean unwind on failure, and suspend/resume callbacks reaching the common PM implementation.
