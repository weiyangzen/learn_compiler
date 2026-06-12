# Research: sources/linux/drivers/clk/samsung/clk-exynos4412-isp.c

## Purpose
This file implements Common Clock Framework support for the Exynos4412 ISP clock block that sits inside a separate power domain. Unlike the main Exynos4 clock file, it is a runtime platform driver that maps only the ISP-local divider and gate registers and exposes those clocks when the ISP domain is powered.

## Important APIs/data structures
- ISP-local register definitions `E4X12_DIV_ISP0`, `E4X12_DIV_ISP1`, `E4X12_GATE_ISP0`, and `E4X12_GATE_ISP1`.
- `CLKS_NR_ISP` defines the provider clock-ID span up to `CLK_ISP_DIV_MCUISP1`.
- `exynos4x12_clk_isp_save[]` lists registers saved across suspend/resume.
- `exynos4x12_isp_div_clks[]` contains divider definitions for `div_isp0`, `div_isp1`, `div_mcuisp0`, `div_mcuisp1`, and `div_mpwm`.
- `exynos4x12_isp_gate_clks[]` enumerates the ISP functional gates, including FIMC blocks, SMMUs, PWM, watchdog, UART, and SPI.
- `exynos4x12_save_isp` is a `struct samsung_clk_reg_dump *` allocated by `samsung_clk_alloc_reg_dump()`.
- Registration helpers are `samsung_clk_init()`, `samsung_clk_register_div()`, `samsung_clk_register_gate()`, and `samsung_clk_of_add_provider()`.

## Control flow
The module enters through `core_initcall(exynos4x12_isp_clk_init)`, which registers the `exynos4x12-isp-clk` platform driver. When a matching device appears, `exynos4x12_isp_clk_probe()` maps the MMIO resource with `devm_platform_ioremap_resource()`, allocates the suspend snapshot buffer, and creates a Samsung clock provider context for the ISP subtree.

Before touching the registers, probe enables runtime PM and synchronously powers the device with `pm_runtime_get_sync(dev)`. It then registers the local divider clocks, registers the local gate clocks, publishes the provider for DT lookups, and drops the runtime PM reference. Suspend and resume use `dev_get_drvdata()` to recover the provider context and call `samsung_clk_save()` / `samsung_clk_restore()` against the four ISP-local registers.

## Dependencies
- Samsung clock helper layer from `clk.h`.
- Linux platform-driver and PM-runtime infrastructure: `linux/platform_device.h`, `linux/pm_runtime.h`.
- Device-tree clock IDs from `dt-bindings/clock/exynos4.h`.
- The register block must be described as a platform resource on a node compatible with `samsung,exynos4412-isp-clock`.

## Integration points
- Binds to the separate ISP clock domain rather than the main Exynos4 CMU node.
- Exposes ISP-specific clock IDs such as `CLK_ISP_FIMC_ISP`, `CLK_ISP_SPI0_ISP`, and `CLK_ISP_UART_ISP` for camera and ISP drivers.
- Uses runtime PM and late system sleep PM ops so it cooperates with the ISP power domain lifecycle.
- Stores the `samsung_clk_provider` in platform driver data, which suspend/resume callbacks reuse.

## Risks
- Probe ignores the return value of `pm_runtime_get_sync()`, so a failed domain power-up could leave registration running against inaccessible hardware.
- Suspend state is global in `exynos4x12_save_isp`; multiple instances are unlikely but the file is not structured for them.
- Because the file only registers dividers and gates, it assumes parent clocks such as `aclk200` and `aclk400_mcuisp` already exist and are stable.
- Missing or stale ISP save registers would show up only during power-cycle or system-suspend paths.

## Test/build signals
- Build-time probe linkage is visible through the `of_match_table` entry for `samsung,exynos4412-isp-clock`.
- Runtime activation paths are explicit in `pm_runtime_enable()`, `pm_runtime_get_sync()`, and the PM ops tables.
- There are no dedicated tests; practical verification is successful probe plus working ISP peripherals across runtime suspend/resume and system sleep.
