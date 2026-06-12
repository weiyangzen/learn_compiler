# Research: sources/linux/drivers/rtc/rtc-pcf2127.c

## Purpose
This file implements the NXP PCF2127/PCF2129/PCA2129/PCF2131 RTC driver over both I2C and SPI. Beyond basic RTC timekeeping, it supports alarms, backup voltage reporting and clearing, backup switch mode parameters, PCF2127 battery-backed SRAM through RTC nvmem, tamper timestamp sysfs attributes, and an optional watchdog when the device is marked as a reset source.

## Important APIs/data structures
The main private object is `struct pcf2127`, which stores the `rtc_device`, watchdog device, regmap, variant config, IRQ state, and cached timestamp values. Variant behavior is described by `struct pcf21xx_config`, including register bases, watchdog timing, NVMEM availability, interrupt topology, and timestamp channel definitions in `struct pcf21xx_ts_config`. The RTC API is `pcf2127_rtc_ops`, providing time, alarm, ioctl, and parameter hooks. The watchdog API is `pcf2127_watchdog_ops`. Sysfs timestamp attributes are grouped through per-variant `attribute_group` data.

## Control flow
Module init registers the I2C driver first and the SPI driver second, unwinding I2C if SPI registration fails. Each bus probe selects a `pcf21xx_config`, builds a regmap, and calls shared `pcf2127_probe()`. Probe allocates the RTC, configures alarm/wakeup handling, routes PCF2131 interrupt pins, registers NVMEM if present, disables POR override, configures CLKOUT OTP refresh, configures watchdog clock source, initializes the optional watchdog, disables battery timestamp interrupts, enables all timestamp channels, adds timestamp sysfs attributes, and registers the RTC device. Time reads bulk-read BCD registers and reject oscillator-stop values; time writes use variant-specific STOP/CPR handling for PCF2131. Alarm operations clear flags, write alarm registers, and toggle AIE. The IRQ handler reads variant-specific flag registers, snapshots timestamp data, clears interrupt flags, reports alarm events to the RTC core, and pings an active watchdog after CTRL2 reads.

## Dependencies
The driver depends on Linux RTC, regmap, I2C, SPI, OF matching, watchdog, BCD conversion, user-copy helpers through RTC ioctls, and optional wakeup IRQ behavior. The custom I2C regmap bus exists because these chips require a STOP condition between register-address write and data read. SPI uses variant-specific regmap flag masks, with PCF2131 using no read/write flag masks.

## Integration points
Device tree and bus ID tables bind `nxp,pcf2127`, `nxp,pcf2129`, `nxp,pca2129`, and `nxp,pcf2131`. The RTC core consumes `rtc_class_ops`, feature bits, range limits, and sysfs groups. The watchdog core consumes the embedded `watchdog_device` only when `reset-source` is present. NVMEM users can access 512 bytes of PCF2127 SRAM. Wakeup integration comes from IRQ registration and `wakeup-source`.

## Risks
Reading CTRL2 stops the watchdog value on this hardware, so every CTRL2 path must restart an active watchdog. PCF2131 time writes require STOP and CPR sequencing. Timestamp validity differs depending on whether IRQ caching is active. The I2C custom regmap bus is required for protocol correctness. PCF2127/29 alarm resolution is explicitly limited to 2 seconds. Interrupt flag clearing shares registers with watchdog and timestamp status, so careless changes can lose events or stop watchdog supervision.

## Test/build signals
Build coverage requires I2C and/or SPI master configurations plus RTC class support; watchdog code is active only with watchdog support and the `reset-source` property. Runtime signals include successful RTC registration, optional watchdog registration, sysfs timestamp files, NVMEM registration on PCF2127, alarm IRQ delivery, `RTC_VL_READ`/`RTC_VL_CLR`, and successful reads after oscillator-stop and battery flags are handled.
