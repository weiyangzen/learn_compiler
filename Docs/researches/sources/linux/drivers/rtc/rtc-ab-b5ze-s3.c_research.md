# Research: sources/linux/drivers/rtc/rtc-ab-b5ze-s3.c

## Purpose
`rtc-ab-b5ze-s3.c` supports the Abracon AB-RTCMC-32.768kHz-B5ZE-S3 I2C RTC/alarm chip. It handles BCD timekeeping, month-limited alarms, a short-range Timer A fallback for sub-minute alarms, battery-low reporting, wake IRQs, and startup chip setup.

## Important APIs And Data Structures
- `struct abb5zes3_rtc_data` stores the RTC device, regmap, IRQ number, battery-low state, and whether the current alarm uses Timer A.
- Register sections cover control/status, RTC time, alarm fields, clockout, Timer A, and Timer B.
- `rtc_ops` implements read/set time, read/set alarm, and alarm IRQ enable.
- Internal helpers split alarm handling into `_abb5zes3_rtc_set_alarm()`, `_abb5zes3_rtc_set_timer()`, `_abb5zes3_rtc_read_alarm()`, and `_abb5zes3_rtc_read_timer()`.

## Control Flow
Probe validates fixed zero bits across the chip register map, initializes regmap and private data, runs `abb5zes3_rtc_check_setup()`, allocates the RTC, optionally requests the shared threaded IRQ, enables wakeup, enables battery-low IRQ if safe, sets the supported range to 2000-2099, and registers the RTC.

Time reads bulk-read control and RTC registers, reject oscillator-integrity failures with `-ENODATA`, decode BCD, and handle 12-hour mode. Time writes store seven BCD fields in 24-hour mode and clear the oscillator failure bit through the seconds register. Alarm setup first disables both normal alarm and Timer A interrupts, then uses Timer A when the requested enabled alarm is within 240 seconds; otherwise it writes minute/hour/date alarm registers and enforces the chip's one-month future limit.

The IRQ handler reads the control section once, reports battery-low conditions, handles normal alarm flags by clearing/disabling the alarm, handles Timer A expiry by disabling timer interrupt and clearing `timer_alarm`, and reports `RTC_IRQF | RTC_AF` to the core.

## Dependencies
- I2C functionality for plain I2C, SMBus byte, and block transfers.
- Regmap, BCD helpers, OF matching, threaded interrupts, and RTC core.
- Wake IRQ support through `device_init_wakeup()`, `enable_irq_wake()`, and `disable_irq_wake()`.

## Integration Points
- Device tree compatible `"abracon,abb5zes3"` and I2C id `"abb5zes3"`.
- The core `interface.c` supplies longer-term one-shot behavior; this driver maps hardware limitations into either calendar alarm or short watchdog timer.
- Battery-low events are logged by the driver rather than surfaced as RTC voltage-low ioctls.

## Risks
- The driver has two alarm mechanisms sharing state; losing `timer_alarm` consistency can make reads or IRQ enables touch the wrong hardware path.
- Normal alarms have minute resolution and only month/day fields, so date reconstruction and month rollover are delicate.
- Setup disables clock output and timer functions; board designs relying on defaults would be affected.
- Battery-low status cannot be cleared until the battery is replaced, so the driver disables that IRQ to avoid storms.

## Test/Build Signals
- Build requires I2C, regmap, and RTC support.
- Runtime signals include chip-validation failure, oscillator-integrity errors, battery-low logs, and IRQ setup messages.
- Tests should cover 12/24-hour reads, oscillator failure, sub-240-second alarm via Timer A, longer alarm via calendar registers, one-month limit rejection, battery-low IRQ handling, and suspend wake.
