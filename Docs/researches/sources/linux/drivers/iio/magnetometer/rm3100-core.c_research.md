# Research: sources/linux/drivers/iio/magnetometer/rm3100-core.c

## Purpose
This file is the shared IIO core driver for the PNI RM3100 3-axis magnetometer. It implements direct one-shot reads, continuous buffered capture, sample-frequency and cycle-count management, optional DRDY IRQ triggering, and exported regmap access tables for I2C/SPI wrappers.

## Important APIs/Data Structures
`struct rm3100_data` stores regmap, measurement completion, interrupt usage, conversion time, scale, aligned scan buffer, optional DRDY trigger, and operation mutex. Exported access tables are `rm3100_readable_table`, `rm3100_writable_table`, and `rm3100_volatile_table`. Key functions include `rm3100_wait_measurement()`, `rm3100_read_mag()`, `rm3100_set_samp_freq()`, `rm3100_trigger_handler()`, and `rm3100_common_probe()`.

## Control Flow
Bus wrappers pass a regmap and IRQ to `rm3100_common_probe()`. The core allocates IIO state, optionally installs a threaded IRQ and trigger, sets up a triggered buffer, reads current TMRC sample-rate register, initializes conversion timeout and cycle count, then registers IIO. Direct reads write the poll register for one axis, wait by completion or polling status, bulk-read a 24-bit big-endian value, and sign-extend it. Buffer preenable starts continuous measurement for active axes; the trigger handler reads compact register data and rearranges it into IIO scan layout.

## Dependencies
The core depends on regmap, completions, mutexes, IIO triggered buffers, optional IRQ support, and the I2C/SPI transport wrappers. It exports symbols in namespace `IIO_RM3100`.

## Integration Points
IIO exposes X/Y/Z 24-bit magnetic channels, shared scale and sampling frequency, a sampling-frequency availability attribute, and buffered scans. Wrappers import access tables and `rm3100_common_probe()`.

## Risks
The scan-buffer rearrangement is mask-specific and can corrupt layout if channel definitions change. Sample-frequency changes may reset continuous mode while buffers are enabled. IRQ clearing is done in a threaded handler by writing `POLL`, so interrupt behavior depends on hardware semantics.

## Test/Build Signals
Build through both `SENSORS_RM3100_I2C` and `SENSORS_RM3100_SPI`. Runtime tests should cover IRQ and polling direct reads, all sample-frequency values, cycle-count/scale changes, buffer enable/disable, partial scan masks, timeout handling, and SPI/I2C regmap access ranges.
