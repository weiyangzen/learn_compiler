# Research: sources/linux/drivers/watchdog/of_xilinx_wdt.c

## Purpose
This file implements the watchdog-core driver for Xilinx axi/xps timebase watchdog devices. It controls two enable bits, performs a timebase self-test, computes timeout from device-tree interval and clock frequency, and supports clock-aware suspend/resume.

## Important APIs/data structures
`struct xwdt_device` contains the MMIO base, watchdog interval, spinlock, embedded watchdog device, and optional clock. `xilinx_wdt_ops` provides start, stop, and ping. `xwdt_selftest()` polls the timebase register to confirm that the timer increments.

## Control flow
Probe allocates state, maps MMIO, reads `xlnx,wdt-interval` and `xlnx,wdt-enable-once`, obtains a prepared clock or falls back to `clock-frequency`, computes timeout as two overflow periods, initializes the spinlock and driver data, enables the clock for self-test, disables it again, and registers the watchdog. Start enables the clock, clears prior status, sets enable bit 1, then writes enable bit 2. Stop clears both enable paths and disables the clock. Ping clears status bits to reload. PM suspend/ resume stop or start only if active.

## Dependencies
The driver depends on OF compatibles `xlnx,xps-timebase-wdt-1.00.a` and `1.01.a`, platform MMIO, optional clock framework, device-tree properties, spinlocks, and watchdog core.

## Integration points
`xlnx,wdt-enable-once` is mapped to watchdog nowayout policy. The clock can come from the common clock framework or legacy `clock-frequency`. Userspace uses standard watchdog core access.

## Risks
Timeout calculation uses `1 << wdt_interval`, so invalid large interval values could overflow a 32-bit shift. Clock framework absence is allowed, but missing `clock-frequency` leaves timeout at default zero unless platform data is valid enough. Start and stop use `clk_enable()`/`clk_disable()` because probe used `devm_clk_get_prepared()`, so prepare state is separated from enable state.

## Test/build signals
Build signals include OF, clock, and watchdog-core support. Runtime signals include self-test success, correct timeout print, enable-bit sequencing, keepalive status clearing, and suspend/resume preserving an active watchdog without leaking clock enables.
