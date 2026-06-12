# Research: sources/linux/drivers/clk/samsung/clk-exynos8895.c

## Purpose
This file defines common clock framework support for the Exynos8895 SoC across the TOP, PERIS, FSYS0, FSYS1, PERIC0, and PERIC1 clock domains. It converts the SoC’s CMU register map and parent/child clock relationships into Samsung clock-framework tables so Linux can register and expose these clocks to device-tree consumers.

## Important APIs and Data Structures
`struct samsung_cmu_info` is again the organizing structure for each domain. `top_cmu_info` aggregates PLL, mux, divider, fixed-factor, and gate clocks, while the peripheral domains mostly aggregate mux and gate clocks with register lists and clock ID counts.

`struct samsung_pll_rate_table` is used heavily in TOP for the shared PLLs (`pll_shared0_rate_table[]` through `pll_shared4_rate_table[]`). Unlike the Exynos850 TOP file, this one includes explicit rate tables for its core shared PLLs.

`PNAME(...)` parent arrays define the actual topology between oscillator inputs, shared PLL derivatives, and domain bus/peripheral clocks. `top_fixed_factor_clks[]` introduces derived clocks such as divided shared PLL outputs that are then reused broadly as mux parents.

`CLK_OF_DECLARE(...)` registers `CMU_TOP` and `CMU_PERIS` early through `exynos8895_cmu_top_init` and `exynos8895_cmu_peris_init`. The rest of the domains are attached through the later platform driver path.

`exynos_arm64_register_cmu(dev, np, info)` is again the operative API that turns the static domain descriptions into runtime clock providers.

## Control Flow
The file is mostly declarative. For each supported domain it builds register offset lists, parent-name arrays, clock descriptor arrays, and then a `struct samsung_cmu_info`.

The TOP domain is the richest section. It declares shared PLL lock/control registers, rate tables, fixed-factor derivatives, many bus/peripheral muxes, a wide divider table, and gates for a large portion of SoC-wide distribution clocks.

Initialization has two stages:

Early stage: `CLK_OF_DECLARE(exynos8895_cmu_top, ...)` registers TOP first because other domains depend on TOP-generated clocks. `CLK_OF_DECLARE(exynos8895_cmu_peris, ...)` also runs early because the comment states PERIS is needed for the MCT timer.

Platform stage: `core_initcall(exynos8895_cmu_init)` registers `exynos8895_cmu_driver`. During `exynos8895_cmu_probe`, the code fetches the matched `samsung_cmu_info` from `of_device_get_match_data(dev)` and registers the requested FSYS0, FSYS1, PERIC0, or PERIC1 domain. There is no custom per-domain probe logic; all domain differences live in the data tables.

This file does not define CPU cluster clock handling. Its control flow is therefore simpler than Exynos850’s: there are no CPU clock transition descriptors or special manual-PLL cluster blocks.

## Dependencies
Kernel dependencies are the standard clock and device-tree headers: `linux/clk-provider.h`, `linux/of.h`, `linux/platform_device.h`, and `linux/mod_devicetable.h`.

Samsung-specific dependencies are `"clk.h"` and `"clk-exynos-arm64.h"`, which provide the table macros and the common Arm64 CMU registration helper.

Clock ID definitions come from `<dt-bindings/clock/samsung,exynos8895.h>`. The `CLKS_NR_TOP`, `CLKS_NR_FSYS0`, `CLKS_NR_FSYS1`, `CLKS_NR_PERIC0`, `CLKS_NR_PERIC1`, and `CLKS_NR_PERIS` constants depend on that binding staying synchronized with the arrays exported here.

The static topology also depends on external parent names such as `oscclk` and on internally derived names like `dout_cmu_shared0_div2`, `bus`, and per-domain `dout_cmu_*` outputs. Those names are the glue across domains and helper code.

## Integration Points
Integration with the rest of the kernel is primarily through device-tree compatibles: `samsung,exynos8895-cmu-top`, `samsung,exynos8895-cmu-peris`, `samsung,exynos8895-cmu-fsys0`, `samsung,exynos8895-cmu-fsys1`, `samsung,exynos8895-cmu-peric0`, and `samsung,exynos8895-cmu-peric1`.

TOP acts as the upstream provider for many downstream clocks. The peripheral-domain `samsung_cmu_info` structures use `.clk_name = "bus"`, indicating those domains expose or depend on a bus root clock abstraction once registered.

PERIS is called out as an early dependency for the MCT timer, so timer bring-up depends on this file’s early PERIS registration path rather than the general platform-driver path.

FSYS and PERIC domains integrate directly with storage and peripheral controller consumers: UFS, MMC, PCIe, USB DRD, UART, USI, SPI camera links, and Speedy. The file itself only declares those clocks, but it is the binding layer that makes them visible to their functional drivers.

## Risks
The main risk is incorrect declarative data. This file contains very large arrays of register offsets, parents, and gate bits; any off-by-one, wrong bit index, or bad parent ordering can produce runtime clock failures with no local control-flow clue.

The shared PLL rate tables are a concentrated risk area. If any `samsung_pll_rate_table` entry is incorrect, the registered PLL may accept wrong rates or fail to meet timing assumptions for multiple downstream domains because TOP distributes clocks widely.

Early-domain dependency mistakes are another risk. Since TOP and PERIS register through `CLK_OF_DECLARE` and the rest register later, moving a dependency to the wrong stage can break boot-time consumers like the MCT timer or any driver that resolves clocks before the platform CMU driver probes.

The use of generic `.clk_name = "bus"` on non-TOP domains suggests implicit conventions in the helper framework. If those conventions change, or if another domain expects a more specific root name, integration can fail in subtle ways that are not obvious from this file alone.

As with other Samsung clock drivers, there is little procedural validation here. Most failures will appear only when a consumer enables, rates, or re-parents a clock.

## Test and Build Signals
Compile-time validation comes from header consistency: the file must match Samsung clock helper macros and the Exynos8895 device-tree clock binding IDs. Any identifier drift will surface as a build failure.

Boot-time registration is the main runtime signal. TOP and PERIS should initialize during early device-tree clock setup, while FSYS0, FSYS1, PERIC0, and PERIC1 should bind through `exynos8895_cmu_driver` at `core_initcall` time.

Subsystem-level smoke tests would include checking that storage, PCIe, USB, UART, and USI consumers can acquire and enable their clocks, and that PERIS-dependent timing infrastructure comes up early enough in boot.

The file has no built-in tests or explicit logging path beyond framework behavior, so effective validation depends on successful boot, clock-tree inspection, and exercising downstream devices that consume the exported clocks.
