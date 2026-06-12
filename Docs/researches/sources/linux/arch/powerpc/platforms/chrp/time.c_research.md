# Research: sources/linux/arch/powerpc/platforms/chrp/time.c

## Purpose
Implements CHRP RTC discovery and MC146818-compatible clock read/write hooks. It allows the CHRP platform to use firmware-described RTC hardware while preserving standard PowerPC RTC interfaces.

## Important APIs/Data Structures
Defines `chrp_time_init()`, `chrp_get_rtc_time()`, and `chrp_set_rtc_time()`, with small helpers `chrp_cmos_clock_read()` and `chrp_cmos_clock_write()`. The file tracks address-register and data-register ports in `nvram_as0`, `nvram_as1`, and `nvram_data`.

## Control Flow
Initialization looks for an RTC node compatible with `pnpPNP,b00` or `ds1385-rtc`, maps its address resource into the port variables, and returns. Runtime reads poll until the seconds register is stable, decode BCD when required, and populate `struct rtc_time`; writes stop updates, program the fields, and release control in the strict order needed by DS12887-like hardware.

## Dependencies
Depends on OF node/resource lookup, generic RTC register constants, the global `rtc_lock`, and low-level port I/O helpers. It is referenced through prototypes in `chrp.h` and by the CHRP machine descriptor in `setup.c`.

## Integration Points
Provides `.time_init`, `.get_rtc_time`, and `.set_rtc_time` hooks for the CHRP machine descriptor. It complements the RTAS RTC path in `setup.c`, which can override these hooks when firmware offers higher-level time-of-day services.

## Risks
The file assumes PC-style RTC register semantics even when reached through firmware-described resources, so compatibility depends on the actual hardware matching that model. The address/data port handling is also split between legacy defaults and OF-derived values, which can hide subtle platform mismatches.

## Test/Build Signals
Build signal is linkage against RTC and OF helpers. Runtime signal is that CHRP systems without RTAS RTC services can still read and set time correctly, including BCD conversion, stable-second polling, and hardware update timing.
