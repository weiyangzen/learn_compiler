# Research: sources/linux/arch/arm/mach-omap2/id.c

## Purpose
Implements OMAP-family SoC identification for ARM `mach-omap2`. It reads TAP and control-module registers to derive silicon family, revision, package/device type, die ID, and feature bits, then exposes that information to the rest of the kernel and optionally the `soc` bus.

## Important APIs/Data Structures
- `unsigned int omap_rev(void)` returns the cached encoded revision.
- `int omap_type(void)` reads and caches device type bits from SoC-specific control registers.
- `struct omap_die_id` is populated by `omap_get_die_id()`.
- `struct omap_id` is the local lookup table used for OMAP2 hawkeye/device-type matching.
- Global state: `omap_revision`, `soc_name`, `soc_rev`, `omap_features`, `tap_base`, `tap_prod_id`.
- Entry points such as `omap2xxx_check_revision()`, `omap3xxx_check_revision()`, `omap4xxx_check_revision()`, `omap5xxx_check_revision()`, and `dra7xxx_check_revision()` specialize revision decoding per family.

## Control Flow
Boot-time setup starts with `omap2_set_globals_tap()`, which seeds `omap_revision` with a class code and stores the mapped TAP base. Later early-init code calls one of the family-specific `*_check_revision()` helpers. Those helpers read ID registers, decode hawkeye/revision fields, choose a known revision constant, and format `soc_name` and `soc_rev`. OMAP3/4/AM33xx feature probes then read fuse or status registers and set `omap_features`. `omap_feed_randpool()` adds the die ID to kernel entropy, and `omap_soc_device_init()` publishes the resulting identity on the `soc` bus when `CONFIG_SOC_BUS` is enabled.

## Dependencies
- Linux core services: `add_device_randomness()`, `soc_device_register()`, `kzalloc_obj()`, `read_cpuid_id()`.
- OMAP-local helpers from `soc.h` and `control.h`, especially `soc_is_*()` selectors and `omap_ctrl_readl()`.
- TAP register access depends on `tap_base` having been initialized by platform early-init in `io.c`.

## Integration Points
- Consumed by early SoC init paths in `io.c`.
- Exported symbols `omap_rev()` and `omap_type()` are reused by power-management, SMP, secure-monitor, and wakeupgen code across this directory.
- `omap_features` drives feature predicates such as `omap3_has_sgx()` used by peripheral and PM code.
- The `soc` bus registration surfaces the detected identity to generic kernel interfaces.

## Risks
- Unknown hawkeye or revision values mostly fall back to "latest known" defaults, which keeps boot progressing but can misclassify silicon and hide revision-specific errata.
- `omap_type()` caches its first result; calling it before control-module mapping is correct would freeze a bad value.
- Several paths depend on undocumented or board-specific register behavior, noted in comments around early OMAP and package detection.

## Test/Build Signals
- Uses `EXPORT_SYMBOL()` for `omap_rev` and `omap_type`, indicating broad in-tree linkage.
- `omap_device_initcall(omap_feed_randpool)` and optional `CONFIG_SOC_BUS` support show intended boot-time execution.
- Heavy `#ifdef CONFIG_SOC_BUS` and family-specific `soc_is_*()` branching indicate this file must compile across many multi-OMAP configurations even when some runtime paths are inactive.
