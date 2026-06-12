# Research: sources/linux/drivers/rtc/rtc-ntxec.c

## Purpose
This driver exposes the RTC inside the Netronix embedded controller used in some e-book readers. It supports basic time read/write through the RTC class.

## Important APIs/Data Structures
- `struct ntxec_rtc` stores the platform device and parent EC pointer.
- Register constants define write-only individual date/time fields and read-only packed fields.
- `ntxec_rtc_ops` provides `.read_time` and `.set_time`.
- `ntxec_reg8()` from the parent EC API is used to format register writes.

## Control Flow
Probe inherits the OF node from the parent EC, allocates private state, stores the parent EC from driver data, allocates an RTC, sets ops and range, and registers. Time reads fetch packed minute/second, day/hour, and year/month registers, then reread minute/second; if minute or second changed, the entire read is retried for consistency. Time writes use `regmap_multi_reg_write()` and deliberately set seconds to zero before writing larger fields, then writes the final seconds value last.

## Dependencies
The driver depends on the parent Netronix EC MFD, its regmap, `ntxec_reg8()`, platform device registration, and RTC core APIs.

## Integration Points
The driver is bound as platform alias `ntxec-rtc` and uses the parent EC regmap for all hardware access. The RTC range is 2000 through 2255.

## Risks
There is no alarm or IRQ support. The read retry loop has no explicit retry limit, although it should normally complete after a stable minute/second pair. The driver assumes parent EC register values are binary rather than BCD. Write ordering mitigates overflow but does not lock out concurrent EC-side time changes.

## Test/Build Signals
Build with the Netronix EC MFD, regmap, platform, and RTC support. Runtime checks should include stable repeated reads across second boundaries, full time set/readback, parent regmap error propagation, and feature reporting that shows no alarm capability.
