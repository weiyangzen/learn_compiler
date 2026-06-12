# Research: sources/linux/drivers/rtc/rtc-cros-ec.c

## Purpose
`rtc-cros-ec.c` exposes the ChromeOS Embedded Controller RTC through the Linux RTC class. It translates EC host commands for absolute time and relative alarms into standard RTC time, alarm, wake, and IRQ event semantics.

## Important APIs/Data Structures
`struct cros_ec_rtc` stores the EC device, RTC device, EC event notifier, and a saved absolute alarm value used when interrupts are disabled. Host command helpers `cros_ec_rtc_get()` and `cros_ec_rtc_set()` wrap `EC_CMD_RTC_GET_VALUE`, `EC_CMD_RTC_SET_VALUE`, `EC_CMD_RTC_GET_ALARM`, and `EC_CMD_RTC_SET_ALARM`. `cros_ec_rtc_ops` implements the RTC callbacks.

## Control Flow
Probe gets the parent `cros_ec_device`, reads initial time to verify command support, enables wakeup, allocates/registers an RTC with `range_max = U32_MAX`, probes alarm range by trying a two-day alarm, clears it, and registers an EC notifier. Time reads and writes convert between EC seconds and `rtc_time`. Alarm reads combine current EC time with the EC's relative alarm offset. Alarm writes reject past/out-of-range absolute times, convert to a relative offset, or send `EC_RTC_ALARM_CLEAR` when disabled. EC RTC host events call `rtc_update_irq()`.

## Dependencies
The file depends on ChromeOS EC protocol/data structures, platform devices, blocking notifier chains, RTC framework, wakeup PM, and EC host-event delivery.

## Integration Points
It binds platform id `cros-ec-rtc`. The parent EC MFD provides command transport and the shared event notifier. Suspend/resume enables or disables wake on the parent EC IRQ when the RTC device may wake the system.

## Risks
The EC alarm interface is relative while Linux RTC alarms are absolute, so reads/writes race with time advancing. `saved_alarm` restoration can clear alarms that are now in the past. Older ECs may only support alarms under 24 hours, detected by a trial command. EC `-EINVAL` from too-far future alarms is remapped to `-ERANGE`, so error semantics depend on firmware behavior.

## Test/Build Signals
Build requires ChromeOS EC platform data/protocol and RTC support. Runtime validation should include EC command success, time set/read round trips, alarm clear/restore paths, notifier-generated alarm IRQs, 24-hour alarm limit detection on older ECs, and wake behavior through the EC IRQ.
