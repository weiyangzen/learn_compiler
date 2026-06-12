# Research: sources/linux/sound/soc/codecs/cs35l56-spi.c

## Purpose
This file is the SPI bus binding for the CS35L56 ASoC smart amplifier driver. It allocates per-device state, creates the SPI regmap, applies SPI-specific initialization, delegates common codec setup to the CS35L56 core, requests the IRQ, and registers the SPI driver.

## Important APIs/Data Structures
- `cs35l56_spi_probe()` is the main probe path for SPI devices.
- `cs35l56_spi_remove()` delegates teardown to `cs35l56_remove()`.
- `cs35l56_id_spi[]` matches `"cs35l56"` SPI device IDs.
- `cs35l56_asoc_acpi_match[]` matches ACPI ID `"CSC355C"` when ACPI is enabled.
- `cs35l56_spi_driver` binds probe/remove, ACPI matching, SPI IDs, and `cs35l56_pm_ops_i2c_spi`.

## Control Flow
Probe allocates `struct cs35l56_private`, stores it as SPI driver data, seeds `base.type` to `0x56`, initializes `base.regmap` from `cs35l56_regmap_spi`, sets `base.dev` and `base.can_hibernate`, then calls `cs35l56_init_config_for_spi()`. If common probe succeeds, it calls `cs35l56_init()` and, only after successful init, requests the threaded IRQ through `cs35l56_irq_request()`. If init or IRQ setup fails after common probe, it calls `cs35l56_remove()` before returning the error.

## Dependencies
The file depends on Linux SPI, regmap, ACPI matching, module infrastructure, and `cs35l56.h`. It imports the `SND_SOC_CS35L56_CORE` and `SND_SOC_CS35L56_SHARED` namespaces for common probe/init/remove, PM ops, IRQ setup, and SPI regmap configuration.

## Integration Points
This binding is the transport-specific entry point for the shared CS35L56 core. It provides the SPI `struct device`, IRQ number, and regmap, while all ASoC component registration, DSP setup, calibration, runtime PM, and hardware initialization are handled by shared/core code.

## Risks
Probe ordering matters: IRQs are requested only after common probe and init because the shared handler ignores interrupts until init is complete. Any error after common probe must call `cs35l56_remove()` to release registered component state and power resources. The hardcoded initial `base.type = 0x56` is provisional until `cs35l56_hw_init()` identifies the actual device; code added before init must not treat it as authoritative.

## Test/Build Signals
Build success depends on `CONFIG_SND_SOC_CS35L56_SPI` selecting the shared and core objects and resolving imported namespaces. Runtime signals are SPI regmap allocation success, common probe/init success, ACPI or SPI ID matching, and successful IRQ request when an IRQ is supplied.
