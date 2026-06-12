# Research: sources/linux/drivers/iio/gyro/adxrs290.c

## Purpose
This file implements an SPI IIO driver for the ADXRS290 dual-axis MEMS gyroscope, including direct reads, filter configuration, optional data-ready trigger, and triggered buffering.

## Important APIs/Data Structures
- `struct adxrs290_state` stores SPI state, mutex, power mode, cached LPF/HPF indices, optional trigger, and an aligned scan buffer.
- `adxrs290_lpf_3db_freq_hz_table` and `adxrs290_hpf_3db_freq_hz_table` define available filter settings.
- `adxrs290_read_raw()`, `adxrs290_write_raw()`, and `adxrs290_read_avail()` implement IIO raw, scale, LPF, HPF, and availability attributes.
- `adxrs290_trigger_handler()` bulk-reads X, Y, and temperature data into the IIO buffer.

## Control Flow
Probe validates ADI, MEMS, and device IDs, switches from standby to measurement mode with temperature sensor enabled, caches current filter settings, sets up a triggered buffer, optionally registers a data-ready trigger if an IRQ exists, then registers the IIO device. Direct raw reads claim direct mode, read SPI registers, and release direct mode. Filter writes map user-provided frequencies to table indices and program `REG_FILTER`.

## Dependencies
The driver depends on SPI, IIO core, IIO buffer/triggered-buffer support, and optional platform IRQ wiring. OF matching uses `"adi,adxrs290"`.

## Integration Points
Kconfig `ADXRS290` selects `IIO_BUFFER` and `IIO_TRIGGERED_BUFFER`; the Makefile builds `adxrs290.o`. The driver exposes an own-device trigger using `iio_trigger_generic_data_rdy_poll`.

## Risks
Probe fails hard on ID mismatches. Direct reads and buffered capture share the SPI bus and must obey the mutex/direct-mode rules. Filter writes depend on exact integer-plus-micro values from the availability tables. Data-ready interrupt reset relies on reading the Y data register.

## Test/Build Signals
Build with `CONFIG_ADXRS290`, SPI, buffer, and triggered buffer support. Runtime signals include validated ID registers, transition to measurement mode, correct filter availability lists, successful direct raw reads, and buffer samples when IRQ-triggered or polled.
