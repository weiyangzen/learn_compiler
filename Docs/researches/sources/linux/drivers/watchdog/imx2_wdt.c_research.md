# Research: sources/linux/drivers/watchdog/imx2_wdt.c

## Purpose
Watchdog driver for i.MX2 and later compatible NXP/Freescale watchdog blocks. It handles MMIO through regmap, supports restart, optional pretimeout IRQs, boot-status reporting, and suspend/resume behavior across many SoC compatibles.

## Important APIs/data structures
- `struct imx2_wdt_device` holds clock, regmap, watchdog_device, match data, reset-mode flags, and suspend state.
- `struct imx2_wdt_data` exposes whether `WDW` wait-mode disable is supported.
- `imx2_wdt_ops` implements start, ping, set_timeout, set_pretimeout, and restart; no stop because MX2+ watchdogs are effectively not stoppable after enable.
- `imx2_wdt_info` and `imx2_wdt_pretimeout_info` differ by `WDIOF_PRETIMEOUT`.

## Control flow
Probe maps resources, creates a 16-bit regmap, gets/enables the clock, optionally installs an IRQ pretimeout handler, reads reset status, parses `fsl,ext-reset-output` and `fsl,suspend-in-wait`, sets watchdog metadata, detects already-running hardware, clears the power-down counter, and registers the device. Start either updates an already running watchdog or writes the full WCR setup sequence, marks `WDOG_HW_RUNNING`, and pings. Timeout writes the WCR timeout field, clamping hardware to 128 seconds while preserving the user-visible requested value for watchdog core heartbeats. Pretimeout programs WICR and the ISR clears status then calls `watchdog_notify_pretimeout()`. Restart writes WCR reset bits multiple times for the i.MX6 erratum and waits.

## Dependencies
Depends on OF match data, platform MMIO, clock framework, regmap MMIO clock initialization, optional IRQ, watchdog core, and PM sleep callbacks.

## Integration points
Matches many `fsl,*-wdt` compatibles and uses device-tree properties for external reset and wait-mode behavior. It registers as `imx2-wdt`, provides watchdog core and restart-handler integration, and uses PM callbacks to stretch/ping/restore watchdog operation across suspend.

## Risks
The hardware cannot generally be stopped once enabled, so lifecycle code must rely on max-heartbeat handling and suspend policies. The driver stores user timeouts above hardware maximum while programming 128 seconds, depending on watchdog core keepalive behavior. Misuse of `fsl,suspend-in-wait` on unsupported match data fails probe. Pretimeout requires a working IRQ and WICR semantics.

## Test/build signals
Build with regmap, clock, OF, PM, and watchdog support. Runtime signals include bootstatus after watchdog reset, successful IRQ request enabling pretimeout support, restart behavior, and suspend/resume tests on i.MX variants including already-running watchdog cases.
