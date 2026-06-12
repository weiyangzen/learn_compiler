# Research: sources/linux/arch/arm/mach-pxa/pxa27x.h

## Purpose
- Declaration header for `pxa27x.h`. It mostly carries macros, register definitions, or cross-file prototypes that other legacy PXA/Orion setup code consumes.

## Important APIs/Data Structures
- Prominent symbols in this file include `ARB_CNTRL`, `ARB_DMA_SLV_PARK`, `ARB_CI_PARK`, `ARB_EX_MEM_PARK`, `ARB_INT_MEM_PARK`, `ARB_USB_PARK`, `ARB_LCD_PARK`, `ARB_DMA_PARK`, `ARB_CORE_PARK`, `ARB_LOCK_FLAG`.

## Control Flow
- This header has no runtime control flow of its own. Its effect is indirect: including translation units use these macros and prototypes to decide register layout, pin setup, IRQ numbering, or restart/PM behavior.

## Dependencies
- Local dependencies visible in this file are `addr-map.h`, `pxa2xx-regs.h`, `mfp-pxa27x.h`, `irqs.h`.
- External dependencies are mostly Linux core headers for `linux/suspend.h`, `addr-map.h`, `pxa2xx-regs.h`, `mfp-pxa27x.h`, `irqs.h`.

## Integration Points
- The integration surface is primarily compile-time: other machine sources include this file's declarations and macros to stay in sync.

## Risks
- The file is tightly coupled to fixed MMIO addresses and register bit layouts. Any silicon variant mismatch or stale register definition can fail very early and usually without graceful recovery.
- Header drift is a real risk: a stale macro or prototype silently propagates wrong register offsets or ABI expectations into every consumer at compile time.

## Test/Build Signals
- This file mostly contributes compile-time definitions, so the main signal is clean compilation by the architecture build that includes it.
