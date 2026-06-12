# Research: sources/linux/sound/soc/codecs/cs35l41-spi.c

## Purpose
`cs35l41-spi.c` is the SPI bus binding for the CS35L41-family ASoC amplifier driver. It allocates the per-device private state, configures SPI bus limits, creates the SPI regmap, records the IRQ line, and delegates chip bring-up/removal to the shared CS35L41 core.

## Important APIs/Data Structures
- `cs35l41_id_spi` matches `"cs35l40"`, `"cs35l41"`, `"cs35l51"`, and `"cs35l53"`.
- `cs35l41_spi_probe()` creates `struct cs35l41_private`, sets `spi->max_speed_hz` to `CS35L41_SPI_MAX_FREQ`, calls `spi_setup()`, initializes `cs35l41_regmap_spi`, and calls `cs35l41_probe()`.
- `cs35l41_spi_remove()` retrieves driver data and calls `cs35l41_remove()`.
- OF match table supports `"cirrus,cs35l40"` and `"cirrus,cs35l41"`; ACPI match table supports `"CSC3541"` and `"CLSA3541"`.
- `cs35l41_spi_driver` wires probe/remove, ID tables, ACPI/OF matching, and `cs35l41_pm_ops`.

## Control Flow
SPI probe allocates managed private storage, applies the maximum SPI frequency, performs `spi_setup()`, stores private data with `spi_set_drvdata()`, and initializes the regmap through `devm_regmap_init_spi()`. It then fills `dev` and `irq`, passes optional platform data as `struct cs35l41_hw_cfg`, and lets `cs35l41_probe()` perform power, reset, OTP, DSP, IRQ, and ASoC registration. Remove is a direct delegation to `cs35l41_remove()`.

## Dependencies
This file depends on Linux SPI, module, ACPI/OF matching, platform data, and the local `cs35l41.h` declarations. It imports the regmap configuration from `cs35l41-lib.c` and the PM/probe/remove core from `cs35l41.c`.

## Integration Points
The module is registered through `module_spi_driver()`. Device discovery occurs through SPI IDs, OF compatibles, or ACPI IDs. Runtime/system PM hooks are supplied by the core through `cs35l41_pm_ops`, making this bus wrapper part of the full ASoC codec lifecycle.

## Risks
The error path calls `dev_err_probe(cs35l41->dev, ...)` immediately after regmap creation failure, before `cs35l41->dev` is assigned in this file, which is a notable null/garbage pointer risk in that branch. Platform data and firmware properties must match the expectations of `cs35l41_probe()`. SPI setup errors abort early, but an ignored bus-mode mismatch could surface later as register I/O failures.

## Test/Build Signals
Build signals are module compilation and SPI modalias/OF/ACPI table generation. Runtime signals include successful regmap creation, core probe logs, and failure messages from SPI setup or regmap allocation. Testing should include SPI device enumeration, suspend/resume via `cs35l41_pm_ops`, and probe failure injection around regmap allocation.
