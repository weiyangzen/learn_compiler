# Research: sources/linux/tools/testing/selftests/rtc/rtctest.c

## Purpose
Exercises RTC device read, update interrupt, select, and alarm behavior through `/dev/rtc0` or a user-specified RTC device.

## Important APIs/Data Structures
Important structures are the `rtc` fixture with an fd, `enum rtc_alarm_state`, `struct rtc_time`, `struct rtc_wkalrm`, and `struct rtc_param`. Helpers include `rtc_time_to_timestamp()`, `nanosleep_with_retries()`, and `get_rtc_alarm_state()`.

## Control Flow
Setup opens the RTC device for each fixture. Tests read current time, loop-read for monotonic one-second progression, enable update interrupts for blocking read and select, program `RTC_ALM_SET` and `RTC_WKALM_SET` alarms with second or minute granularity, wait through `select`, read event data, and compare RTC time to expected alarm time. Main parses optional device path and skips if inaccessible.

## Dependencies
Depends on `linux/rtc.h`, ioctl constants such as `RTC_RD_TIME`, `RTC_UIE_ON`, `RTC_AIE_ON`, `RTC_ALM_SET`, `RTC_WKALM_SET`, select/read system calls, and `kselftest_harness.h`.

## Integration Points
Integrates with the rtc selftest makefile and can be run against alternate RTC nodes for device-driver validation.

## Risks
Alarm tests are timing-sensitive and hardware-dependent; minute-granularity devices skip some coverage. The code casts between `struct rtc_time` and `struct tm`, which depends on layout compatibility used by Linux RTC APIs.

## Test/Build Signals
Pass, fail, and skip are emitted by kselftest harness. Build requires RTC UAPI headers; runtime requires readable RTC device and optional alarm/update interrupt support.
