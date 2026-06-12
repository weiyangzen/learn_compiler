# Research: sources/linux/drivers/iio/humidity/hts221_core.c

## Purpose
This file implements the bus-independent HTS221 IIO core: chip identification, calibration parsing, raw reads, scale/offset computation, oversampling and ODR controls, power state, optional buffer/trigger setup, and PM.

## Important APIs/Data Structures
- ODR and averaging tables define supported sampling frequencies and oversampling ratios.
- `hts221_channels` exposes relative humidity, temperature, and timestamp channels.
- Calibration parsers compute per-sensor `slope` and `b_gen` values used by scale/offset callbacks.
- Exported `hts221_probe()` and `hts221_set_enable()` are consumed by bus and buffer code.

## Control Flow
`hts221_probe()` allocates the IIO device, enables `vdd`, validates WHOAMI, enables block-data-update, sets default ODR, parses humidity and temperature calibration, sets default averaging, optionally allocates buffer/trigger when IRQ is present, and registers the IIO device. Direct raw reads claim direct mode, briefly enable the sensor, wait, bulk-read the selected channel, then disable it. Writes update ODR or averaging registers.

## Dependencies
Uses regmap, regulators, IIO sysfs/direct mode, bitfield helpers, PM, delay, and HTS221 shared header definitions.

## Integration Points
Called by I2C/SPI front ends with a configured regmap. Exports `hts221_probe()` and PM ops in namespace `IIO_HTS221`. Calls `hts221_allocate_buffers()` and `hts221_allocate_trigger()` from the buffer component.

## Risks
Calibration slope calculations divide by calibration point differences; malformed calibration data can be hazardous. One-shot reads call `hts221_set_enable(false)` only after successful bulk read, so read errors can leave hardware enabled. ODR table labels 13 Hz for a 12.5 Hz register setting, which reflects an integer IIO representation tradeoff.

## Test/Build Signals
Build requires `CONFIG_HTS221` and selected regmap bus support. Runtime probe validates regulator enable, WHOAMI `0xbc`, BDU write, calibration reads, averaging writes, optional IRQ buffer setup, and IIO registration.
