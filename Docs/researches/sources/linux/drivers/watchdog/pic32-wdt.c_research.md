# Research: sources/linux/drivers/watchdog/pic32-wdt.c

## Purpose
This file implements watchdog-core support for the Microchip PIC32 watchdog timer. It reads hardware prescale/postscale settings to derive a fixed timeout, rejects unsupported windowed-clear mode, controls the ON bit, pings with the watchdog clear key, and reports reset cause.

## Important APIs/data structures
`struct pic32_wdt` stores watchdog registers, reset-controller mapping, and clock. Helpers read window-enable state, postscaler, clock ID, bootstatus, timeout, and perform keepalive. A static `watchdog_device pic32_wdd` provides start, stop, and ping through `pic32_wdt_fops`.

## Control flow
Probe allocates state, maps watchdog and reset registers, enables the clock, rejects windowed-clear mode, computes timeout from clock rate and postscaler, reads and clears WDT reset status, forces nowayout, sets drvdata, registers the watchdog, and stores platform data. Start sets `WDTCON_ON` and writes the clear key. Stop clears `WDTCON_ON` and executes `nop()` to satisfy the hardware timing rule. Ping writes the half-word clear key to the upper half of `WDTCON`.

## Dependencies
The driver depends on PIC32 platform macros such as `PIC32_SET`, `PIC32_CLR`, and `PIC32_BASE_RESET`, platform MMIO resources, clock framework, OF matching, and watchdog core.

## Integration points
It binds OF compatible `microchip,pic32mzda-wdt`. The watchdog core exposes fixed-timeout start/stop/ping behavior and `WDIOF_CARDRESET` bootstatus.

## Risks
The static watchdog device limits multi-instance support. Windowed-clear mode is not supported and causes probe failure. Timeout is hardware-derived and cannot be changed after registration. Direct reset register mapping must not conflict with other reset-controller users.

## Test/build signals
Build requires PIC32 platform headers, clock APIs, and watchdog core. Runtime tests should cover windowed-mode rejection, timeout calculation from prescale/postscale, bootstatus clear, start/stop ON bit writes, clear-key ping, and nowayout behavior.
