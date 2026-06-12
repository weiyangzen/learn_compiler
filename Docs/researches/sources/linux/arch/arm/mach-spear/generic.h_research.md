# Research: sources/linux/arch/arm/mach-spear/generic.h

## Purpose
This header centralizes shared declarations for SPEAr machine code, including timer initialization, restart hooks, DMA/SSP platform data, and the SPEAr13xx SMP interface. It is the common contract across the directory.

## Important APIs/Data Structures
Important declarations include `spear13xx_timer_init()`, `spear3xx_timer_init()`, `pl022_plat_data`, `pl080_plat_data`, `spear_restart()`, `spear13xx_secondary_startup()`, `spear13xx_cpu_die()`, and `extern const struct smp_operations spear13xx_smp_ops;`. The global `volatile int spear_pen_release` is the shared secondary-CPU holding-pen flag.

## Control Flow
There is no direct runtime flow in the header, but it exposes the symbols that connect machine descriptors to timer code, restart logic, DMA muxing, and SMP bring-up. Consumers compile against these declarations rather than private implementation headers.

## Dependencies
It depends on DMAengine, AMBA PL08x/PL022 platform-data types, reboot/time headers, and matching implementations in the SPEAr source files. The header spans both older single-core families and SMP-capable SPEAr13xx.

## Integration Points
Nearly every source file in the SPEAr subset includes this header or relies on its declarations. It is the shared interface between the family setup files, DMA helper, restart code, and the SPEAr13xx SMP backend.

## Risks
Because it mixes interfaces for several subfamilies, stale declarations can affect multiple build paths. The exposed `spear_pen_release` global is especially sensitive because assembly and C both rely on its exact semantics.

## Test/Build Signals
Build success across all SPEAr family configurations is the main signal. Runtime confirmation is indirect through functioning timer setup, restart, DMA auxdata, and SMP paths.
