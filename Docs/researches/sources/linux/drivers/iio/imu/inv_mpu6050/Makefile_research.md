# Research: sources/linux/drivers/iio/imu/inv_mpu6050/Makefile

## Purpose
This Makefile defines the object composition for the MPU6050-family common driver and its I2C/SPI transport modules.

## Important APIs/data structures
- `obj-$(CONFIG_INV_MPU6050_IIO) += inv-mpu6050.o` builds the common module.
- `inv-mpu6050-y` includes core, ring/FIFO, trigger, auxiliary I2C master, and magnetometer support.
- `inv-mpu6050-i2c-y` includes I2C transport and ACPI mux-client support.
- `inv-mpu6050-spi-y` includes SPI transport.

## Control flow
There is no runtime flow. Kbuild uses Kconfig symbols to assemble common and bus modules from the named source files.

## Dependencies
The object lists depend on the Kconfig symbols and on exported symbols from the common module being imported by transport modules through the `IIO_MPU6050` namespace.

## Integration points
The common module contains `inv_mpu_core_probe()` and PM ops used by I2C and SPI. I2C-specific ACPI support is intentionally linked only into the I2C module.

## Risks
Leaving `inv_mpu_trigger.o` out of the common object would break buffered capture even though it is not in this research work item. Adding new shared functionality requires updating the common object list. Transport-specific helpers should stay in the transport module to avoid unnecessary dependencies.

## Test/build signals
Build signals are successful linkage of `inv-mpu6050`, `inv-mpu6050-i2c`, and `inv-mpu6050-spi` under their Kconfig combinations, with no unresolved namespace exports.
