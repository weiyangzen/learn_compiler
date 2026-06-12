# Research: sources/linux/arch/arm/mach-pxa/generic.h

## Purpose
- Common header for the PXA machine layer. It centralizes SoC-specific map/IRQ prototypes, shared utility macros, syscore registrations, and restart/reset declarations.

## Important APIs/Data Structures
- Prominent symbols in this file include `pxa_timer_init`, `pxa_restart`, `pxa2xx_clear_reset_status`, `SET_BANK`, `ARRAY_AND_SIZE`, `pxa25x_handle_irq`, `pxa27x_handle_irq`, `pxa3xx_handle_irq`, `pxa_irq_syscore`, `pxa2xx_mfp_syscore`.

## Control Flow
- This header has no runtime control flow of its own. Its effect is indirect: including translation units use these macros and prototypes to decide register layout, pin setup, IRQ numbering, or restart/PM behavior.

## Dependencies
- External dependencies are mostly Linux core headers for `linux/reboot.h`.

## Integration Points
- Suspend/resume integration uses syscore hooks, which means this code runs outside normal device-driver ordering and must preserve hardware state itself.

## Risks
- Header drift is a real risk: a stale macro or prototype silently propagates wrong register offsets or ABI expectations into every consumer at compile time.

## Test/Build Signals
- This file mostly contributes compile-time definitions, so the main signal is clean compilation by the architecture build that includes it.
