# Research: sources/linux/drivers/hwmon/sht21.c

## Purpose
This I2C hwmon driver supports Sensirion SHT20/SHT21/SHT25 humidity and temperature sensors. It exposes temperature, humidity, and a cached electronic identification code.

## Important APIs/Data Structures
- `struct sht21` stores I2C client, mutex, cached measurements, cache timestamp, validity flag, and EIC text.
- `sht21_temp_ticks_to_millicelsius()` and `sht21_rh_ticks_to_per_cent_mille()` convert raw sensor ticks using integer fixed-point formulas.
- `sht21_update_measurements()` reads temperature and humidity no more often than twice per second.
- `eic_read()` performs two multi-message I2C serial-number reads and formats the combined 8-byte EIC.

## Control Flow
Probe verifies SMBus word transaction support, allocates and initializes state, and registers hwmon with a legacy attribute group. Temperature and humidity sysfs reads call the cache updater under mutex; stale reads trigger blocking SMBus hold-master measurements for temperature then humidity. EIC sysfs reads lock the same mutex, lazily read the serial fields if not already cached, and return the formatted string.

## Dependencies
The driver depends on I2C SMBus word reads, raw I2C transfers for serial number, hwmon group registration, jiffies cache timing, and I2C/OF matching.

## Integration Points
Hwmon files are `temp1_input`, `humidity1_input`, and `eic`. The I2C driver binds to SHT20/SHT21/SHT25 names and Sensirion OF compatible strings.

## Risks
Measurement cache policy is based on datasheet duty-cycle guidance; reads faster than 0.5 seconds return cached values. EIC transfer error handling checks only negative errors and not short positive transfer counts. There is no CRC validation for measurement or EIC data in this file.

## Test/Build Signals
Build should include I2C and hwmon sysfs helpers. Runtime tests should verify conversion formulas, cache timing, SMBus word support rejection, EIC lazy caching, I2C transfer failures, and all three compatible IDs.
