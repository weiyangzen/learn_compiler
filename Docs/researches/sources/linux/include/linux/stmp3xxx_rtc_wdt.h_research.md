# Research: sources/linux/include/linux/stmp3xxx_rtc_wdt.h

## Purpose
This header defines platform data for the STMP3xxx RTC watchdog integration.

## Important APIs/Data Structures
The key data structure is `struct stmp3xxx_wdt_pdata`, containing watchdog timer rate and a `wdt_set_timeout` callback.

## Control Flow
There is no runtime implementation here. Platform code provides the data structure, and the watchdog/RTC driver calls the timeout callback to program hardware-specific timeout values.

## Dependencies
It depends on platform data consumers in the STMP3xxx RTC/watchdog driver and basic integer/function-pointer support.

## Integration Points
This header connects board or parent RTC code with a watchdog implementation that needs a hardware timeout programming callback.

## Risks
Risks include a missing or invalid `wdt_set_timeout` callback, incorrect timer rate units, and lifetime issues if platform data disappears while the watchdog uses it.

## Test/Build Signals
Signals include STMP3xxx RTC/watchdog builds, watchdog timeout programming tests, probe error handling for missing callbacks, and board-level reset/watchdog behavior.
