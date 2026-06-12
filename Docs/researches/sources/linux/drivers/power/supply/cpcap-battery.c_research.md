# Research: sources/linux/drivers/power/supply/cpcap-battery.c

## Purpose
This file implements the battery driver for Motorola CPCAP PMIC based systems. It exposes battery telemetry through the power-supply class using IIO channels, CPCAP regmap coulomb-counter registers, NVMEM battery identification, charger status integration, low-battery interrupts, and optional writable charge calibration properties.

## Important APIs/Data Structures
`struct cpcap_battery_ddata` is the main state object. It stores the parent regmap, IRQ list, IIO channels, power supply, detected battery configuration, historical battery states, coulomb-counter LSB scale, active flag, learned full-charge value, CPCAP vendor, NVMEM retry flag, and full-state latch.

Supporting structures include `struct cpcap_battery_config`, `struct cpcap_coulomb_counter_data`, `struct cpcap_battery_state_data`, and `struct cpcap_interrupt_desc`. Important functions include IIO readers, coulomb-counter conversion helpers, `cpcap_battery_detect_battery_type()`, `cpcap_battery_update_status()`, property get/set/writeable handlers, charger voltage update, interrupt initialization and IRQ thread, IIO initialization, coulomb-counter calibration, probe, and remove.

## Control Flow
Probe allocates state, detects battery type from a specific NVMEM device when available or falls back to a generic profile, gets the parent CPCAP regmap, reads vendor and selects the coulomb-counter scale, initializes IIO channels, registers the `battery` power supply, registers named platform IRQs, enables battery-detect/low-battery bits, marks the driver active, and calibrates the coulomb counter.

Property reads call `cpcap_battery_update_status()`, which samples voltage, current, accumulated coulomb-counter data, and temperature unless the previous sample is too recent. It rotates latest and previous samples, latches full and empty reference points, and learns `charge_full` from counter differences. Get-property then reports presence, status, technology, voltage limits, current, charge counter, power, capacity, capacity level, temperature, and charge-full values. Writable properties allow constant charge voltage changes within design limits and manual charge-full calibration. IRQs look up the matching interrupt descriptor, log calibration or low-battery events, optionally call `orderly_poweroff(true)` on low voltage, and notify the power supply.

## Dependencies
The driver depends on the CPCAP MFD regmap and vendor helper, IIO consumer channels, power-supply core, NVMEM consumer API, platform IRQs, reboot/orderly poweroff support, module parameters, regmap bulk reads, and OF platform matching.

## Integration Points
The driver binds to `motorola,cpcap-battery` and reads IIO channels named `battdetb`, `battp`, `chg_isense`, and `batti`. It integrates with a charger power supply named `usb` for charger status and constant-charge-voltage updates. It reads battery identity from NVMEM device `89-500029ba0f73`, supports firmware battery-info overrides after power-supply registration, and exposes low-battery behavior through CPCAP interrupt names such as `lowbph`, `lowbpl`, and optional `cccal`.

## Risks
Battery identification depends on a hard-coded NVMEM device name and is retried from get-property when missing. Capacity is learned from observed full and empty coulomb-counter reference points, so early capacity reads can return `-ENODATA` and bad reference points trigger recalibration resets. Vendor-specific coulomb-counter widths and scaling must match hardware. Temperature read failures imply no battery unless `ignore_temperature_probe` is set. IRQ actions rely on the latest sampled state, which may be stale if no property read has recently updated it. Low-battery poweroff uses a fixed 3.2 V threshold.

## Test/Build Signals
Build signals are successful compilation with CPCAP MFD, IIO, NVMEM, platform IRQ, reboot, regmap, and power-supply support. Runtime signals include parent regmap and vendor detection, IIO channel acquisition, power-supply registration, successful interrupt registration and BPEOL update, coulomb-counter calibration logs, sane voltage/current/temperature readings, charger `usb` integration for full detection and voltage updates, capacity becoming available after full/empty reference learning, and remove clearing active state and disabling BPEOL bits.
