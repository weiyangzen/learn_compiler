# Research: sources/linux/drivers/watchdog/imx7ulp_wdt.c

## Purpose
NXP i.MX7ULP/i.MX8ULP/i.MX93 watchdog driver for the newer WDOG block. It manages unlock/reconfiguration sequences, clock/prescaler variants, restart by shortening timeout, and noirq suspend/resume.

## Important APIs/data structures
- `struct imx7ulp_wdt_device` contains watchdog_device, MMIO base, clock, external-reset flag, and hardware feature data.
- `struct imx_wdt_hw_feature` selects prescaler use, post-RCS wait behavior, and watchdog clock rate.
- `imx7ulp_wdt_ops` implements start, stop, ping, set_timeout, and restart.
- Unlock/refresh sequences are 32-bit values written to `WDOG_CNT`.

## Control flow
Probe maps MMIO, enables the clock, reads `fsl,ext-reset-output`, initializes watchdog limits, binds match data, and calls `imx7ulp_wdt_init()` with timeout in watchdog ticks. Initialization unlocks the watchdog, writes `TOVAL` and `CS`, preserves already-enabled state, and retries until registers reflect the requested state. Start/stop unlock and toggle `WDOG_CS_EN` with retry verification. Set-timeout writes `TOVAL` after unlock and waits for reconfiguration status. Ping writes the refresh sequence. Restart enables the watchdog, sets a 1-second timeout, and spins until reset.

## Dependencies
Depends on platform MMIO, OF compatible data, clock framework, watchdog core, `readl_poll_timeout*`, local IRQ disabling during timed unlock windows, and PM noirq callbacks.

## Integration points
Matches `fsl,imx7ulp-wdt`, `fsl,imx8ulp-wdt`, and `fsl,imx93-wdt`. Watchdog core handles reboot/unregister stopping, while noirq PM callbacks stop and restore active watchdogs around suspend.

## Risks
Timed unlock windows are sensitive to interrupts and register synchronization; retry loops return `-EBUSY` if hardware does not latch. `ext_reset` is encoded as interrupt enable, so board wiring matters. Restart intentionally spins forever after programming a short timeout. Variant clock rates and prescaler selection must match hardware.

## Test/build signals
Build with OF, clk, watchdog, and I/O polling APIs. Runtime tests should verify register latch retries, active watchdog preservation across probe, suspend/resume restart of active watchdogs, and variant-specific timeout scaling.
