# Research: sources/linux/arch/um/drivers/rtc_kern.c

## Purpose
Kernel-side RTC class driver for UML. It exposes a fake wake-capable RTC that can schedule resume events even in time-travel mode.

## Important APIs/data structures
Key routines are `uml_rtc_read_time`, `uml_rtc_read_alarm`, `uml_rtc_alarm_irq_enable`, `uml_rtc_set_alarm`, `uml_rtc_interrupt`, `uml_rtc_probe`, and the `uml_rtc_ops` table.

## Control flow
Probe starts the host-side RTC source and allocates a `struct rtc_device`. Alarm updates route through `uml_rtc_alarm_irq_enable`, which either programs a timerfd via `rtc_user.c` in normal mode or schedules a time-travel event in virtual time mode. Alarm delivery reads and clears the event fd, wakes the system, and reports `RTC_IRQF | RTC_AF` to the RTC core.

## Dependencies
Depends on `rtc_user.c`, `os.h`, the kernel RTC class, platform-device infrastructure, and optional time-travel helpers.

## Integration points
Enabled by `CONFIG_UML_RTC` and tied to suspend/wakeup support for UML guests.

## Risks
Alarm enable/disable logic crosses two timing models and uses shared global state. Incorrect delta calculations or missing cleanup can leave stale alarms or broken wake events.

## Test/build signals
Signals are successful `uml-rtc` platform device registration, working `rtcwake` behavior, and alarm delivery in both real-time and time-travel modes.
