# Research: sources/linux/drivers/rtc/rtc-au1xxx.c

## Purpose
`rtc-au1xxx.c` exposes the Au1xxx Time-Of-Year counter as a simple RTC. It relies on board/bootloader setup of the 32.768 kHz counters and provides only read/set time operations.

## Important APIs And Data Structures
- `CNTR_OK` checks counter enable and 32 kHz clock-detected bits.
- `au1xtoy_rtc_ops` implements `.read_time` and `.set_time`.
- Hardware access is through `alchemy_rdsys()` and `alchemy_wrsys()` to `AU1000_SYS_TOYREAD`, `AU1000_SYS_TOYWRITE`, `AU1000_SYS_TOYTRIM`, and `AU1000_SYS_CNTRCTRL`.

## Control Flow
Probe checks that counters are enabled and the 32 kHz clock is detected, programs the TOY trim register to 32767 for a 1 Hz tick if needed, waits until counter writes are allowed, allocates the RTC, sets range to `U32_MAX`, and registers it. Read time reads the TOY counter and converts seconds to `rtc_time`. Set time writes seconds to the TOY write register and waits until the pending counter write completes.

## Dependencies
- Au1xxx platform system register APIs and constants from `asm/mach-au1x00/au1000.h`.
- RTC core registration and conversion helpers.
- Platform driver probe-only registration.

## Integration Points
- Platform alias `"rtc-au1xxx"` and driver name `"rtc-au1xxx"`.
- Uses counter0, which continues through sleep/powerdown according to file comments.
- Does not expose alarms, interrupts, or wake configuration.

## Risks
- Probe can wait up to a large software timeout for trim access, and set_time can wait up to the documented six seconds for counter write completion.
- No check validates the actual clock rate beyond status bits because that would be slow.
- Time range is limited to 32-bit seconds.
- Driver assumes bootloader/board code already configured and enabled counters.

## Test/Build Signals
- Build requires the MIPS Au1xxx platform headers.
- Runtime signals include `"counters not working"` and `"timeout waiting for access"`.
- Tests should cover trim programming, set_time wait behavior, read/set round trip, missing clock status, and `U32_MAX` boundary.
