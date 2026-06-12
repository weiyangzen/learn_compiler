# Research: sources/linux/tools/testing/selftests/timers/rtcpie.c

## Purpose
This executable validates RTC periodic interrupt emulation by configuring RTC PIE rates and checking that blocking reads arrive within a loose timing bound.

## Important APIs and Data Structures
It uses `/dev/rtc0` by default or a command-line RTC path, `RTC_IRQP_READ`, `RTC_IRQP_SET`, `RTC_PIE_ON`, and `RTC_PIE_OFF` ioctls, plus `gettimeofday()`/`timersub()` to measure interrupt spacing.

## Control Flow
`main()` resolves the RTC device, skips if the default RTC is absent, opens it, stores the old periodic rate, iterates rates from 2 Hz through 64 Hz, enables PIE, reads 20 interrupts at each rate, checks each read latency against 110 percent of the target period, disables PIE, restores the old rate, and exits.

## Dependencies
It depends on Linux RTC ioctls from `<linux/rtc.h>`, device-node access, readable RTC periodic interrupts, and standard file/ioctl/syscall support.

## Integration Points
The file is a timers selftest for the RTC class driver periodic interrupt path, especially hrtimer-backed PIE behavior.

## Risks
Not all RTC devices support periodic IRQs or changing rates. Root may be needed for higher frequencies, and timing checks can be affected by scheduling latency or virtualized RTC behavior. The test restores rate in the normal path but exits early on many hard failures.

## Test/Build Signals
Successful completion prints progress for rates and `*** Test complete ***`. Missing default `/dev/rtc0` skips, `EINVAL` on IRQP read/set is treated as unsupported/fixed-rate, and ioctl/read/timing failures exit nonzero.
