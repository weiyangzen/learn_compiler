# Research: sources/linux/drivers/watchdog/w83627hf_wdt.c

## Purpose
This driver supports a large family of Winbond/Nuvoton Super I/O watchdogs through the watchdog framework. It detects chip IDs at Super I/O ports, applies chip-specific watchdog register mappings and pin setup, and exposes start/stop/timeout/timeleft operations.

## Important APIs/data structures
Important globals include `wdt_io`, `cr_wdt_timeout`, `cr_wdt_control`, `cr_wdt_csr`, and Super I/O unlock/lock keys. `enum chips` enumerates supported devices. `wdt_dev` is the watchdog device. Key helpers are `superio_enter()`, `superio_select()`, `w83627hf_init()`, `wdt_find()`, `wdt_set_time()`, and `wdt_get_time()`.

## Control flow
Init applies DMI quirks for alternate keys, probes Super I/O addresses `0x2e` then `0x4e`, identifies the chip, initializes watchdog timeout and nowayout, runs chip-specific activation and status cleanup, then registers the watchdog. Start writes the timeout register; stop writes zero. Set-timeout only updates the cached timeout, and the next start programs it. Timeleft reads the current timeout register.

## Dependencies
The driver depends on port I/O, muxed I/O region reservation, DMI matching, watchdog core, and chip-specific Super I/O register semantics.

## Integration points
It registers through watchdog core and uses `watchdog_stop_on_reboot()`. DMI can switch unlock keys for systems where the watchdog function is in a companion chip.

## Risks
Many chips share similar IDs but need different timeout/control/CSR registers; incorrect mapping can break watchdog output. Some chips rely on BIOS pin configuration and the driver intentionally does not touch it. `WDIOF_KEEPALIVEPING` is advertised without an explicit `.ping`, relying on core behavior through start/set operations.

## Test/build signals
Build should cover DMI and watchdog core APIs. Runtime tests should cover both Super I/O base addresses, every supported chip ID family where available, early_disable behavior, bootstatus detection, DMI alternate keys, start/stop/timeleft, and unsupported ID handling.
