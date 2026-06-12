# Research: sources/linux/include/linux/platform_data/bcm7038_wdt.h

## Purpose
Provides platform data for the BCM7038 watchdog timer clock selection.

## Important APIs/Data Structures
`struct bcm7038_wdt_platform_data` contains `const char *clk_name`.

## Control Flow
The watchdog driver reads `clk_name` during probe to acquire the appropriate clock.

## Dependencies
No external includes are required.

## Integration Points
Used by BCM7038 watchdog platform-device setup and the clock framework.

## Risks
An incorrect or missing clock name can prevent watchdog probe or cause wrong timeout calculations.

## Test/Build Signals
Build the watchdog driver and board data. Runtime tests should verify clock acquisition, watchdog start/stop, and timeout behavior.
