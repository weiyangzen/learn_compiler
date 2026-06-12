# Research: sources/linux/arch/arm/mach-omap2/omap4-common.c

## Purpose
Hosts common OMAP4/OMAP5 infrastructure shared across interrupt, low-power, and cache code: interconnect barriers, GIC erratum helpers, L2 cache secure writes, SAR RAM mapping, and GIC/WUGEN DT initialization.

## Important APIs/Data Structures
- Barrier-related routines: `omap_interconnect_sync()`, `omap_barrier_reserve_memblock()`, `omap_barriers_init()`.
- GIC helpers: `gic_dist_disable()`, `gic_dist_enable()`, `gic_dist_disabled()`, `gic_timer_retrigger()`.
- L2 cache helpers: `omap4_get_l2cache_base()`, `omap4_l2c310_write_sec()`, `omap_l2_cache_init()`.
- SAR helpers: `omap4_get_sar_ram_base()`, `omap4_sar_ram_init()`.
- Interrupt init: `omap_gic_of_init()`.
- State: `sar_ram_base`, `gic_dist_base_addr`, `twd_base`, and optional barrier/L2 pointers.

## Control Flow
Optional barrier support first reserves a physical page, later maps it at a fixed VA, and installs `soc_mb = omap4_mb` so memory barriers drain the DRAM path; a stronger `omap_interconnect_sync()` also drains SRAM/L3 paths before WFI. `omap4_sar_ram_init()` and optional `omap_l2_cache_init()` ioremap always-on hardware blocks early. `omap_gic_of_init()` looks up the WUGEN node, maps GIC distributor/TWD registers when the OMAP4460 ROM erratum workaround is needed, and finally calls `irqchip_init()` to let DT instantiate GIC plus wakeupgen.

## Dependencies
- ARM GIC, TWD, L2X0, memblock, genalloc/SRAM pool, DT lookup, and OMAP secure-monitor support.
- SAR layout constants and SoC detection helpers.

## Integration Points
- `io.c` invokes barrier and SAR setup during early init.
- `omap-wakeupgen.c` relies on `omap4_get_sar_ram_base()`.
- `omap-mpuss-lowpower.c` consumes SAR and L2 cache helpers.
- `omap-smp.c` uses the GIC distributor helpers for ROM erratum recovery.

## Risks
- Barrier behavior is highly hardware-specific and intended to mitigate asynchronous-bridge errata; changing it casually can reintroduce data corruption or lost ordering.
- `omap_gic_of_init()` warns that a missing DT WUGEN node will make the system misbehave, so DT quality is a hard runtime dependency.
- Secure L2 register writes only support a limited register subset; unsupported writes are warned and ignored.

## Test/Build Signals
- `omap_arch_initcall(omap4_sram_init)` and explicit logging around barrier mapping show expected boot registration.
- Conditional compilation under `CONFIG_OMAP_INTERCONNECT_BARRIER` and `CONFIG_CACHE_L2X0` substantially changes the available behavior.
