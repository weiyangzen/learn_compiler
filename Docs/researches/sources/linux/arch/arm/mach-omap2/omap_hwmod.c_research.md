# Research: sources/linux/arch/arm/mach-omap2/omap_hwmod.c

## Purpose
`omap_hwmod.c` is the runtime core for OMAP hardware module metadata. It turns static `struct omap_hwmod` and `struct omap_hwmod_ocp_if` descriptions into a registered graph, resolves clocks and register windows, performs boot-time setup and reset sequencing, and exposes enable/idle/shutdown/reset helpers consumed by OMAP integration code and `ti-sysc` bridging.

## Important APIs/data structures
- `struct omap_hwmod_soc_ops` abstracts SoC-specific PRCM and reset behavior so the common core can switch between OMAP2/3 and OMAP4+/AM33xx handling in `omap_hwmod_init()`.
- Global registries: `omap_hwmod_list`, `clkctrl_providers`, `mpu_oh`, and `inited` hold the registered module graph, DT clockctrl providers, the MPU initiator node, and initialization state.
- Private lifecycle helpers: `_register()`, `_register_link()`, `_init()`, `_setup()`, `_enable()`, `_idle()`, `_shutdown()`, `_reset()`, `_assert_hardreset()`, `_deassert_hardreset()`.
- Public API surface: `omap_hwmod_lookup()`, `omap_hwmod_for_each()`, `omap_hwmod_register_links()`, `omap_hwmod_parse_module_range()`, `omap_hwmod_init_module()`, `omap_hwmod_enable()`, `omap_hwmod_idle()`, `omap_hwmod_shutdown()`, `omap_hwmod_softreset()`, `omap_hwmod_assert_hardreset()`, `omap_hwmod_deassert_hardreset()`, `omap_hwmod_for_each_by_class()`, `omap_hwmod_set_postsetup_state()`, `omap_hwmod_init()`.
- DT and sysc integration helpers: `_init_mpu_rt_base()`, `parse_module_flags()`, `omap_hwmod_check_sysc()`, `omap_hwmod_init_regbits()`, `omap_hwmod_init_reg_offs()`, `omap_hwmod_init_sysc_flags()`, `omap_hwmod_init_idlemodes()`, `omap_hwmod_allocate_module()`.
- Reset quirk tables: `omap24xx_reset_quirks[]` and `omap_reset_quirks[]` assign class reset callbacks to dynamically created hwmods.

## Control flow
- Early boot starts in `omap_hwmod_init()`, which chooses `soc_ops` callbacks based on detected SoC, initializes clockctrl providers from DT, and marks the subsystem initialized.
- Board/SoC data files call `omap_hwmod_register_links()`. That iterates arrays of `struct omap_hwmod_ocp_if *`, and `_register_link()` ensures both endpoint hwmods are registered before `_add_link()` attaches the slave-side OCP port record.
- Post-core init runs `omap_hwmod_setup_all()`. It ensures the MPU hwmod is ready first, then runs `_init()` across all registered hwmods to resolve DT nodes, map MPU register targets, bind clocks, and parse `ti,no-reset-on-init` / `ti,no-idle-on-init` / `ti,no-idle` flags. A second pass runs `_setup()` to configure interface clocks, reset modules, and place them into enabled/idle/disabled post-setup state.
- Runtime PM style operations call the public wrappers `omap_hwmod_enable()`, `omap_hwmod_idle()`, and `omap_hwmod_shutdown()`, which take the per-hwmod spinlock and delegate to `_enable()`, `_idle()`, and `_shutdown()`.
- Dynamic `ti-sysc`-driven modules come through `omap_hwmod_init_module()`: lookup or allocate the hwmod, derive sysconfig bit layout and offsets from `ti_sysc_module_data`, compare against any static class data, and, if needed, allocate per-module sysconfig/class state and force `_setup()` immediately.

## Dependencies
- Linux core facilities: lists, mutexes, spinlocks, I/O accessors, device tree APIs, memblock/ioremap helpers, common clock framework, and kernel initcall infrastructure.
- OMAP-specific subsystems: `clock.h`, `clockdomain.h`, `powerdomain.h`, `cm*`, `prm*`, `pm.h`, `soc.h`, and device-specific reset helpers from `hdq1w.h`, `mmc.h`, `wd_timer.h`.
- `linux/platform_data/ti-sysc.h` and `dt-bindings/bus/ti-sysc.h` provide the sysc capability/config model used for dynamic module initialization.

## Integration points
- Static SoC data files feed this file through `omap_hwmod_register_links()` with arrays of predeclared hwmods and interconnect links.
- Device tree is consulted in `_init()` and `omap_hwmod_parse_module_range()` to find `ocp` child nodes, register ranges, `ti,hwmods` associations, and per-node setup flags.
- `ti-sysc` integration uses `omap_hwmod_init_module()` to build or validate hwmods from DT-described interconnect target modules, allowing old hwmod data and newer sysc probing to coexist.
- Driver-facing integration is indirect: OMAP device code and runtime PM use the public wrappers rather than calling low-level PRCM helpers directly.

## Risks
- The file itself documents missing validation and incomplete stubs: `_setup_iclk_autoidle()` is mostly a placeholder, and comments note missing state precondition checks and questionable error-code discipline.
- Ordering remains fragile. `_ensure_mpu_hwmod_is_setup()` and the DSS comments elsewhere imply graph setup depends on registration sequence rather than a full dependency solver.
- DT mismatch handling is permissive. `_init()` warns on missing or broken DT mappings but often continues, which can hide incomplete data until a later runtime access fails.
- Dynamic allocation in `omap_hwmod_init_module()` duplicates class/sysconfig state when static and DT-derived data diverge, increasing the chance of split behavior between legacy static data and newer DT-driven instances.

## Test/build signals
- Build signals are mainly compile/link based: this file must satisfy the exported symbols declared in `omap_hwmod.h`, the `omap_postcore_initcall(omap_hwmod_setup_all)` registration, and references from SoC init files and `ti-sysc`.
- Runtime signals come from warnings and debug output: DT lookup failures, sysconfig mismatches, register mapping failures, and duplicate registration all emit `WARN`, `dev_warn`, or `pr_err`.
- No dedicated unit tests are present in this file; confidence depends on booting affected OMAP platforms and exercising module setup, PM transitions, and `ti-sysc` rebinding paths.
