# Research: sources/linux/drivers/rtc/rtc-spacemit-p1.c

## Purpose
This file implements the RTC driver for the SpacemiT P1 PMIC. It provides read and set time only, with alarm and update interrupt features explicitly disabled.

## Important APIs and Data Structures
`struct p1_rtc` stores the parent regmap and allocated RTC device. The time block is six consecutive byte registers containing seconds, minutes, hours, day, month, and year. `p1_rtc_class_ops` exposes `read_time` and `set_time`.

## Control Flow
Probe allocates private data, retrieves the parent regmap, allocates the RTC device, assigns operations, sets the supported range to 2000-2063, clears unsupported RTC features, and registers the device. `read_time()` checks `RTC_EN`, reads the six time registers, then repeats reads until two consecutive seconds values match or `RTC_READ_TRIES` expires. It converts day and year from the chip's zero-based encoding. `set_time()` converts Linux `rtc_time` fields to the chip's encoding, clears `RTC_EN`, bulk-writes all six registers, and re-enables the RTC.

## Dependencies
The driver depends on a PMIC parent regmap, platform device creation by the PMIC/MFD layer, regmap bulk access, and RTC core helpers. It registers with platform alias `spacemit-p1-rtc`.

## Integration Points
Its only external interface is the RTC class device under the PMIC platform child. It deliberately clears alarm and update interrupt feature bits so user space and RTC core do not expect unsupported functionality.

## Risks
The hardware documentation claims latching that the driver treats as unreliable; weakening the double-read loop can reintroduce inconsistent snapshots. If a bulk write fails after disabling `RTC_EN`, the driver intentionally leaves the RTC disabled. The year field is 6 bits from year 2000, so dates beyond 2063 are unsupported.

## Test and Build Signals
Build with the SpacemiT P1 PMIC parent and RTC driver enabled. Runtime checks should include reading while seconds roll over, set-time failure injection to confirm disabled-state behavior, feature-bit inspection showing no alarm/update interrupt support, and date boundary tests through 2063.
