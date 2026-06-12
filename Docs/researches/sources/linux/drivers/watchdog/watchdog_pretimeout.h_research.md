# Research: sources/linux/drivers/watchdog/watchdog_pretimeout.h

## Purpose
This header defines the watchdog pretimeout governor interface and provides enabled/disabled variants of the pretimeout helper APIs used by the watchdog device layer.

## Important APIs/data structures
The central structure is `struct watchdog_governor`, with a fixed-size `name` and a `pretimeout(struct watchdog_device *)` callback. When `CONFIG_WATCHDOG_PRETIMEOUT_GOV` is enabled, the header declares governor registration, device pretimeout registration, sysfs getter/setter helpers, and the default governor name. When disabled, it supplies inline stubs that return success for device registration and `-EINVAL` for sysfs governor access.

## Control flow
Including files call the same helpers regardless of configuration. With governor support enabled, calls resolve to `watchdog_pretimeout.c`; without it, registration becomes a no-op and sysfs governor operations fail cleanly.

## Dependencies
The header depends on `IS_ENABLED()` Kconfig evaluation and `struct watchdog_device`. Default governor selection depends on `CONFIG_WATCHDOG_PRETIMEOUT_DEFAULT_GOV_NOOP` or `CONFIG_WATCHDOG_PRETIMEOUT_DEFAULT_GOV_PANIC`.

## Integration points
It is included by `watchdog_dev.c`, `watchdog_pretimeout.c`, and `watchdog_hrtimer_pretimeout.c`. Governor implementations use the same `struct watchdog_governor` contract.

## Risks
The default-governor macro is only defined for known default choices under enabled governor support; Kconfig must prevent impossible combinations. The disabled stubs keep builds working but make sysfs governor attributes invalid, so visibility checks in the device layer must hide them correctly.

## Test/build signals
Compile both with and without `CONFIG_WATCHDOG_PRETIMEOUT_GOV`, and with each default governor choice. Header-level failures usually show as missing symbols, undefined default macros, or sysfs attributes exposed when stubs return `-EINVAL`.
