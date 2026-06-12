# Research: sources/linux/drivers/rtc/rtc-rc5t619.c

## Purpose
This platform driver supports the RTC in Ricoh/RN5T618-family RC5T619 PMICs. It provides timekeeping, alarm support, power-on setup, periodic-function disabling, 12/24-hour conversion, and optional interrupt wake support through the parent IRQ domain.

## Important APIs/data structures
`struct rc5t619_rtc` stores the IRQ, RTC device, and parent `rn5t618` pointer. `rc5t619_rtc_ops` provides time, alarm, and alarm IRQ enable operations. Helper functions convert 12-hour BCD with PM flag to/from 24-hour Linux time. Control bits track alarm enable, 24-hour mode, PON state, alarm status, and periodic flags.

## Control flow
Probe stores the parent PMIC pointer, resolves the RTC IRQ from the parent's regmap IRQ data when available, reads CTRL2, disables periodic functions, clears alarm status after power-on, allocates the RTC, sets range 1900-2099, requests the threaded IRQ and enables wake if available, or disables alarms if not, then registers the RTC. Reads reject PON state, read CTRL1 to determine 12/24-hour mode, bulk-read seven time registers, decode BCD, and apply century flag. Sets perform one-time PON setup if needed, preserve 12/24-hour mode, encode fields and century flag, and bulk-write. Alarm programming disables alarm, rejects missing IRQ, returns early for disabled alarms, writes alarm fields, sets day extension bit, and re-enables.

## Dependencies
The driver depends on the RN5T618 MFD parent, regmap, regmap IRQ domain, platform bus, RTC core, BCD helpers, and threaded IRQ handling.

## Integration points
The platform ID is `rc5t619-rtc`. Parent integration is through `dev_get_drvdata(pdev->dev.parent)` and `regmap_irq_get_virq()`. The RTC interrupt maps to `RN5T618_IRQ_RTC`; wake is enabled directly with `enable_irq_wake()`.

## Risks
`rc5t619_rtc_set_alarm()` mutates `alrm->time.tm_mon` by incrementing it in place, which can surprise callers if the structure is reused. Missing IRQ disables alarm functionality and causes set_alarm with enabled alarms to fail. PON state makes reads invalid until setup and time set happen. Century handling depends on the month flag and supports only 1900-2099 as registered.

## Test/build signals
Build coverage requires RN5T618 MFD headers, platform, regmap IRQ, and RTC support. Runtime signals include periodic disable success, PON setup after power loss, 12-hour and 24-hour conversions, alarm IRQ flag clearing, disabled-IRQ alarm behavior, and range enforcement.
