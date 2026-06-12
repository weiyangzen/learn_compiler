# Research: sources/linux/drivers/hwmon/adcxx.c

## Purpose

This file implements an SPI hwmon driver for National Semiconductor ADCxxSxxx ADC families represented by modaliases `adcxx1s`, `adcxx2s`, `adcxx4s`, and `adcxx8s`. It exposes raw ADC channels as voltage inputs scaled by a configurable reference voltage.

## Important APIs and Data Structures

`struct adcxx` stores the registered hwmon device, a mutex, channel count, and reference voltage in millivolts. The SPI ID table encodes the number of channels in `driver_data`.

The sysfs attribute array is intentionally ordered so the first three entries are common (`name`, `in_min`, `in_max`) and the following entries are `in0_input` through `in7_input`. Probe creates only `3 + channels` attributes.

`adcxx_show()` performs the SPI transaction. Single-channel devices use `spi_read()`. Multi-channel devices write a two-byte command with the channel number in bits shifted by 3, then read two bytes. The 16-bit received value is scaled as `raw * reference >> 12`, assuming unused low-resolution bits read as zero.

## Control Flow

Probe allocates state, defaults the reference to 3300 mV, initializes the mutex, saves drvdata, creates the relevant sysfs files manually, registers an hwmon device, and unwinds created files if registration fails.

On `in*_input` reads, the driver locks interruptibly, performs SPI I/O, scales the result, unlocks, and returns either the formatted voltage or the SPI error. `in_min` always returns zero. `in_max` reads the current reference value under the mutex, and `in_max` store parses an unsigned integer and updates the in-memory reference only.

Remove unregisters the hwmon device and removes the manually created sysfs files under the mutex.

## Dependencies

The driver depends on Linux SPI, hwmon/hwmon-sysfs, sysfs, mutexes, and device-managed allocation. It uses manual `device_create_file()` and `hwmon_device_register()` rather than devm-managed hwmon groups.

## Integration Points

SPI modalias determines channel count and therefore sysfs shape. Userspace can adjust `in_max` to match the board reference voltage, which affects subsequent input scaling but does not program hardware. The `name` attribute reports the SPI modalias.

## Risks

There is no hardware ID check, so the modalias must match the actual ADC. Resolution-specific behavior is assumed compatible because unavailable low bits are expected to be zero. The reference voltage is software-only and unconstrained; incorrect writes to `in_max` make all readings misleading. Manual sysfs creation requires correct cleanup on partial probe failure and remove.

## Test and Build Signals

Build coverage requires SPI and hwmon support. Runtime validation should probe each channel-count variant, verify only the expected `in*_input` files appear, test single-channel versus multi-channel SPI transactions, verify reference scaling after `in_max` writes, and inject SPI errors to confirm warnings and sysfs error returns.
