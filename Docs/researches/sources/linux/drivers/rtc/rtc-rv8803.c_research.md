# Research: sources/linux/drivers/rtc/rtc-rv8803.c

## Purpose
This file implements an I2C RTC driver for Micro Crystal RV8803/RV8804 and Epson RX8803/RX8900 variants. It provides timekeeping, alarms, voltage-low reporting, one-byte NVRAM, wake IRQ integration, and RX8900 backup/trickle-related configuration bits.

## Important APIs and Data Structures
`struct rv8803_data` stores the I2C client, RTC device, flag mutex, cached control and backup bytes, alarm-invalid state, and variant type. `rv8803_rtc_ops` exposes time, alarm, and ioctl callbacks. Helper functions wrap SMBus byte/block accesses with retries to tolerate temporary NACK windows.

## Control Flow
Probe validates SMBus capabilities, allocates state, reads flags, warns on voltage/alarm conditions, allocates the RTC, requests an IRQ if present, configures wake IRQs, reads DT properties for RX8900 backup behavior, configures registers, registers the RTC, and registers one-byte NVRAM. Reads reject voltage-loss and alarm-corruption states, then bulk-read time, retrying around second 59 rollover. Setting time stops the clock, writes time, restarts it, and clears voltage flags after optional register reset. IRQ handling serializes flag/control updates, reports PF/AF/UF events, clears flags, and disables corresponding interrupt bits.

## Dependencies
The driver depends on I2C SMBus operations, RTC class APIs, BCD and bitfield helpers, IRQ threading, mutexes, PM wake IRQ helpers, OF/device properties, and RTC nvmem registration.

## Integration Points
`module_i2c_driver(rv8803_driver)` registers I2C and OF matches for Micro Crystal and Epson compatibles. `dev_pm_set_wake_irq()` and suspend/resume hooks integrate alarm IRQs with system wake. `devm_rtc_nvmem_register()` exposes the RAM byte.

## Risks
The device can NACK during a documented short window, so removing retry wrappers would reduce reliability. Alarm register corruption causes `alarm_invalid` and can force a full register reset on subsequent time set. RX8900-specific backup bits must not be applied to other variants. Cached `ctrl` state is updated under `flags_lock` and must stay synchronized with hardware.

## Test and Build Signals
Runtime checks should cover each ID/compatible variant, voltage-low ioctl behavior, time reads across second rollover, alarm programming and threaded IRQ delivery, wakeup-source behavior with and without IRQs, RX8900 DT properties, and one-byte nvmem read/write.
