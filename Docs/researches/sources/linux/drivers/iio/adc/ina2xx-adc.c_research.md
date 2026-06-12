# Research: sources/linux/drivers/iio/adc/ina2xx-adc.c

## Purpose
This I2C IIO driver supports Texas Instruments INA219/220/226/230/231/236 current, voltage, and power monitors. It exposes direct raw reads, scales, integration time and averaging controls, shunt-resistor configuration, and a software kfifo buffered capture path.

## Important APIs and Data Structures
`struct ina2xx_config` describes per-chip register defaults, calibration, voltage/current LSBs, power factor, and chip ID. `struct ina2xx_chip_info` stores regmap, optional capture kthread, configuration state, shunt resistor, timing, gain/range settings, async readout mode, and scan buffer. Channel tables differ for INA219 and INA226-style devices. `ina2xx_regmap_config` defines 8-bit registers and 16-bit values.

## Control Flow
Probe initializes regmap, resolves chip type from OF or I2C ID, reads optional `shunt-resistor`, sets default averaging/timing/gain fields into the config register, writes config and calibration, selects channel table and IIO info, sets up a kfifo buffer, and registers IIO. Direct reads use regmap reads and translate raw signed or shifted values. Writes update config fields while rejecting changes during buffer use. Buffer enable starts a kthread that optionally waits for conversion-ready flags, reads active channels one register at a time, pushes timestamped scans, and sleeps to maintain the derived sample period.

## Dependencies
The driver depends on I2C regmap, IIO buffer and kfifo support, sysfs attributes, kthreads, OF matching, mutexes, and utility helpers such as `find_closest()`.

## Integration Points
I2C IDs cover `ina219`, `ina220`, `ina226`, `ina230`, `ina231`, and `ina236`; OF compatibles use `ti,*`. Sysfs attributes expose integration-time availability, `in_allow_async_readout`, and `in_shunt_resistor`. Removal unregisters IIO and powers the device down by clearing mode bits.

## Risks
Buffered capture is timer/kthread based and can either resynchronize to conversion-ready flags or allow asynchronous readout, trading freshness for lower overhead. Scale calculations depend on the configured shunt resistor and calibration register. Writes are locked but direct reads are not serialized with state changes except through regmap and buffer gating. OF path sets the device name from I2C ID when present, otherwise from config.

## Test and Build Signals
Build requires I2C, regmap, IIO kfifo buffer, sysfs, OF, and kthread support. Runtime validation should cover direct raw/scale reads, shunt resistor writes, integration-time and averaging changes, rejection while buffer is enabled, buffered scans, and powerdown on remove.
