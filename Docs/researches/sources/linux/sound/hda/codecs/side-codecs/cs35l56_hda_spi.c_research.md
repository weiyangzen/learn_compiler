# Research: sources/linux/sound/hda/codecs/side-codecs/cs35l56_hda_spi.c

## Purpose

`cs35l56_hda_spi.c` is the SPI transport binding for CS35L54/CS35L56/CS35L57 HDA side-codec amplifiers. It performs SPI-specific base configuration, creates the SPI regmap, invokes shared CS35L56 HDA probe, and attaches IRQ handling.

## Important APIs and Data Structures

- `cs35l56_hda_spi_probe()` allocates `struct cs35l56_hda`, calls `cs35l56_init_config_for_spi()`, initializes `cs35l56_regmap_spi`, calls `cs35l56_hda_common_probe()`, and requests IRQs.
- `cs35l56_hda_spi_remove()` delegates to `cs35l56_hda_remove()`.
- `cs35l56_hda_spi_id[]` maps `cs35l54-hda`, `cs35l56-hda`, and `cs35l57-hda` to chip IDs.
- `cs35l56_acpi_hda_match[]` recognizes `CSC3554`, `CSC3556`, and `CSC3557`.
- `cs35l56_hda_spi_driver` binds probe/remove and `cs35l56_hda_pm_ops`.

## Control Flow

Probe retrieves the SPI device ID, allocates state, stores the device pointer, and calls `cs35l56_init_config_for_spi()` before regmap creation so the shared base is configured for SPI transport quirks. It optionally enables hibernation, creates a SPI regmap, and passes chip type plus chip select to common probe. IRQ setup follows common probe; if IRQ setup fails, the code invokes common remove as cleanup.

## Dependencies

The file depends on Linux SPI, module, regmap, CS35L56 shared SPI helpers, the CS35L56 HDA common interface, `cs35l56_regmap_spi`, and `cs35l56_irq_request()`. It imports `SND_HDA_SCODEC_CS35L56` and `SND_SOC_CS35L56_SHARED`.

## Integration Points

This binding connects ACPI-enumerated SPI devices to the common HDA component path. The chip select passed to common probe participates in ACPI amp index selection. PM callbacks and remove paths are shared with the I2C transport.

## Risks

SPI setup must run before regmap use; skipping or failing `cs35l56_init_config_for_spi()` would make register access unreliable. Chip-select indexing must match ACPI `cirrus,dev-index` data. Like the I2C wrapper, IRQ setup is post-common-probe and relies on correct common cleanup when it fails.

## Test and Build Signals

Build signals include SPI support, CS35L56 shared symbols, and namespace imports. Runtime signals include successful SPI configuration, regmap allocation, common probe with correct chip type and chip select, IRQ request success, clean failure unwind, and working shared PM behavior.
