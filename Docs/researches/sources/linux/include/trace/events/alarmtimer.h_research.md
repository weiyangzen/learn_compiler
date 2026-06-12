# Research: sources/linux/include/trace/events/alarmtimer.h

## Purpose
This header defines the `alarmtimer` trace system for alarm timer lifecycle events. It records suspend alarm decisions and alarm fire/start/cancel activity.

## Important APIs/Data Structures
It exports `ALARM_REALTIME`, `ALARM_BOOTTIME`, `ALARM_REALTIME_FREEZER`, and `ALARM_BOOTTIME_FREEZER` with `TRACE_DEFINE_ENUM()`. `show_alarm_type()` prints alarm type flags. The `alarm_class` event class is reused by `alarmtimer_fired`, `alarmtimer_start`, and `alarmtimer_cancel`; `alarmtimer_suspend` is conditionally compiled under `CONFIG_RTC_CLASS`.

## Control Flow
For suspend, callers provide an expiry time and alarm type flag, and the event records both. For normal alarm lifecycle events, callers pass `struct alarm *` and current time; the fast assignment stores the alarm pointer, type, expiry from `alarm->node.expires`, and current time.

## Dependencies
It includes `linux/alarmtimer.h`, `linux/rtc.h`, and `linux/tracepoint.h`. The suspend event depends on RTC class support.

## Integration Points
Alarm timer code uses these tracepoints to correlate wakeup scheduling, firing, cancellation, and suspend-time RTC programming under `alarmtimer:*`.

## Risks
The type printer treats enum values as bit positions, so callers must pass valid `enum alarmtimer_type` values. Event fields store `ktime_t` in signed 64-bit fields and assume compatible representation.

## Test/Build Signals
Signals include correct presence or absence of `alarmtimer_suspend` depending on `CONFIG_RTC_CLASS`, successful event class expansion, and trace output showing alarm pointer, type, expiry, and current timestamps.
