# Research: sources/linux/arch/arm/mach-pxa/reset.h

## Purpose
- Declaration header for `reset.h`. It mostly carries macros, register definitions, or cross-file prototypes that other legacy PXA/Orion setup code consumes.

## Important APIs/Data Structures
- Prominent symbols in this file include `clear_reset_status`, `pxa_register_wdt`, `init_gpio_reset`, `RESET_STATUS_HARDWARE`, `RESET_STATUS_WATCHDOG`, `RESET_STATUS_LOWPOWER`, `RESET_STATUS_GPIO`, `RESET_STATUS_ALL`.

## Control Flow
- This header has no runtime control flow of its own. Its effect is indirect: including translation units use these macros and prototypes to decide register layout, pin setup, IRQ numbering, or restart/PM behavior.

## Dependencies
- The file has no meaningful local include graph beyond the standard kernel build environment.

## Integration Points
- The integration surface is primarily compile-time: other machine sources include this file's declarations and macros to stay in sync.

## Risks
- Header drift is a real risk: a stale macro or prototype silently propagates wrong register offsets or ABI expectations into every consumer at compile time.

## Test/Build Signals
- This file mostly contributes compile-time definitions, so the main signal is clean compilation by the architecture build that includes it.
