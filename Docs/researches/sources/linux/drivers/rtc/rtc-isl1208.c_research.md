# Research: sources/linux/drivers/rtc/rtc-isl1208.c

## Purpose
This file implements the Intersil/Renesas ISL1208-family RTC driver, covering ISL1208, ISL1209, ISL1218, ISL1219, and RAA215300 A0 variants. It supports time, alarms, trim/user sysfs attributes, nvmem, optional tamper/event detection, and timestamp reporting for ISL1219.

## Important APIs and Data Structures
- `struct isl1208_config` describes per-chip nvmem length, tamper support, timestamp support, and oscillator-bit polarity.
- `struct isl1208_state` stores nvmem config, RTC device, and selected chip config.
- `isl1208_rtc_ops` provides proc, time, and alarm operations.
- `isl1208_i2c_read_regs()` and `isl1208_i2c_set_regs()` are the block access helpers.
- Sysfs attributes expose analog trim, digital trim, user data, and optional `timestamp0`.

## Control Flow
Probe verifies I2C functionality, validates reserved bits in the RTC section, selects chip config from match data, detects optional `xin`/`clkin` clocks to program `XTOSCB`, allocates the RTC, configures nvmem size, reads status, warns on RTC power failure, enables tamper detection if supported, adds timestamp and trim/user sysfs groups, requests alarm/event IRQs if available, registers nvmem, and registers the RTC. Time read decodes BCD RTC registers with 12/24-hour handling. Time set rejects years before 2000, sets `WRTC`, writes BCD time fields in 24-hour mode, and clears `WRTC`. Alarm set disables past alarms, writes alarm fields with per-register enable bits, and toggles `ALME/IM`. The threaded IRQ handles alarm delay/clear quirks and tamper event notification.

## Dependencies
The driver depends on I2C SMBus block access, RTC core, BCD helpers, OF/IRQ parsing, optional clock framework, nvmem through RTC registration, sysfs attributes, and delay helpers.

## Integration Points
It binds through I2C IDs and OF compatibles `isil,isl1208`, `isil,isl1209`, `isil,isl1218`, and `isil,isl1219`. User space can read trim/user sysfs attributes, access nvmem sized by variant, use alarms when IRQs are wired, and watch `timestamp0` for tamper timestamp events on ISL1219.

## Risks
The interrupt handler contains hardware-specific sleeps/retries because alarm flags cannot be cleared immediately and I2C may NAK after interrupts. Event and alarm IRQs may be separate; both route through the same setup helper. The RTC class ops do not include `.alarm_irq_enable`, so alarm enabling is done through set-alarm rather than a separate RTC callback. Year range is effectively 2000-2099. The RAA215300 A0 variant inverts oscillator-bit interpretation.

## Test/Build Signals
Build with ISL1208-family support and test each configured variant when possible. Runtime checks should include reserved-bit validation, oscillator source selection via `xin`/`clkin`, trim/user sysfs, nvmem length per chip, alarm IRQ delivery and delayed clear, tamper event detection, `timestamp0` sysfs notification, and RTC power-failure warning.
