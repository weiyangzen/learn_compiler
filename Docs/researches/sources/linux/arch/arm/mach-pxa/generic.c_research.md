# Research: sources/linux/arch/arm/mach-pxa/generic.c

## Purpose
- Common PXA machine support shared across PXA25x, PXA27x, and PXA3xx. It owns reset-status clearing, legacy timer bring-up, PCMCIA timing helpers, and the shared peripheral virtual mapping.

## Important APIs/Data Structures
- Prominent symbols in this file include `clear_reset_status`, `pxa_smemc_set_pcmcia_timing`, `pxa_smemc_set_pcmcia_socket`.

## Control Flow
- Runtime behavior is centered on `clear_reset_status()`, `pxa_timer_init()`, `pxa_smemc_set_pcmcia_timing()`, `pxa_smemc_set_pcmcia_socket()`, `pxa_smemc_get_mdrefr()`, `pxa_map_io()`.
- Build-time/boot-time handoff points present here include exported GPL symbol.

## Dependencies
- Local dependencies visible in this file are `addr-map.h`, `irqs.h`, `reset.h`, `smemc.h`, `pxa3xx-regs.h`, `generic.h`.
- External dependencies are mostly Linux core headers for `linux/gpio.h`, `linux/module.h`, `linux/kernel.h`, `linux/init.h`, `linux/soc/pxa/cpu.h`, `linux/soc/pxa/smemc.h`, `linux/clk/pxa.h`, `asm/mach/map.h`.

## Integration Points
- Some helpers are exported, so other legacy machine objects or drivers can call into this file without direct linkage to a single board file.

## Risks
- The file is tightly coupled to fixed MMIO addresses and register bit layouts. Any silicon variant mismatch or stale register definition can fail very early and usually without graceful recovery.

## Test/Build Signals
- Observable build/boot signal comes from the early hook points in this file: exported GPL symbol.
