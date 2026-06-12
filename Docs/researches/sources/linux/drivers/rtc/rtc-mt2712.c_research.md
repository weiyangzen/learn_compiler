# Research: sources/linux/drivers/rtc/rtc-mt2712.c

## Purpose
This driver supports the MediaTek MT2712 SoC RTC block. It provides calendar time, full-date alarms, power-loss detection through power keys, and wake-capable alarm IRQs.

## Important APIs/Data Structures
- `struct mt2712_rtc` stores the RTC device, MMIO base, IRQ number, wake state, and power-loss flag.
- Register constants define BBPU, IRQ, time-counter, alarm, power-key, protection, and write-trigger registers.
- `mt2712_rtc_ops` implements time and alarm RTC operations.
- `mt2712_rtc_write_trigger()` and `mt2712_rtc_writeif_unlock()` handle write synchronization and protection unlock.

## Control Flow
Probe allocates state, maps MMIO, initializes hardware, gets the IRQ, stores driver data, allocates the RTC, requests a threaded low-triggered IRQ, enables device wakeup, sets RTC ops and the 2000-2127 range, and registers the device. Hardware init writes BBPU and control defaults, checks `POWERKEY1/2` to flag lost power, then sets keys and unlocks writes. Reads loop until seconds are stable and fail with `-EINVAL` after detected power loss. Writes update all time registers, trigger hardware synchronization, and clear the power-loss flag. Alarm setup writes all alarm fields, masks day-of-week matching, triggers, and enables or disables the alarm IRQ.

## Dependencies
The driver depends on platform MMIO/IRQ resources, OF compatible `mediatek,mt2712-rtc`, threaded IRQ support, and PM sleep wake IRQ handling.

## Integration Points
The RTC core receives alarm-capable operations and a fixed timestamp range. System suspend/resume calls enable or disable IRQ wake when the device may wake the system.

## Risks
Write-trigger timeout logs an error but returns void, so callers do not see synchronization failure. The IRQ thread reads alarm status but does not explicitly clear the alarm status in the shown handler, relying on hardware or write-trigger side effects may need confirmation. Lost-power state causes reads to fail until a successful time set.

## Test/Build Signals
Build with platform, RTC, IRQ, and PM sleep support. Runtime checks should include power-key initialization logs, read failure after simulated power loss, read success after setting time, alarm delivery, and suspend wake behavior.
