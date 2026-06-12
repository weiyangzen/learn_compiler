# Research: sources/linux/arch/arm/mach-pxa/pm.h

## Purpose
- Interface contract between the common suspend layer and each PXA SoC-specific power-management implementation.

## Important APIs/Data Structures
- Prominent symbols in this file include `pxa25x_finish_suspend`, `pxa27x_finish_suspend`, `pxa_pm_enter`, `pxa_pm_prepare`, `pxa_pm_finish`, `pxa3xx_finish_suspend`.
- `struct pxa_cpu_pm_fns` is the key control structure for suspend: it supplies callbacks for validation, save/restore, entry, prepare, and finish steps.

## Control Flow
- This header has no runtime control flow of its own. Its effect is indirect: including translation units use these macros and prototypes to decide register layout, pin setup, IRQ numbering, or restart/PM behavior.

## Dependencies
- External dependencies are mostly Linux core headers for `linux/suspend.h`.

## Integration Points
- The integration surface is primarily compile-time: other machine sources include this file's declarations and macros to stay in sync.

## Risks
- Suspend paths manipulate reset and wakeup registers directly. Bugs here can strand the board in low power, corrupt restored state, or leave wakeup sources misprogrammed.
- Header drift is a real risk: a stale macro or prototype silently propagates wrong register offsets or ABI expectations into every consumer at compile time.

## Test/Build Signals
- This file mostly contributes compile-time definitions, so the main signal is clean compilation by the architecture build that includes it.
