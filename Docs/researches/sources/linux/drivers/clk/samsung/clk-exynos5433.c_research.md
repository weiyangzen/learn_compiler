# Research: sources/linux/drivers/clk/samsung/clk-exynos5433.c

## Purpose
This file implements Common Clock Framework support for the Samsung Exynos5433 SoC. It is primarily a declarative hardware description for the SoC's clock management units (CMUs): it enumerates register offsets, PLL configurations, mux/divider/gate topologies, fixed-rate and fixed-factor sources, CPU clock policies, and per-domain suspend register overrides. It also provides the registration glue that exposes those clock trees to the Linux clock subsystem through either `CLK_OF_DECLARE` early init hooks or a platform driver with runtime/system PM integration.

At a high level, the file describes multiple CMU domains rather than a single clock controller. The covered domains include top-level fabric and many functional blocks such as `top`, `cpif`, `mif`, `peric`, `peris`, `fsys`, `g2d`, `disp`, `aud`, `bus0`, `bus1`, `bus2`, `g3d`, `gscl`, `apollo`, `atlas`, `mscl`, `mfc`, `hevc`, `isp`, `cam0`, `cam1`, and `imem`. Each domain is represented by a `struct samsung_cmu_info` that packages the relevant clock definitions and register lists for the generic Samsung clock framework helpers.

## Important APIs/Data Structures
The file is built around the Samsung clock framework descriptor types declared by the local clock headers:

- `struct samsung_cmu_info`: the central per-domain descriptor. It holds arrays of PLLs, muxes, dividers, gates, fixed clocks, fixed-factor clocks, CPU clocks, register snapshots, optional suspend register presets, clock ID count, and sometimes a representative clock name used by runtime PM-aware registration.
- `struct samsung_pll_clock`, `struct samsung_mux_clock`, `struct samsung_div_clock`, `struct samsung_gate_clock`, `struct samsung_fixed_rate_clock`, `struct samsung_fixed_factor_clock`, and `struct samsung_cpu_clock`: arrays of these objects describe each domain's clock topology.
- `struct samsung_clk_reg_dump`: used in `*_suspend_regs` tables to force known register values for suspend/resume sensitive domains.
- `struct exynos_cpuclk_cfg_data`: used by the `apollo` and `atlas` CPU clock domains to describe divider settings for frequency points.

The file relies heavily on Samsung clock-definition macros from the included headers:

- `PLL(...)`, `MUX(...)`, `MUX_F(...)`, `DIV(...)`, `DIV_F(...)`, `GATE(...)`, `FRATE(...)`, `FFACTOR(...)`, and `CPU_CLK(...)` compress large amounts of clock metadata into static initializers.
- `PNAME(...)` declares reusable parent-name arrays, which are then referenced by mux definitions.
- `CLK_OF_DECLARE(...)` binds a device tree compatible string to an early init function for domains that must be registered during OF clock-provider setup.

Key exported or externally consumed integration APIs used by this file are:

- `samsung_cmu_register_one(np, &cmu_info)`: registers an early-init CMU domain from a device tree node.
- `exynos_arm64_register_cmu_pm(pdev, false)`: platform-driver probe path for PM-aware CMU registration on arm64 Exynos.
- `exynos_arm64_cmu_suspend` / `exynos_arm64_cmu_resume`: runtime PM hooks used by the platform driver.
- `pm_runtime_force_suspend` / `pm_runtime_force_resume`: system sleep noirq wrappers.
- `platform_driver_register(&exynos5433_cmu_driver)`: late registration path for the PM-enabled CMU driver.

Several local data patterns are structurally important:

- `CLKS_NR_*` constants define the size of each clock ID space and are tied to the dt-binding clock IDs from `<dt-bindings/clock/exynos5433.h>`. The comment explicitly states they must equal the last clock ID plus one.
- `*_clk_regs` arrays enumerate register offsets that the generic framework should preserve or inspect.
- `*_suspend_regs` arrays capture suspend-critical overrides for domains where clocks or PLLs must remain enabled.
- `*_cmu_info` objects are the join point where all domain-local arrays become consumable by the generic framework.

## Control Flow
Most of the file has no imperative control flow; it is a static description consumed later by framework helpers. The meaningful execution paths are:

1. Early OF clock-provider registration for selected domains.
   Functions such as `exynos5433_cmu_top_init`, `exynos5433_cmu_cpif_init`, `exynos5433_cmu_mif_init`, `exynos5433_cmu_peric_init`, `exynos5433_cmu_peris_init`, `exynos5433_cmu_apollo_init`, `exynos5433_cmu_atlas_init`, and the `bus0`/`bus1`/`bus2` initializers call `samsung_cmu_register_one(np, &..._cmu_info)`.
   `CLK_OF_DECLARE(...)` binds these initializers directly to compatible strings so registration can occur during early device-tree processing, before normal platform-driver probing.

2. Platform-driver registration for PM-managed domains.
   `exynos5433_cmu_init()` registers `exynos5433_cmu_driver` via `platform_driver_register(...)`, and `core_initcall(exynos5433_cmu_init)` ensures this occurs during core init.
   During probe, `exynos5433_cmu_probe()` delegates entirely to `exynos_arm64_register_cmu_pm(pdev, false)`, which uses the matched `of_device_id.data` pointer to fetch the correct `struct samsung_cmu_info`.

3. Runtime PM and system sleep.
   `exynos5433_cmu_pm_ops` installs `SET_RUNTIME_PM_OPS(exynos_arm64_cmu_suspend, exynos_arm64_cmu_resume, NULL)` and `SET_NOIRQ_SYSTEM_SLEEP_PM_OPS(pm_runtime_force_suspend, pm_runtime_force_resume)`.
   The generic Exynos arm64 CMU PM layer is therefore responsible for saving/restoring the clock state described in each `samsung_cmu_info`, including any `suspend_regs` overrides defined here.

4. Clock tree composition within each domain.
   For any individual clock, the effective path is usually:
   parent source name array (`PNAME`) -> mux selection (`MUX`) -> optional divider stage (`DIV`) -> gate enable (`GATE`) -> consumer-visible clock ID.
   Some domains add PLL roots (`PLL`) or CPU clock wrappers (`CPU_CLK`) on top of that path. The top-level domain is especially foundational because it creates globally reused sources such as `fout_isp_pll`, `fout_aud_pll`, bus/mfc/mphy-derived parents, MMC/UART/SPI serial clocks, and display/audio clock roots that downstream domains reference by name.

5. CPU clock programming in `apollo` and `atlas`.
   These domains define CPU-specific mux/divider trees plus `exynos5433_*clk_d` frequency tables. The `CPU_CLK(...)` descriptors bind the main CPU PLL path and alternate bus PLL path together with per-rate divider recipes, allowing the generic CPU clock support to orchestrate safe parent/divider transitions.

An important whole-file control-flow nuance is that the registration mechanism is intentionally split. Some CMUs are registered early via `CLK_OF_DECLARE`, while others are only reachable through the `exynos5433_cmu_of_match` platform-driver table. That means not every statically defined `*_cmu_info` participates in the same lifecycle or PM path.

## Dependencies
Direct header dependencies:

- `<linux/clk-provider.h>` for Common Clock Framework types and registration support.
- `<linux/mod_devicetable.h>` and `<linux/platform_device.h>` for OF matching and platform driver infrastructure.
- `<linux/pm_runtime.h>` for runtime PM and system sleep wrappers.
- `<linux/slab.h>` is included, though this file itself is largely static-data driven and does not allocate directly.
- `<dt-bindings/clock/exynos5433.h>` for stable clock ID constants consumed by `CLKS_NR_*` and individual clock definitions.
- `"clk.h"`, `"clk-cpu.h"`, `"clk-exynos-arm64.h"`, and `"clk-pll.h"` for Samsung-specific descriptor types, helper macros, PLL rate table support, CPU clock integration, and arm64 Exynos CMU PM registration.

Behavioral dependencies:

- Generic Samsung clock registration helpers must understand every descriptor array embedded in `struct samsung_cmu_info`.
- Device tree must provide matching `compatible` nodes for each CMU domain, and consumers elsewhere in the kernel must use the same clock IDs defined in the dt-binding header.
- The named parent clocks referenced by `PNAME(...)` arrays must either be created in this file or supplied by other already-registered CMU domains. Cross-domain naming consistency is therefore a hard dependency.
- PM correctness depends on the external Exynos arm64 CMU suspend/resume implementation honoring the `clk_regs`, `suspend_regs`, and optional `clk_name` hints provided here.

## Integration Points
This source integrates at four main boundaries:

1. Device tree compatibility strings.
   Early-init domains are bound through `CLK_OF_DECLARE(...)` strings such as `samsung,exynos5433-cmu-top`, `...-cpif`, `...-mif`, `...-peric`, `...-peris`, `...-bus0`, `...-bus1`, `...-bus2`, `...-apollo`, and `...-atlas`.
   PM-managed domains are bound through `exynos5433_cmu_of_match[]`, which includes `...-aud`, `...-cam0`, `...-cam1`, `...-disp`, `...-g2d`, `...-g3d`, `...-fsys`, `...-gscl`, `...-mfc`, `...-hevc`, `...-isp`, `...-mscl`, and `...-imem`.

2. Clock consumer namespace.
   The clock IDs from `<dt-bindings/clock/exynos5433.h>` are the externally visible contract. Device drivers elsewhere in the kernel rely on those IDs to request clocks exported by these CMU domains.

3. Cross-domain parent chaining.
   Many clock names created in one domain are later used as parents in another. Examples include top-level sources such as `mout_bus_pll_user`, `sclk_bus_pll`, `sclk_mphy_pll`, `sclk_mfc_pll`, `aclk_cam1_333`, `aclk_cam1_400`, and `aclk_cam1_552`. This makes the file an SoC-wide integration hub, not an isolated block driver.

4. Power-management infrastructure.
   Domains in the platform-driver path expose `clk_name` and `suspend_regs` so the arm64 Exynos PM helper can keep critical clocks running or restore state across runtime/system suspend. The suspend tables show that some PLLs and bus/serial clocks must be forced on for safe suspend.

## Risks
The largest correctness risk is silent mismatch between static data and hardware reality. Because this file is dominated by declarative tables, a wrong register offset, bit field, parent name, or clock ID can compile cleanly yet break device bring-up, suspend, or dynamic rate changes at runtime.

Specific risk areas:

- `CLKS_NR_*` values must stay synchronized with the last dt-binding clock ID. The file explicitly warns about this; if a new ID is added without updating the count, array sizing and clock-provider registration can become inconsistent.
- Cross-domain parent names are string-based. Typos or registration-order mistakes will not be caught locally and may only surface as missing clocks or bad parent resolution during boot.
- Suspend overrides are hand-coded magic values. They are essential for some domains (`top`, `cpif`, `peric`, `fsys`, `g2d`, `disp`, `aud`, `g3d`, `gscl`, `mscl`, `mfc`, `hevc`, `isp`, `cam0`, `cam1`), but they are also fragile because they encode hardware assumptions outside the typed clock descriptors.
- The split registration model creates lifecycle complexity. A maintainer can easily add or modify a `*_cmu_info` block and forget whether it also needs a `CLK_OF_DECLARE` hook, a platform-driver match entry, PM support, or a representative `clk_name`.
- CPU clock domains (`apollo`, `atlas`) are more sensitive than ordinary mux/divider trees because frequency changes require coherent divider recipes and safe fallback parents. Errors there can destabilize cores rather than a peripheral block.
- Some gates are marked `CLK_IGNORE_UNUSED` or `CLK_SET_RATE_PARENT`; misuse of those flags can mask actual dependency problems or unexpectedly propagate rate changes upward.
- The file contains CMU descriptors that are not all surfaced through the same bottom-level driver table. That asymmetry is intentional, but it makes coverage reviews harder and raises the chance of integration omissions when ports or refactors happen.

## Test/Build Signals
Build signals visible from the source:

- The file is standard kernel C and uses static initializers extensively, so compile-time checking mainly covers type correctness and symbol existence, not semantic correctness of register maps or bit positions.
- Inclusion of `<dt-bindings/clock/exynos5433.h>` and the pervasive use of named `CLK_*` constants provide a useful build-time contract: renames or removals in the binding header will fail compilation here.
- The use of `CLK_OF_DECLARE(...)`, `core_initcall(...)`, `platform_driver_register(...)`, and PM-op macros indicates this file participates in both early boot and runtime PM paths, so boot testing and suspend/resume testing are required in addition to successful compilation.

Runtime validation signals implied by the implementation:

- Successful boot on Exynos5433 with populated clock providers and no unresolved parent-clock warnings is the first integration signal.
- Peripheral domains that depend on serial/media/display clocks (`MMC`, `UFS`, `USB`, `SPI`, `UART`, `I2S`, display, camera, codec blocks) are indirect functional tests of the clock tree definitions here.
- Suspend/resume reliability is a high-value signal because many domains provide explicit `suspend_regs` tables intended to keep critical clocks or PLLs alive.
- CPU frequency transitions on `apollo` and `atlas` clusters are an especially strong validation path for the CPU clock descriptors and divider tables.

There are no self-tests or build scripts in this file. Verification is therefore mostly integration-based: kernel build success, boot logs, clock registration traces, peripheral bring-up, and suspend/resume behavior on real Exynos5433 hardware or a sufficiently faithful platform test environment.
