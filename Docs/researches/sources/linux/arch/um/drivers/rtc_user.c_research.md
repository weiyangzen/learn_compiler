# Research: sources/linux/arch/um/drivers/rtc_user.c

## Purpose
Host-side fd and timer plumbing for the UML RTC driver.

## Important APIs/data structures
Implements `uml_rtc_start`, `uml_rtc_enable_alarm`, `uml_rtc_disable_alarm`, `uml_rtc_stop`, and `uml_rtc_send_timetravel_alarm`.

## Control flow
Normal mode creates a `timerfd`, marks SIGIO quirks, and registers it for async notification. Time-travel mode instead creates a pipe and lets `uml_rtc_send_timetravel_alarm` synthesize the readiness event by writing a counter value.

## Dependencies
Depends on `rtc.h`, host timerfd or pipe APIs, and `os.h` signal/fd wrappers.

## Integration points
Called only by `rtc_kern.c` within this subset, but it carries the platform-specific wakeup mechanics.

## Risks
Cleanup differs between timerfd and pipe modes; mixing the two paths incorrectly would leak fds or leave SIGIO registration active.

## Test/build signals
Signals are readable alarm fds, successful timer programming, and proper teardown when the RTC device is removed.
