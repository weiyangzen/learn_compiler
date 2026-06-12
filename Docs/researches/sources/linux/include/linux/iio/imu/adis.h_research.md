# Research: sources/linux/include/linux/iio/imu/adis.h

## Purpose
Provides the shared ADIS IMU support library API for SPI-based Analog Devices inertial sensors.

## Important APIs/Data Structures
Key structures are `struct adis_timeout`, `struct adis_data`, `struct adis_ops`, and `struct adis`. It declares initialization, reset, locked and unlocked register accessors, update-bits helpers, status checks, IRQ enable, single conversions, channel macros, buffer/trigger setup, scan-mode update, and optional debugfs register access.

Structures: `struct adis`, `struct iio_dev_attr`, `struct adis_timeout`, `struct adis_data`, `struct adis_ops`.
Representative macros/constants: `__IIO_ADIS_H__`, `ADIS_WRITE_REG`, `ADIS_READ_REG`, `ADIS_PAGE_SIZE`, `ADIS_REG_PAGE_ID`, `adis_update_bits`, `__adis_update_bits`, `adis_dev_auto_lock`, `adis_dev_auto_scoped_lock`, `ADIS_VOLTAGE_CHAN`, `ADIS_SUPPLY_CHAN`, `ADIS_AUX_ADC_CHAN`, `ADIS_TEMP_CHAN`, `ADIS_MOD_CHAN`, `ADIS_ACCEL_CHAN`, `ADIS_GYRO_CHAN`, `ADIS_INCLI_CHAN`, `ADIS_ROT_CHAN`.
Representative prototypes/inlines: `int (*enable_irq)(struct adis *adis, bool enable);`; `int (*reset)(struct adis *adis);`; `u8 tx[10] __aligned(IIO_DMA_MINALIGN);`; `int __adis_reset(struct adis *adis);`; `guard(mutex)(&adis->state_lock);`; `return __adis_reset(adis);`; `return adis->ops->write(adis, reg, val, 1);`; `return adis->ops->write(adis, reg, val, 2);`; `return adis->ops->write(adis, reg, val, 4);`; `ret = adis->ops->read(adis, reg, &tmp, 2);`.

## Control Flow
Chip-specific drivers fill `adis_data`, call `adis_init()`, perform startup/status checks, use locked register helpers for normal operations, and optionally wire triggers plus buffers for burst or scan capture.

## Dependencies
- Direct includes: `linux/cleanup.h`, `linux/spi/spi.h`, `linux/interrupt.h`, `linux/iio/iio.h`, `linux/iio/types.h`.
- Configuration gates observed: `CONFIG_DEBUG_FS`, `CONFIG_IIO_ADIS_LIB_BUFFER`, `CONFIG_IIO_BUFFER`.

## Integration Points
Connects SPI, IIO channel definitions, IIO triggers/buffers, mutex-scoped register access, and optional debugfs/debug register paths.

## Risks
The locked/unlocked API split is deliberate. Calling unlocked helpers without holding `state_lock`, misdescribing paging/burst lengths, or enabling IRQs on devices that cannot mask DRDY can cause transfer races or invalid samples.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes. For IIO headers, useful runtime signals are sysfs attribute formatting, scan layout correctness, trigger completion, and buffer/event delivery on affected drivers.
