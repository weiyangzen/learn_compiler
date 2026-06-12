# Research: sources/linux/include/trace/events/rtc.h

## Purpose
Defines the `rtc` trace system for RTC time/alarm reads and writes, IRQ frequency/state, alarm IRQ enable, offset operations, and RTC timer lifecycle.

## Important APIs/Data Structures
`rtc_time_alarm_class` backs `rtc_set_time`, `rtc_read_time`, `rtc_set_alarm`, and `rtc_read_alarm`. Standalone IRQ events record frequency/state/alarm enable. `rtc_offset_class` backs set/read offset, and `rtc_timer_class` backs timer enqueue, dequeue, and fired events.

## Control Flow
RTC framework and drivers emit events around time/alarm operations, IRQ configuration, offset adjustment, and timer queue changes. Trace fields snapshot `struct rtc_time`, enabled/pending flags, frequencies, offsets, and timer expiry/period data.

## Dependencies
Includes `linux/rtc.h` and `linux/tracepoint.h`.

## Integration Points
RTC debugging tools can enable `rtc:*` events to follow hardware clock reads/writes, alarm programming, periodic IRQ configuration, and framework timer behavior.

## Risks
Time/alarm traces expose system and hardware-clock scheduling information. Driver differences can affect which operations emit events. Timer events require correlation with alarm IRQs to diagnose missed wakeups.

## Test/Build Signals
Build validates RTC structure access. Runtime signals are time/alarm read/write traces from `hwclock`, alarm tests, or RTC wakeup workflows.
