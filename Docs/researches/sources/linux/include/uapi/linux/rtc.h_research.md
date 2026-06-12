# Research: sources/linux/include/uapi/linux/rtc.h

## Purpose
`rtc.h` defines the userspace ABI for real-time clock devices. It covers calendar time, alarms, periodic interrupts, update interrupts, epoch handling, parameter get/set operations, and programmable wake alarms.

## Important APIs/Data Structures
`struct rtc_time` mirrors broken-down calendar time fields. `struct rtc_wkalrm` combines enable/pending flags with an alarm time. `struct rtc_pll_info` represents PLL correction parameters. `struct rtc_param` is the generic indexed parameter container. Ioctls include time and alarm read/set operations, interrupt enable/disable controls, periodic IRQ frequency controls, epoch read/set, wake alarm read/set, PLL access, and parameter get/set calls. Feature and parameter constants describe alarm support, correction support, backup switch mode, and other RTC capabilities.

## Control Flow
Userspace opens `/dev/rtc*`, reads or sets `rtc_time`, configures alarms or periodic interrupts, and blocks/polls/reads interrupt events from the device. The kernel driver translates ioctls to hardware register accesses and reports alarm/update/periodic events back through the character device.

## Dependencies
The header depends on Linux fixed-width types and ioctl definitions. Its structures must remain usable by 32-bit and 64-bit userspace and by many hardware-specific RTC drivers.

## Integration Points
It integrates system time tools, suspend/resume wake alarm setup, embedded board management, hardware clock utilities, and RTC class drivers.

## Risks
Calendar fields follow C `struct tm` conventions, so month/year normalization can be misread by callers. Timezone and UTC policy are outside the ABI and can cause userspace confusion. Alarm capability varies by hardware, and ioctl compatibility is sensitive for fields that cross 32/64-bit boundaries.

## Test/Build Signals
Signals include UAPI compilation, `hwclock`-style read/set tests, wakealarm sysfs and ioctl consistency, periodic IRQ frequency validation, invalid date rejection, and suspend wake tests on hardware that supports alarms.

