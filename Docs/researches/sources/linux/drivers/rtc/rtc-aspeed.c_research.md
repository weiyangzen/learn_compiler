# Research: sources/linux/drivers/rtc/rtc-aspeed.c

## Purpose
`rtc-aspeed.c` provides a minimal RTC driver for ASPEED AST2400/AST2500/AST2600 SoCs. It supports reading and setting calendar time from two packed MMIO registers and enabling the RTC after programming.

## Important APIs And Data Structures
- `struct aspeed_rtc` holds the MMIO base.
- Registers are `RTC_TIME`, `RTC_YEAR`, and `RTC_CTRL`.
- `RTC_UNLOCK` permits writes and `RTC_ENABLE` controls whether reads are valid.
- `aspeed_rtc_ops` implements only read_time and set_time.

## Control Flow
Probe allocates private data, maps the MMIO resource, allocates an RTC, stores driver data, sets operations and a 1900-3199 range, and registers the device. Reads fail if `RTC_ENABLE` is clear, then read year/time with a year-register stability loop and decode day/hour/min/sec/month/century/year fields. Set time packs day/hour/min/sec and month/year/century fields, sets `RTC_UNLOCK`, writes both registers, then writes control with `RTC_ENABLE` set and unlock cleared.

## Dependencies
- MMIO I/O helpers, platform resources, OF matching, and RTC core.
- ASPEED-specific packed register layout.

## Integration Points
- OF compatibles `"aspeed,ast2400-rtc"`, `"aspeed,ast2500-rtc"`, and `"aspeed,ast2600-rtc"`.
- No alarm, wakeup, or offset support is exposed.
- Range metadata allows dates from 1900 through 3199.

## Risks
- No locking is used around read/write register sequences; callers rely on RTC core serialization for set operations.
- Reads are invalid until a time has been programmed and the enable bit set.
- Only `RTC_YEAR` is used for stability detection; changes during `RTC_TIME` read are indirectly handled by the year reread loop.
- No IRQ/alarm support despite hardware possibly having other capabilities.

## Test/Build Signals
- Build requires OF platform and RTC support.
- Runtime signals are limited to debug logs for disabled RTC and read time.
- Tests should cover disabled-read failure, set/read round trip, century/year packing, and range endpoints.
