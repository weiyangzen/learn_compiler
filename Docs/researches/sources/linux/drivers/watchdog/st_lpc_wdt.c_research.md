# Research: sources/linux/drivers/watchdog/st_lpc_wdt.c

## Purpose
This driver uses ST's LPC block in watchdog mode. It configures LPC watchdog reset routing through syscfg regmap, loads the low-power alarm counter from a clock rate, and registers a watchdog device for STiH407-compatible systems.

## Important APIs/data structures
`struct st_wdog_syscfg` describes syscfg enable and optional reset-type fields. `struct st_wdog` stores MMIO base, device, syscfg regmap, clock, clock rate, variant data, and warm-reset flag. The single global `st_wdog_dev` uses callbacks for start, stop, ping, and set timeout.

## Control flow
Probe reads `st,lpc-mode` and exits unless it is `ST_LPC_MODE_WDT`, maps registers, gets the `st,syscfg` regmap, enables the clock, calculates max timeout, initializes watchdog timeout from firmware, registers the watchdog, and unmasks watchdog reset through `st_wdog_setup()`. Ping and set-timeout reload the alarm counter; start/stop toggle the LPC WDT register. Suspend stops active hardware, masks reset, and disables the clock; resume reverses that and restarts if active.

## Dependencies
The driver depends on OF properties, `dt-bindings/mfd/st-lpc.h`, syscon/regmap, platform MMIO resources, clocks, PM ops, and watchdog core.

## Integration points
It matches `st,stih407-lpc` and requires the same LPC node to declare watchdog mode. It uses the parent syscfg phandle for reset enable/mask behavior and `devm_watchdog_register_device()` for watchdog core integration.

## Risks
The watchdog device is global, so multi-instance use would conflict. If clock rate is zero, probe fails because timeout calculations cannot be made. Reset setup depends on syscfg data; missing or incorrect `st,syscfg` prevents operation.

## Test/build signals
Build should validate ST LPC bindings and syscon APIs. Runtime tests should cover non-WDT mode returning `-ENODEV`, missing mode/syscfg/clock, timeout property bounds, warm reset property, suspend/resume active state, and max-timeout calculation.
