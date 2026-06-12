# Research: sources/linux/drivers/mfd/sprd-sc27xx-spi.c

## Purpose

This file is the SPI MFD core driver for Spreadtrum SC27xx PMICs. It exposes a 32-bit regmap over SPI, configures a regmap IRQ chip, populates child devices from Device Tree, and exports charger-type detection.

## Important APIs/Data Structures

- `struct sprd_pmic` stores regmap, IRQ chip state, matched PMIC data, and wake IRQ number.
- `struct sprd_pmic_data` carries chip-specific IRQ base, IRQ count, and charger-detection register.
- `sprd_pmic_detect_charger_type()` is exported for charger clients.
- `sprd_pmic_spi_write()` and `sprd_pmic_spi_read()` implement the regmap bus.
- `sprd_pmic_config` defines 32-bit registers and values with 4-byte stride.
- `sprd_pmic_match[]` and `sprd_pmic_spi_ids[]` describe SC2730 and SC2731 variants.

## Control Flow

Probe selects chip data from OF, allocates state, initializes the custom SPI regmap, stores driver data, builds a one-register regmap IRQ chip with one mask bit per PMIC interrupt, and registers it with `devm_regmap_add_irq_chip()`. It then populates DT children and enables device wakeup support. Suspend and resume enable or disable IRQ wake when the device is wake-capable.

Charger detection polls the chip-specific charger register until detection is complete, then maps PMIC charger type bits to USB charger type values.

## Dependencies

The file depends on SPI, regmap custom buses, regmap IRQ, OF platform population, Linux USB charger type definitions, and PM sleep helpers.

## Integration Points

Child PMIC drivers are represented as DT children under the SPI device and share the parent regmap. Charger drivers can call `sprd_pmic_detect_charger_type()` with the PMIC device. Interrupt consumers receive nested IRQs from the regmap IRQ domain.

## Risks

The SPI read function only supports one 32-bit register/value per transaction and returns `-EINVAL` for other sizes. It calls `spi_read(spi, rx_buf, 1)` after placing the register address in `rx_buf`; correctness depends on this PMIC's SPI read convention. Wakeup setup depends on a valid `spi->irq`. Charger detection blocks up to the configured timeout and returns `UNKNOWN_TYPE` on polling failure.

## Test/Build Signals

Build should validate exported charger API visibility and regmap IRQ definitions. Runtime signals include successful SC2730/SC2731 match data selection, regmap reads/writes at 4-byte stride, child DT population, nested IRQ delivery for all variant IRQ bits, wake-from-suspend behavior, and charger type detection for SDP/DCP/CDP paths.
