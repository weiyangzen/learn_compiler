# Research: sources/linux/drivers/rtc/rtc-da9052.c

## Purpose
`rtc-da9052.c` provides RTC support for the Dialog DA9052 PMIC. It reads and writes PMIC counter registers, configures PMIC alarm registers, and reports alarm interrupts through the RTC class.

## Important APIs/Data Structures
`struct da9052_rtc` stores the RTC device and parent `struct da9052`. Important helpers are `da9052_rtc_enable_alarm()`, `da9052_read_alarm()`, `da9052_set_alarm()`, `da9052_rtc_get_alarm_status()`, and RTC callbacks in `da9052_rtc_ops`.

## Control Flow
Probe gets the parent PMIC, configures backup battery charging, disables tick wake, enables wakeup, allocates/registers an RTC with 2000-2063 range, and requests the PMIC alarm IRQ. Time reads perform repeated group reads until two consecutive snapshots match, avoiding unstable counter reads. Time writes validate the six-bit 2000-2063 year range and group-write seconds through year. Alarm writes disable the alarm, round nonzero seconds up to the next minute because hardware alarm seconds are fixed at zero, program minute/hour/day/month/year, and re-enable the alarm.

## Dependencies
The driver depends on the DA9052 MFD API (`da9052_reg_*`, group read/write, and PMIC IRQ request), RTC core, platform devices, delay/sleep helpers, and DA9052 register masks.

## Integration Points
It binds platform device `da9052-rtc` and module alias `platform:da9052-rtc`. The parent DA9052 MFD supplies register access and alarm IRQ routing. `device_init_wakeup()` allows the alarm to participate in PM wake policy.

## Risks
Alarm seconds are unsupported; the driver mutates requested alarm time to a minute boundary and uses `BUG_ON()` if seconds remain nonzero. The repeated read loop can fail under persistent counter changes or bus errors. Probe registers the RTC before requesting the PMIC IRQ, so alarm functionality depends on a late step. Battery charging setup is hardcoded to `0xFE`.

## Test/Build Signals
Build requires DA9052 MFD headers and RTC/platform support. Runtime validation should cover stable time reads, 2000-2063 range rejection, minute-rounded alarm programming, PMIC alarm IRQ delivery, tick wake disabled, and backup battery charge setup success.
