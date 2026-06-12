# Research: sources/linux/drivers/watchdog/sun4v_wdt.c

## Purpose
This driver implements a watchdog using the sun4v hypervisor watchdog service. It arms, refreshes, and disables the watchdog by calling hypervisor APIs rather than programming local hardware registers.

## Important APIs/data structures
The single `watchdog_device` is `wdd`, with callbacks `sun4v_wdt_ping()`, `sun4v_wdt_stop()`, and `sun4v_wdt_set_timeout()`. The key external calls are `sun4v_mach_set_watchdog()`, `sun4v_hvapi_register()`, `sun4v_hvapi_unregister()`, and machine description access through `mdesc_*`.

## Control flow
Init grabs the machine description, locates the `platform` node, registers the core hypervisor API, validates optional `watchdog-resolution` and `watchdog-max-timeout` properties, clamps the maximum timeout if needed, applies the module timeout, sets nowayout, and registers the watchdog. Start and ping both call the hypervisor with timeout in milliseconds; stop passes zero. Exit unregisters the hypervisor API and watchdog.

## Dependencies
The driver depends on SPARC sun4v hypervisor interfaces, machine description APIs, module parameters, and watchdog core.

## Integration points
It registers a generic watchdog device without a platform or PCI driver. Platform suitability is inferred from machine description and successful `HV_GRP_CORE` registration.

## Risks
The hypervisor rounds timeout to watchdog resolution, so exact user timeout may not be exact hardware behavior. Invalid machine description properties abort init. The driver maps only `HV_EINVAL` to `-EINVAL` in ping; other hypervisor errors are ignored as success.

## Test/build signals
Build is architecture-specific because it includes `asm/hypervisor.h` and `asm/mdesc.h`. Runtime tests should cover missing machine description, invalid resolution, max-timeout property handling, hypervisor registration failure, start/ping with valid and invalid timeouts, and exit cleanup.
