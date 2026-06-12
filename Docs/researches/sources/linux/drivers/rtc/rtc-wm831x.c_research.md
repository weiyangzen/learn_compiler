# Research: sources/linux/drivers/rtc/rtc-wm831x.c

## Purpose
This file implements the RTC driver for Wolfson WM831x PMICs. It exposes a 32-bit seconds counter, alarm support, wakeup behavior, and a small entropy contribution from the RTC write counter.

## Important APIs/Data Structures
- `struct wm831x_rtc` stores the parent WM831x device, registered RTC, and a software alarm-enabled bit.
- Register masks define RTC validity, synchronization busy state, alarm enable, periodic interrupt frequency, and trim bits.
- `wm831x_rtc_ops` provides time, alarm, and alarm IRQ callbacks.
- `WM831X_SET_TIME_RETRIES` and `WM831X_GET_TIME_RETRIES` bound polling and stable-read loops.

## Control Flow
Probe obtains the parent MFD state, records existing alarm enable state, enables wakeup, allocates/registers the RTC with `range_max = U32_MAX`, requests the alarm IRQ, and adds write-counter data to the randomness pool. Time reads first check `WM831X_RTC_VALID`, then read the two 16-bit time registers twice until the snapshots match, converting the combined 32-bit value with `rtc_time64_to_tm()`. Time writes split `rtc_tm_to_time64()` into two registers, poll the sync-busy bit, then re-read the RTC and reject updates that hardware did not accept. Alarm reads/writes use the two alarm registers as another 32-bit seconds value. Alarm enable/disable updates `WM831X_RTC_ALM_ENA` and the software `alarm_enabled` flag. PM hooks suppress or restore alarm enable depending on wakeup policy and hibernation phase.

## Dependencies
This driver depends on WM831x MFD register helpers (`wm831x_reg_read`, `wm831x_reg_write`, `wm831x_bulk_read`, `wm831x_set_bits`, `wm831x_irq`), RTC core, threaded IRQs, platform devices, PM hooks, and `add_device_randomness()`.

## Integration Points
The platform driver name and alias are `"wm831x-rtc"`. The parent MFD provides drvdata and IRQ translation. The RTC core sees standard alarm/time operations and exposes wakealarm when the device can wake.

## Risks
The set-time sync polling condition is subtle and hardware-specific; incorrect interpretation of `RTC_SYNC_BUSY` would produce false timeouts or premature verification. The driver depends on double-read stability rather than a latch. Time and alarm ranges are limited by a 32-bit seconds counter. Probe logs IRQ request failure but still returns success after RTC registration, so alarm functionality may be absent even though the RTC exists.

## Test/Build Signals
Build requires the WM831x MFD core and RTC support. Runtime signals include `RTC_VALID` acceptance, stable double-read behavior, successful set-time verification, alarm IRQ delivery through `wm831x_alm_irq()`, and PM wakealarm behavior across suspend/freeze/resume.
