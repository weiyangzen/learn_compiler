# Research: sources/linux/drivers/watchdog/visconti_wdt.c

## Purpose
This platform driver supports Toshiba Visconti watchdog hardware. It programs count, min, max, control, command, and divisor registers and provides start, stop, ping, timeleft, and timeout operations.

## Important APIs/data structures
`struct visconti_wdt_priv` stores the watchdog device, mapped base, and calculated divisor. Constants define a target watchdog frequency of 2 MHz and command values `WDT_CMD_CLEAR` and `WDT_CMD_START_STOP`. Operations are `visconti_wdt_start()`, `visconti_wdt_stop()`, `visconti_wdt_ping()`, `visconti_wdt_get_timeleft()`, and `visconti_wdt_set_timeout()`.

## Control flow
Probe allocates state, maps MMIO, enables the clock, validates clock rate, computes the divisor, initializes watchdog limits/default, applies nowayout and stop-on-unregister, applies firmware timeout, and registers with devm. Start writes divisor/min/max/control and start command. Ping clears the counter. Timeout changes clear the counter first, then update max.

## Dependencies
The driver depends on platform MMIO resources, clocks, OF matching, and watchdog core.

## Integration points
It matches `toshiba,visconti-wdt` and uses `devm_watchdog_register_device()`. `watchdog_stop_on_unregister()` ensures detach stops the watchdog when possible.

## Risks
Timeout calculations multiply seconds by 2 MHz into `u32`, so the max timeout is bounded to avoid overflow. Divisor calculation truncates `clk_freq / 2MHz`; non-multiple clock rates may affect actual timing. The module author string appears to miss a closing angle bracket in metadata.

## Test/build signals
Build should validate clock and OF APIs. Runtime tests should cover zero clock rate, non-integer divisors, timeout max boundary, start/stop command writes, timeleft conversion, and timeout changes while active.
