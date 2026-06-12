# Research: sources/linux/drivers/rtc/rtc-starfire.c

## Purpose
This file implements a minimal Starfire platform RTC driver for SPARC systems using OpenBoot firmware to read time.

## Important APIs and Data Structures
The only RTC operation is `starfire_read_time()`, exposed through `starfire_rtc_ops`. `starfire_get_time()` builds an OpenBoot command string and invokes `prom_feval()` to populate a static `unix_tod` variable.

## Control Flow
Probe allocates an RTC device, assigns read-only operations, sets the range to 32-bit seconds, stores driver data, and registers the RTC. Reads call the firmware helper, convert the returned Unix seconds to `rtc_time`, and return success.

## Dependencies
The driver depends on SPARC OpenBoot support through `asm/oplib.h`, platform device registration for `rtc-starfire`, and the RTC core. It is registered with `builtin_platform_driver_probe()`, so it is intended for built-in platform use.

## Integration Points
The integration point is firmware, not MMIO. The driver exposes the firmware time source through the Linux RTC core as a read-only RTC device.

## Risks
There is no set-time, alarm, IRQ, PM, or validation logic. Firmware command construction uses static storage and assumes the OpenBoot `unix-gettod` word exists and returns a valid 32-bit timestamp. Range is limited to `U32_MAX`.

## Test and Build Signals
Build signals are SPARC platform compilation and successful built-in probe registration. Runtime checks should verify that firmware returns nonzero plausible time, the RTC appears read-only, and no alarm or set-time operations are advertised.
