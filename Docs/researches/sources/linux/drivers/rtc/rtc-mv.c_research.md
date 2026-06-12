# Research: sources/linux/drivers/rtc/rtc-mv.c

## Purpose
This driver supports RTC blocks in Marvell SoCs, exposing BCD calendar time and alarm functionality through the RTC subsystem.

## Important APIs/Data Structures
- `struct rtc_plat_data` stores the RTC device, MMIO base, IRQ, and optional clock.
- Register offset and bit macros describe packed time/date and alarm registers, alarm-valid bits, interrupt mask, and interrupt cause.
- `mv_rtc_ops` provides time, alarm, and alarm IRQ enable operations.
- `mv_rtc_interrupt()` clears alarm cause and reports `RTC_AF`.

## Control Flow
Probe maps MMIO, optionally enables a clock, rejects unsupported 12-hour mode, verifies the RTC is ticking by watching a known stuck value, gets the IRQ, allocates the RTC, optionally requests the shared IRQ, enables wakeup when IRQs are present, sets RTC range to 2000-2099, and registers. Time reads unpack BCD fields from two registers. Time writes pack BCD fields into time/date registers. Alarm writes support "valid" bits for individual fields and toggles interrupt masking based on `alm->enabled`.

## Dependencies
The driver depends on platform MMIO, optional clocks, OF compatible `marvell,orion-rtc`, RTC APIs, and shared IRQ support.

## Integration Points
Without a usable IRQ, alarm support is cleared from RTC features and `.alarm_irq_enable` returns `-EINVAL` to allow RTC-dev emulation paths. Runtime wake capability is only enabled when an IRQ is available.

## Risks
12-hour mode is unsupported and causes probe failure. Hardware that reads `0x01000000` and does not tick within one second is rejected. Alarm read validates decoded time with `rtc_valid_tm()`, so partially programmed wildcard alarms may read as invalid. The interrupt cause register macro name contains a typo (`CASUE`) but is used consistently.

## Test/Build Signals
Build with platform, OF, clock, and RTC support. Runtime tests should include 24-hour-mode detection, optional clock handling, read/write BCD conversion, alarm IRQ delivery, no-IRQ feature clearing, and remove-time clock disable/wakeup cleanup.
