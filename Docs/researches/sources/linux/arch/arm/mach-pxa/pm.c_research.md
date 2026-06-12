# Research: sources/linux/arch/arm/mach-pxa/pm.c

## Purpose
- Common suspend front-end for legacy PXA machines. It delegates to a SoC-specific `pxa_cpu_pm_fns` vtable, allocates the save area, and registers the platform suspend operations with the generic PM core.

## Important APIs/Data Structures
- Prominent symbols in this file include `pxa_pm_enter`, `pxa_pm_valid`, `pxa_pm_prepare`, `pxa_pm_finish`, `pxa_pm_ops`.
- `struct pxa_cpu_pm_fns` is the key control structure for suspend: it supplies callbacks for validation, save/restore, entry, prepare, and finish steps.

## Control Flow
- Runtime behavior is centered on `pxa_pm_enter()`, `pxa_pm_valid()`, `pxa_pm_prepare()`, `pxa_pm_finish()`, `pxa_pm_init()`.
- Build-time/boot-time handoff points present here include device initcall, exported GPL symbol.

## Dependencies
- Local dependencies visible in this file are `pm.h`.
- External dependencies are mostly Linux core headers for `linux/init.h`, `linux/module.h`, `linux/suspend.h`, `linux/errno.h`, `linux/slab.h`, `pm.h`.

## Integration Points
- Some helpers are exported, so other legacy machine objects or drivers can call into this file without direct linkage to a single board file.

## Risks
- Suspend paths manipulate reset and wakeup registers directly. Bugs here can strand the board in low power, corrupt restored state, or leave wakeup sources misprogrammed.

## Test/Build Signals
- Observable build/boot signal comes from the early hook points in this file: device initcall, exported GPL symbol.
- PM-related code is only really exercised by suspend/resume tests; a plain build confirms linkage, not correctness of low-power entry.
