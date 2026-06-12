# Research: sources/linux/drivers/clk/mediatek/clk-mtk.c

## Purpose
This file is the shared MediaTek clock-controller registration layer. It allocates `clk_hw_onecell_data`, registers fixed/factor/composite/divider/gate clock groups described by `struct mtk_clk_desc`, exposes the OF clock provider, and optionally hooks reset-controller registration and runtime PM into a single probe path.

## Important APIs/data structures
- `mtk_alloc_clk_data()`, `mtk_devm_alloc_clk_data()`, `mtk_free_clk_data()` manage the `clk_hw_onecell_data` container and initialize every slot to `ERR_PTR(-ENOENT)`.
- `mtk_clk_register_fixed_clks()`, `mtk_clk_register_factors()`, `mtk_clk_register_composites()`, and `mtk_clk_register_dividers()` translate MediaTek descriptor tables into Common Clock Framework registrations.
- `struct mtk_composite` is materialized into a `clk_mux`, `clk_gate`, and `clk_divider` and then wrapped by `clk_hw_register_composite()`.
- `__mtk_clk_simple_probe()` and `__mtk_clk_simple_remove()` are the central lifecycle routines used by both `mtk_clk_simple_probe()` and `mtk_clk_pdev_probe()`.
- `mtk_clk_get_hwv_regmap()` resolves the optional `"mediatek,hardware-voter"` phandle for mux code that supports HW voter registers.

## Control flow
- Probe starts by resolving `struct mtk_clk_desc` from OF match data or a `platform_device_id`.
- If composite or divider clocks exist, the function maps the MMIO window, using `devm_platform_ioremap_resource()` or `of_iomap()` when `shared_io` is set.
- If `need_runtime_pm` is true, probe enables runtime PM and forces a resume before clock registration.
- The file then registers clock groups in dependency order: fixed clocks, factors, muxes, composites, dividers, gates, optional notifier, OF provider, and finally the reset controller.
- Any failure unwinds previously registered groups in reverse order; remove performs the same reverse teardown and deletes the OF provider.

## Dependencies
- Common Clock Framework helpers from `<linux/clk-provider.h>`.
- OF, platform, PM runtime, and syscon/regmap helpers.
- Local MediaTek helpers in `clk-gate.h`, `clk-mux.h`, `reset.h`, and `clk-mtk.h`.

## Integration points
- Exported symbols make this the reusable backbone for many MediaTek clock drivers.
- `struct mtk_clk_desc` lets SoC-specific drivers plug in descriptor arrays without re-implementing probe logic.
- Reset-controller registration is delegated to `mtk_register_reset_controller_with_dev()` when `rst_desc` is populated.

## Risks
- The probe path is highly order-dependent; descriptor mistakes can create partially registered clock trees and difficult unwind cases.
- The composite registration error path checks `clk_data->hws[mcs->id]` instead of the current entry's ID, which looks like a cleanup bug and could skip unregistering some already-created composites after a later failure.
- `shared_io` uses raw `of_iomap()` and explicit `iounmap()`, so ownership differs from the normal devm path.

## Test/build signals
- Built as a GPL kernel object and exports multiple symbols for other MediaTek clock drivers.
- No self-test or KUnit hooks appear here; validation is mainly build-time plus probe success on matching DT nodes.
- Successful integration depends on descriptor consistency, OF resources, and CCF registration succeeding under kernel probe.
