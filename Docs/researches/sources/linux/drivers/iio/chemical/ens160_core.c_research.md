# Research: sources/linux/drivers/iio/chemical/ens160_core.c

## Purpose
This shared core implements the ScioSense ENS160 multi-gas IIO driver. It initializes the chip, exposes raw TVOC and equivalent CO2 concentration channels with scales, supports optional IRQ-backed triggers, triggered buffers, and sleep PM.

## Important APIs/data structures
`struct ens160_data` stores the regmap, read mutex, scan buffer, firmware version bytes, and a 16-bit scratch buffer. `ens160_channels[]` defines VOC and CO2 concentration channels plus timestamp. `devm_ens160_core_probe()` is exported to bus wrappers. `ens160_pm_ops` provides suspend/resume mode transitions.

## Control flow
Core probe allocates the IIO device, sets metadata, optionally sets up an own-device trigger if IRQ is present, resets and initializes the chip, verifies part ID, reads firmware version through GPR registers, enters standard mode, validates device status, initializes the mutex, sets up a triggered buffer, and registers IIO. Direct raw reads claim direct mode and bulk-read the selected 16-bit data register. Triggered reads bulk-read TVOC and eCO2 together and push a timestamped scan. Trigger state toggles ENS160 interrupt bits.

## Dependencies
The core depends on regmap, IIO direct mode, IIO triggers and triggered buffers, IRQ APIs, mutexes, bitfield helpers, and the shared ENS160 header.

## Integration points
`ens160_i2c.c` and `ens160_spi.c` provide regmaps and call this core. Optional IRQs enable data-ready triggering; without IRQ, direct reads and software-triggered buffering still use the core buffer setup.

## Risks
The mutex is initialized after `ens160_chip_init()`, so code paths inside initialization must not rely on it. Status validity must be normal at probe or initialization fails. Interrupt configuration assumes the IRQ line and `INT_CFG` polarity/drive settings match platform wiring.

## Test/build signals
Build with ENS160 core and at least one transport. Runtime checks include reset/part-ID validation, firmware-version logging, status validity, raw TVOC/eCO2 reads and scales, optional IRQ trigger operation, buffered scan ordering, and suspend/resume mode transitions.
