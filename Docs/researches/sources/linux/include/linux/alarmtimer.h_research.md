# Research: sources/linux/include/linux/alarmtimer.h

## Purpose
This header defines the alarmtimer interface, which schedules wakeup-capable alarms based on realtime or boottime clocks.

## Important APIs/Data Structures
`enum alarmtimer_type` selects realtime, boottime, or trace-only freezer variants. `struct alarm` combines a timerqueue node, hrtimer, callback, type, state, and user data. APIs initialize, start, restart, cancel, forward, query remaining time, and retrieve the backing RTC device when available.

## Control Flow
Callers initialize an alarm with type and callback, start it at absolute or relative time, and the alarmtimer core schedules hrtimer/RTC wakeup behavior. Forward helpers advance periodic alarms. Cancel helpers stop pending alarms.

## Dependencies
It depends on time, hrtimer, timerqueue, RTC class config, and callback implementations outside this header.

## Integration Points
POSIX alarm timers, Android alarmtimer users, suspend wakeup paths, and RTC-backed wake scheduling use this API.

## Risks
Realtime versus boottime semantics differ around suspend and wall-clock changes. Cancellation races must be handled by callers according to return values.

## Test/Build Signals
Signals include alarm expiry timing, wake-from-suspend behavior, cancel/restart races, and RTC-class enabled/disabled builds.
