# Research: sources/linux/drivers/rtc/rtc-rv3029c2.c

## Purpose
This file implements a Micro Crystal RV3029/RV3049 RTC class driver with shared core logic for I2C RV3029 and SPI RV3049 devices. It supports timekeeping, alarms, voltage-low reporting, trickle charger configuration, battery-backed RAM, and optional hwmon temperature reporting.

## Important APIs and Data Structures
`struct rv3029_data` holds device, RTC, regmap, and IRQ state. `rv3029_rtc_ops` exposes time, alarm, and voltage ioctl operations. The file defines EEPROM access helpers, a regmap access table excluding register holes, nvmem callbacks for user RAM, a trickle resistor table, and optional hwmon sysfs attributes.

## Control Flow
Bus-specific probes create a regmap and call `rv3029_probe()`. The common probe allocates state, applies trickle charger configuration, registers optional hwmon, allocates the RTC, requests a threaded IRQ if available, clears alarm support if not, sets RTC range, registers the RTC, and registers NVRAM. Time reads reject `VLOW2` or `PON`, then bulk-read the watch section. Time sets write the watch section and clear `PON`/`VLOW2`. Alarm programming writes all alarm fields with enable bits and updates the alarm IRQ enable bit. IRQ handling reads control and flag registers under `rtc_lock()`, reports `RTC_AF`, clears flags, and disables alarm interrupt.

## Dependencies
The driver depends on regmap, I2C and/or SPI core support, RTC APIs, BCD conversion, OF, nvmem, EEPROM busy polling with sleeps, and optional hwmon support.

## Integration Points
Module init registers the I2C driver when I2C is enabled and the SPI driver when SPI master support is enabled. The same `rv3029_probe()` path integrates both transports. The RTC nvmem provider exposes `rv3029_nvram`; optional hwmon exposes temperature and update interval controls.

## Risks
EEPROM access requires voltage checks and disables EEPROM refresh; failures must reenable refresh. `rv3029_trickle_config()` chooses the first table resistor greater than or equal to the requested value, so property semantics are approximate. Alarm flags are cleared by writing the modified flags value, making flag-mask mistakes visible as lost or stuck interrupts. Both I2C and SPI registrations share module init error unwinding.

## Test and Build Signals
Build should be checked under I2C-only, SPI-only, and combined configurations. Runtime checks include read/set time after `PON`, alarm IRQ delivery, `RTC_VL_READ` and `RTC_VL_CLR`, nvmem access, trickle charger property application, and optional hwmon temperature/update interval behavior.
