# Research: sources/linux/drivers/watchdog/gpio_wdt.c

## Purpose
This file implements a generic GPIO-controlled watchdog driver. It supports hardware that is fed either by toggling a GPIO state or by pulsing a level line.

## Important APIs/data structures
`struct gpio_wdt_priv` stores the GPIO descriptor, current state, always-running policy, selected algorithm, and embedded watchdog device. `HW_ALGO_TOGGLE` and `HW_ALGO_LEVEL` select feed behavior. Watchdog ops include start, stop, and ping.

## Control flow
Probe reads required `hw_algo`, obtains the GPIO with input or output-low flags, reads required `hw_margin_ms`, validates its range, reads optional `always-running`, initializes watchdog core limits and nowayout policy, optionally starts always-running hardware, and registers the watchdog. Start drives the GPIO as output, marks hardware running, and pings. Ping toggles the GPIO or sends a 1 us high pulse. Stop disables by driving high and tri-stating toggle-mode GPIO unless `always-running` requires continued core keepalives.

## Dependencies
The driver depends on platform/OF matching `linux,wdt-gpio`, gpiod consumer APIs, firmware properties, delay helpers, module parameters, and watchdog core.

## Integration points
`max_hw_heartbeat_ms` is populated from firmware so watchdog core can keep the GPIO watchdog alive for longer software timeouts. `CONFIG_GPIO_WATCHDOG_ARCH_INITCALL` can register the platform driver at arch initcall time instead of normal module init.

## Risks
Firmware property names are mandatory and invalid values fail probe. GPIO polarity and electrical behavior must match the selected algorithm. `always-running` hardware cannot really be stopped; the stop path marks hardware running for continued core maintenance.

## Test/build signals
Build should cover both normal module and arch-initcall configurations. Runtime testing should verify toggle and level algorithms, invalid margins, always-running behavior, stop-on-reboot, and core software keepalive timing.
