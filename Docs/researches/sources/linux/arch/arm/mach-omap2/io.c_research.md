# Research: sources/linux/arch/arm/mach-omap2/io.c

## Purpose
Provides the core address-mapping and early SoC bring-up routines for OMAP2+ ARM systems. It installs static MMIO mappings, selects SoC-specific clock initialization, initializes control/PRCM/powerdomain/clockdomain state, and wires in shared SDRC and PM setup.

## Important APIs/Data Structures
- `struct map_desc ..._io_desc[]` tables define permanent virtual mappings for each SoC family.
- `void __init <soc>_map_io(void)` installs those mappings with `iotable_init()`.
- `void __init <soc>_init_early(void)` performs family-specific early bring-up.
- `void __init omap_sdrc_init(...)` initializes SRAM-backed SDRC handling.
- `int __init omap_clk_init(void)` is the shared late clock framework entry point.
- State: `static int (*omap_clk_soc_init)(void)` stores the selected SoC clock init callback.

## Control Flow
Platform boot chooses a `*_map_io()` function first, which installs the static map descriptors defined from `iomap.h` and SoC base headers. Early machine init then calls the appropriate `*_init_early()` routine, which sets global TAP/SDRC/PRCM bases, detects revision and features, initializes voltage/power/clock domains, may initialize low-power support, and selects the final SoC clock callback. Later `omap_clk_init()` performs generic clock and PRCM initialization, runs DT clock discovery, and finally invokes the previously selected SoC-specific clock initializer. Separate `*_init_late()` hooks attach family PM initialization. `omap_sdrc_init()` is called when SDRC-backed memory timing needs SRAM-assisted reprogramming.

## Dependencies
- ARM MMU mapping support via `iotable_init()` and `map_desc`.
- Large set of OMAP-local subsystems: clock, PRCM, SDRC, hwmod, voltage domains, powerdomains, clockdomains, secure init, L2 cache, PM.
- Revision/feature detection from `id.c`.
- Virtual/physical constants from `iomap.h`, `omap24xx.h`, `omap34xx.h`, `omap44xx.h`, and `omap54xx.h`.

## Integration Points
- This file is the main boot-time coordinator for nearly every other listed implementation file.
- `omap2_set_globals_tap()` from `id.c`, `omap_secure_init()` from `omap-secure.c`, `omap4_sar_ram_init()` and `omap_gic_of_init()` support downstream low-power/SMP paths.
- `omap_clk_soc_init` bridges family-specific setup into the generic common clock framework.

## Risks
- Initialization ordering is critical: mis-ordering control-base, TAP-base, or PRCM setup can poison cached revision/type values and break later subsystems.
- Static mappings are hard-coded by SoC family; wrong family selection maps the wrong physical windows and can fail very early.
- Multi-OMAP builds rely on many `#ifdef` and runtime checks, so dead code can still rot if a family is rarely built.

## Test/Build Signals
- Numerous `__init` entry points and `omap_*initcall` consumers show this is boot-path code rather than runtime service logic.
- Compile-time feature slicing by `CONFIG_SOC_*`, `CONFIG_ARCH_OMAP3`, `CONFIG_ARCH_OMAP4`, and `CONFIG_OMAP_HWMOD` is the main build signal.
- Logging around SDRC reprogramming and barrier mapping provides limited runtime diagnostics during board bring-up.
