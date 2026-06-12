# Research: sources/linux/drivers/watchdog/omap_wdt.c

## Purpose
This file implements the watchdog-core driver for TI OMAP 16xx/24xx/34xx non-secure 32 kHz watchdog timers. It handles the required enable/disable sequences, posted-write synchronization, runtime PM, optional early enable, bootstatus, and time-left reporting.

## Important APIs/data structures
`struct omap_wdt_dev` embeds `watchdog_device`, MMIO base, device pointer, active-user flag, trigger pattern, and a mutex protecting watchdog and PM operations. `omap_wdt_ops` provides start, stop, ping, set-timeout, and get-timeleft. Timeout conversion macros and register offsets come from `omap_wdt.h`.

## Control flow
Probe maps registers, initializes watchdog bounds, applies module timeout and nowayout, enables runtime PM, reads optional platform reset sources, either starts the watchdog for `early_enable` or disables it, registers the watchdog, logs revision/timeout, and releases runtime PM. Start takes the mutex, marks users active, runtime-resumes the device, disables the watchdog, programs the prescaler, writes the load value, reloads, and enables. Stop disables and runtime-suspends. Ping toggles the trigger pattern. Set-timeout disables, updates load, re-enables, reloads, and updates core timeout. Suspend/shutdown disable only when users had started the watchdog; resume restores it.

## Dependencies
The driver depends on platform devices, OF compatible `ti,omap3-wdt`, runtime PM, platform reset-source data, MMIO, mutexes, watchdog core, and register definitions in `omap_wdt.h`.

## Integration points
It integrates with OMAP platform data through `read_reset_sources()` and with device tree for newer systems. Runtime PM is central: the watchdog clock domain is kept active only while the watchdog is in use or during probe configuration.

## Risks
OMAP watchdog registers require posted-write polling; missing waits would make writes unreliable. The watchdog must be disabled before programming several registers, so set-timeout briefly cycles hardware. The early-enable path calls start before and after registration, making state sequencing worth checking. The comments warn suspend behavior may be questionable with nowayout.

## Test/build signals
Build signals include runtime PM, platform data, and watchdog APIs. Runtime signals include revision logging, successful timeout programming from seconds to counter load, bootstatus after watchdog reset, runtime PM get/put balance, and reliable ping/set-timeout under repeated `/dev/watchdog` use.
