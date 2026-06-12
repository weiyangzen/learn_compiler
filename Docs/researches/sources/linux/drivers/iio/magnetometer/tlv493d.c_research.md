# Research: sources/linux/drivers/iio/magnetometer/tlv493d.c

## Purpose
Implements an I2C IIO driver for the Infineon TLV493D low-power 3D magnetic sensor with temperature and triggered-buffer support.

## Important APIs/Data Structures
`struct tlv493d_data` stores the I2C client, access mutex, current operating mode, and shadow write-register image. Channel definitions expose X/Y/Z magnetic raw/scale, temperature raw/scale/offset, and timestamp. `tlv493d_sample_rate_us[]` encodes polling delays for each operating mode.

## Control Flow
Probe allocates state, enables `vdd`, initializes reserved write-register fields from the read register map, selects master-controlled mode, installs a triggered buffer, enables runtime PM, and registers the IIO device. Reads and trigger handling call `tlv493d_get_measurements()`, which resumes the device, polls raw byte-stream reads until the temperature channel-valid bits show fresh data, decodes signed 12-bit fields, and autosuspends.

## Dependencies
Uses raw I2C byte-stream transfers rather than regmap because this chip reads/writes from implicit register zero. Depends on regulators, runtime PM, IIO triggered buffers, bitfield helpers, and polling helpers.

## Integration Points
Matches `"infineon,tlv493d-a1b6"` and `"tlv493d"`. Runtime suspend writes power-down mode; resume restores the configured mode.

## Risks
The device-specific no-register-address I2C protocol is easy to break if converted to normal SMBus access. Cached reserved bits must be preserved. Poll time depends on `data->mode`; powerdown mode would make `sleep_us` zero if used for measurement.

## Test/Build Signals
Build requires I2C, PM runtime, regulator, and IIO buffer APIs. Runtime tests should verify direct reads, triggered scans with all four data channels, autosuspend/resume, and scale/offset ABI values.
