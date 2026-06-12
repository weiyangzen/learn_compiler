# Research: sources/linux/drivers/clk/samsung/clk-exynos5-subcmu.c

## Purpose
This file provides the generic Exynos5 “sub-CMU” mechanism used for clocks that belong to power-domain-specific hardware blocks but must still integrate with the top-level Samsung clock provider. It bridges the early main clock-controller init path and later platform-driver probing for per-domain clock fragments.

## Important APIs/data structures
- Global state `ctx`, `cmu`, and `nr_cmus` captures the main Samsung clock provider and the array of `struct exynos5_subcmu_info` descriptors passed in by the parent clock driver.
- `struct exynos5_subcmu_reg_dump` and `struct exynos5_subcmu_info` come from `clk-exynos5-subcmu.h`.
- `exynos5_subcmu_clk_save()` snapshots a register, writes masked fallback values, then retains only the masked bits in `save`.
- `exynos5_subcmu_clk_restore()` merges the saved bits back into the live register image on resume.
- `exynos5_subcmu_defer_gate()` pre-populates clock lookups with `ERR_PTR(-EPROBE_DEFER)` for gate IDs that will be registered later.
- Public API `exynos5_subcmus_init()` is called by the main Exynos5 clock drivers.
- Runtime lifecycle is handled by `exynos5_subcmu_probe()`, `exynos5_subcmu_suspend()`, `exynos5_subcmu_resume()`, `exynos5_clk_register_subcmu()`, and `exynos5_clk_probe()`.

## Control flow
The main Exynos5 clock driver calls `exynos5_subcmus_init(ctx, nr_cmus, cmu_array)` very early. That stores the global provider pointer, records the descriptor array, marks each sub-CMU gate clock ID as deferred in the provider lookup table, and saves/forces each sub-CMU suspend register into a known masked state.

Later, `core_initcall(exynos5_clk_drv_init)` registers two platform drivers. The `exynos5-clock` driver binds to the main clock-controller DT node and `exynos5_clk_probe()` scans all `samsung,exynos4210-pd` power-domain nodes, matching each node’s `label` property against `info->pd_name`. For each match it allocates a child `platform_device`, binds it into the generic power-domain framework with `of_genpd_add_device()`, and points its driver data at the matching `exynos5_subcmu_info`.

When the child `exynos5-subcmu` platform device probes, `exynos5_subcmu_probe()` powers the domain with runtime PM, temporarily assigns `ctx->dev = dev`, and registers the descriptor’s divider and gate tables into the shared provider context. Suspend/resume callbacks serialize save/restore with `ctx->lock` because they modify the main provider’s shared MMIO region.

## Dependencies
- Samsung clock core from `clk.h`.
- Exynos5 sub-CMU descriptor contract from `clk-exynos5-subcmu.h`.
- Linux platform bus, device-tree, runtime PM, and generic power-domain APIs: `platform_device.h`, `of.h`, `pm_runtime.h`, `pm_domain.h`.
- Parent Exynos5 clock drivers such as `clk-exynos5250.c` and `clk-exynos5420.c` must call `exynos5_subcmus_init()`.

## Integration points
- Binds to top-level nodes compatible with `samsung,exynos5250-clock`, `samsung,exynos5420-clock`, and `samsung,exynos5800-clock`.
- Dynamically creates `exynos5-subcmu` child devices for power domains identified by `label` strings in `samsung,exynos4210-pd` nodes.
- Lets late-probed gate clocks participate in the same lookup namespace as the main provider by publishing deferred placeholders first.
- Shares one `samsung_clk_provider` across main CMU and sub-CMU registration, which is why suspend operations lock `ctx->lock`.

## Risks
- The file uses global static state, so it assumes a single active Exynos5 clock-provider instance.
- Power-domain matching depends on free-form DT `label` strings; renaming a label breaks registration without a compile-time signal.
- `platform_device_add()` failures after `of_genpd_add_device()` would make integration debugging subtle because creation is partially staged.
- Deferred lookup placeholders avoid early consumers succeeding too soon, but an omitted child probe would leave IDs permanently unresolved.
- The save helper both snapshots and overwrites registers, so an incorrect `mask` or `value` in the descriptor can change live hardware behavior before probe.

## Test/build signals
- Build-time presence is visible from `core_initcall(exynos5_clk_drv_init)` and the two platform-driver structures.
- Runtime signals are successful child device creation per power domain and successful registration of deferred gate IDs when domains probe.
- PM coverage is explicit via `SET_RUNTIME_PM_OPS` and `SET_LATE_SYSTEM_SLEEP_PM_OPS`.
- There are no dedicated unit tests; validation depends on power-domain probe success and suspend/resume correctness for DISP/GSC/G3D/MFC/MSCL-style blocks.
