# Research: sources/linux/drivers/rtc/rtc-ab-eoz9.c

## Purpose
`rtc-ab-eoz9.c` drives the Abracon AB-RTCMC-32.768kHz-EOZ9 I2C RTC. It provides BCD timekeeping, alarms when an IRQ or wake source is available, trickle charger setup, validity checks for voltage/power-on flags, and optional hwmon temperature reporting.

## Important APIs And Data Structures
- `struct abeoz9_rtc_data` holds the RTC device, regmap, and optional hwmon device.
- Control/status bits include power-on reset, voltage-low flags, alarm interrupt enable, alarm flag, self-recovery, EEPROM refresh, and temperature enable.
- `rtc_ops` implements read/set time, read/set alarm, and alarm IRQ enable.
- Optional `abeoz9_chip_info` exposes temp input/min/max through hwmon.

## Control Flow
Probe verifies I2C functionality, initializes regmap and private data, calls `abeoz9_rtc_setup()` to enable watch/self-recovery/EEPROM refresh, clears interrupt registers, programs trickle and thermometer EEPROM bits, allocates the RTC, conditionally requests an alarm IRQ, sets alarm feature bits based on IRQ or `wakeup-source`, registers the RTC, and registers hwmon if enabled.

Time reads first call `abeoz9_check_validity()` and reject power-on or voltage-drop status, then bulk-read seconds through years and decode BCD. Time writes encode BCD fields, write them, and clear validity flags. Alarm reads check validity, read interrupt enable/pending flags, then decode second/minute/hour/day alarm fields. Alarm writes clear the alarm flag, writes enabled alarm match fields, and enables/disables AIE. The IRQ handler checks the alarm flag, clears it, and reports `RTC_IRQF | RTC_AF`.

## Dependencies
- I2C, regmap, BCD, bitfield helpers, OF, device properties, and RTC core.
- Optional hwmon infrastructure under `IS_REACHABLE(CONFIG_HWMON)`.
- Device tree `trickle-resistor-ohms` and `wakeup-source` properties.

## Integration Points
- Matches `"abracon,abeoz9"` and I2C id `"abeoz9"`.
- Exposes a hardware monitor named `"abeoz9"` when hwmon support is reachable.
- Uses core feature bits to disable alarms unless an IRQ or wake source makes alarm delivery meaningful.

## Risks
- Validity failures block both time and alarm reads until time is set and status flags are cleared.
- Alarm read only fills day/time fields; month/year are left for core normalization when applicable.
- `abeoz9_rtc_setup()` combines parsed trickle bits and thermometer enable into the EEPROM register; bad DT resistor values silently disable trickle.
- Alarm support is feature-bit driven by IRQ/wakeup availability, so board description errors change user-visible capabilities.

## Test/Build Signals
- Build variants should include hwmon reachable and not reachable.
- Runtime signals include warnings for power-on reset and voltage-low status plus failed alarm IRQ request logs.
- Tests should cover validity flag reset on set_time, alarm IRQ delivery, no-IRQ feature masking, trickle resistor parsing, and hwmon temperature reads.
