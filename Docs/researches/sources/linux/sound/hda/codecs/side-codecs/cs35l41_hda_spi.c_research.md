# Research: sources/linux/sound/hda/codecs/side-codecs/cs35l41_hda_spi.c

## Purpose

`cs35l41_hda_spi.c` is the SPI bus binding for CS35L41 HDA side-codec amplifiers. It recognizes SPI ACPI instances, builds an SPI regmap, and delegates shared hardware and HDA component setup to the CS35L41 HDA common driver.

## Important APIs and Data Structures

- `cs35l41_hda_spi_probe()` matches the device name against `CSC3551`, passes the chip select, IRQ, SPI regmap, and `SPI` bus selector to `cs35l41_hda_probe()`.
- `cs35l41_hda_spi_remove()` calls `cs35l41_hda_remove()`.
- `cs35l41_hda_spi_id[]` exposes `cs35l41-hda`.
- `cs35l41_acpi_hda_match[]` supports ACPI HID `CSC3551`.
- `cs35l41_spi_driver` registers PM ops, match tables, and probe/remove callbacks.

## Control Flow

Probe uses `dev_name(&spi->dev)` substring matching so the same code works with normal ACPI and serial-multi-instantiate names. Unsupported names return `-ENODEV`. Supported devices call `cs35l41_hda_probe()` with `spi_get_chipselect(spi, 0)` as the bus ID and `devm_regmap_init_spi()` as the register access backend. Removal is delegated directly.

## Dependencies

The file depends on Linux SPI, module, device table APIs, and the shared `cs35l41_hda.h` interface. All codec policy, ACPI parsing, DSP handling, audio hooks, and power management behavior comes from imported CS35L41 HDA common symbols.

## Integration Points

The module registers through `module_spi_driver()` and imports namespace `SND_HDA_SCODEC_CS35L41`. PM integration uses `cs35l41_hda_pm_ops`, so runtime and system suspend behavior is shared with the I2C binding. SPI chip-select values are later consumed by property/index code and common hardware setup.

## Risks

Only `CSC3551` is accepted for SPI, so new HIDs require explicit addition. As with the I2C binding, regmap creation is passed directly to common probe and must be error-checked there. Incorrect chip-select reporting can break amp index selection, especially on boards that use GPIO chip selects or serial-multi-instantiate.

## Test and Build Signals

Build signals include SPI support, exported CS35L41 HDA symbols, and successful module namespace imports. Runtime signals include probe only on `CSC3551` SPI devices, successful SPI regmap setup, valid chip-select-based indexing, clean removal, and shared PM callbacks operating on SPI instances.
