# Research: sources/linux/drivers/rtc/rtc-rx8025.c

## Purpose
This file implements an I2C RTC driver for Epson RX-8025 and RX-8035 devices. It supports timekeeping, minute-resolution daily alarms, oscillator validity checks, offset calibration, IRQ handling, and a deprecated sysfs clock-adjust attribute.

## Important APIs and Data Structures
`struct rx8025_data` stores the RTC device, model, cached control register, and 24-hour mode. `rx8025_rtc_ops` provides time, alarm, alarm IRQ enable, and offset operations. `enum rx_model` distinguishes RX-8025 from RX-8035 because oscillator-stop polarity and 12/24-hour mode location differ.

## Control Flow
Probe validates SMBus capabilities, allocates state, records the matched model, initializes the client state, allocates and configures the RTC, optionally requests a threaded IRQ, adds the sysfs attribute group, and registers the RTC. Time reads call `rx8025_check_validity()` to reject power-on reset or oscillator stop before bulk-reading BCD registers. Time set writes BCD time and resets validity flags. Alarm set disables `DALE` if active, writes minute/hour, and reenables if requested. IRQ handling checks oscillator status, reports periodic and alarm events, and disables daily alarm after AF.

## Dependencies
The driver depends on I2C SMBus byte/block support, RTC class APIs, BCD conversion, kstrtox for sysfs parsing, and IRQ handling.

## Integration Points
`module_i2c_driver(rx8025_driver)` registers IDs for `rx8025` and `rx8035`. `rtc_add_group()` exposes `clock_adjust_ppb`, while RTC offset callbacks provide the preferred calibration interface. The driver sets minute alarm resolution and clears update-interrupt support.

## Risks
RX-8025 and RX-8035 have opposite oscillator-stop polarity, so model detection is critical. The IRQ handler appears to mask status with `RX8025_BIT_CTRL2_DAFG` in the alarm path rather than clearing it, making alarm flag behavior sensitive to hardware write semantics. The deprecated sysfs attribute reverses sign relative to the RTC offset API. Read-only bits are written as zero in `set_time`, noted by a source comment.

## Test and Build Signals
Runtime tests should cover both models, oscillator-stop and power-on-reset rejection, validity clearing after set-time, minute alarm programming and IRQ delivery, offset read/write bounds, and sysfs `clock_adjust_ppb` compatibility.
