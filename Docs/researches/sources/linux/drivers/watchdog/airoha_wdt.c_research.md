# Research: sources/linux/drivers/watchdog/airoha_wdt.c

## Purpose
This driver supports the watchdog timer embedded in Airoha EN7581 SoCs. It uses timer3 watchdog registers, with the watchdog clock derived as half of the enabled bus clock.

## Important APIs/Data Structures
`struct airoha_wdt_desc` contains the `struct watchdog_device`, MMIO base, and watchdog frequency. Operations are `airoha_wdt_start()`, `airoha_wdt_stop()`, `airoha_wdt_ping()`, `airoha_wdt_set_timeout()`, and `airoha_wdt_get_timeleft()`. `heartbeat` and `nowayout` are module parameters.

## Control Flow
Probe allocates driver state, maps the register resource, enables the `"bus"` clock, computes `wdt_freq`, initializes the watchdog device, sets `max_timeout` from the 32-bit timer load field, applies nowayout, and registers with the watchdog core. Start enables timer and watchdog bits, enables interrupt signalling, and writes the load value. Ping sets the reload bit. Changing timeout while active restarts the hardware. Suspend stops an active watchdog; resume restarts and pings it.

## Dependencies
The file depends on platform devices, devicetree match `"airoha,en7581-wdt"`, MMIO access, clock APIs, bitfield helpers, and watchdog core registration.

## Integration Points
It is selected by `AIROHA_WATCHDOG` and built as `airoha_wdt.o`. Runtime integration is through the watchdog core and devicetree resource/clock binding.

## Risks
The derived watchdog frequency assumes half the bus clock; a wrong clock rate changes all timeout calculations. `airoha_wdt_stop()` uses bit clearing against both enable bits, so register semantics are important. Suspend stops the watchdog if active, so platform power-management expectations must match system policy.

## Test/Build Signals
Build signals include `CONFIG_AIROHA_WATCHDOG` selecting `WATCHDOG_CORE`. Runtime signals include successful bus clock enable, correct `max_timeout`, start writing `TIMER_CTRL` and `WDT_TIMER_LOAD_VALUE`, get-timeleft decreasing based on `WDT_TIMER_CUR_VALUE`, and suspend/resume preserving active watchdog behavior.
