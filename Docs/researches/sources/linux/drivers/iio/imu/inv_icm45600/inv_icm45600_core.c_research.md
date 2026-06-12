# Research: sources/linux/drivers/iio/imu/inv_icm45600/inv_icm45600_core.c

## Purpose
This file implements the shared ICM-456xx core: custom 16-bit virtual regmap access, chip definitions, configuration setters, WHOAMI/reset setup, interrupt handling, regulator/runtime PM, IIO child initialization, FIFO setup, and direct temperature reads.

## Important APIs/data structures
- `inv_icm45600_core_probe()` is exported to I2C/SPI/I3C transports.
- `inv_icm45600_set_accel_conf()` and `set_gyro_conf()` program mode, full-scale, ODR, and low-power averaging filters.
- `inv_icm45600_odr_to_period()` supplies timestamp/FIFO period conversion.
- Exported `inv_icm45600_*_chip_info` records identify supported chips and scale tables.
- `inv_icm45600_pm_ops` supplies system and runtime PM callbacks.

## Control flow
Core probe obtains the INT1 IRQ, wraps the transport regmap with a custom 16-bit register bus that routes banked addresses through indirect registers, allocates state/FIFO storage, reads orientation, enables regulators, performs optional reset and WHOAMI validation, applies default config, enables device timestamps, initializes FIFO, registers gyro and accel IIO devices, installs IRQ handlers, and enables autosuspend. IRQ top half records gyro/accel timestamps; threaded handler reads status, drains FIFO on threshold/full, parses data, and warns on full FIFO. PM paths disable FIFO/sensors/regulators and restore state on resume.

## Dependencies
It depends on `inv_icm45600.h`, `inv_icm45600_buffer.h`, regulator, regmap, property, interrupt, runtime PM, mutex, IIO, and timestamp infrastructure.

## Integration points
Transport modules pass a bus regmap and chip info here. Sensor files call config setters and temp/debug helpers. Buffer code depends on timestamp fields and FIFO state initialized here. PM ops are referenced by all bus drivers.

## Risks
Indirect register access requires mandatory microsecond gaps after address/data operations. Runtime suspend disables sensors without restoring them directly; sensor IIO paths are responsible for re-enabling. WHOAMI mismatch handling warns for unexpected nonzero values but errors on no-response values. FIFO suspend/resume ordering must keep `FIFO_CONFIG3_IF_EN` last.

## Test/build signals
Build signals are namespace exports resolving for all transports. Runtime signals include successful probe after reset, INT1 FIFO interrupts, valid direct temperature scale/offset/raw, autosuspend/resume without lost access, and restored buffered capture after system sleep.
