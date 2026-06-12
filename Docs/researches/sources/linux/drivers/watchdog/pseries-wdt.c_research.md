# Research: sources/linux/drivers/watchdog/pseries-wdt.c

## Purpose
This file implements watchdog-core support for IBM pSeries/POWER systems using the `H_WATCHDOG` hypercall. It queries hypervisor capabilities, starts/stops a selected hypervisor watchdog number, and supports configurable expiration action.

## Important APIs/data structures
`struct pseries_wdt` embeds `watchdog_device`, stores the selected action flags, and stores one-based watchdog number. Hypercall flag macros define start, stop, query, and hard poweroff/restart/dump-restart actions. `pseries_wdt_ops` implements start and stop.

## Control flow
Probe queries `H_WATCHDOG` capabilities, allocates state, uses watchdog number 1, validates the requested action module parameter, initializes watchdog limits from hypervisor minimum and generic maximum, applies the initial timeout, sets nowayout and stop-on-reboot/unregister, registers with watchdog core, and stores platform data. Start combines operation and action flags and invokes `plpar_hcall_norets()` with timeout milliseconds. Stop invokes the stop operation and accepts both success and noop. Suspend stops an active watchdog; resume restarts it.

## Dependencies
The driver depends on POWER pSeries hypercall APIs, platform-device registration, module parameters, watchdog core, and hypervisor support for `H_WATCHDOG`.

## Integration points
It binds platform ID `pseries-wdt`. The watchdog core provides userspace and lifecycle handling, while actual hardware behavior is delegated entirely to the hypervisor.

## Risks
Only watchdog number 1 is supported even if the hypervisor reports more. Start/stop map all hypercall failures to `-EIO`, losing detailed failure semantics except for log messages. Although `WDIOF_PRETIMEOUT` is advertised, this driver does not implement a pretimeout callback or interrupt path in the file.

## Test/build signals
Build requires pSeries hypercall definitions and watchdog core. Runtime tests should verify query handling for unsupported hypervisors, minimum timeout rounding, action parameter validation, start/stop hypercall return handling including `H_NOOP`, and suspend/resume restart.
