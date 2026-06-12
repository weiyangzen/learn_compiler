# Research: sources/linux/drivers/clk/imx/clk-imx5.c

## Purpose
This file builds the i.MX5 clock tree for three SoC families: i.MX50, i.MX51, and i.MX53. It provides a shared base initializer for common CCM clocks, then layers SoC-specific PLL, mux, divider, and gate registration on top before publishing the clocks through the legacy onecell provider interface.

## Important APIs/data structures
- `static struct clk *clk[IMX5_CLK_END]`: central registry indexed by `dt-bindings/clock/imx5-clock.h` IDs.
- `static struct clk_onecell_data clk_data`: exported clock-provider payload for device tree consumers.
- `mx5_clocks_common_init(void __iomem *ccm_base)`: shared constructor for fixed clocks, common muxes/dividers, critical gates, and many peripheral roots.
- `mx50_clocks_init`, `mx51_clocks_init`, `mx53_clocks_init`: SoC entry points bound with `CLK_OF_DECLARE(...)`.
- Clock-constructor helpers from `clk.h` such as `imx_clk_pllv2`, `imx_clk_mux`, `imx_clk_divider`, `imx_clk_gate2`, `imx_clk_gate2_flags`, `imx_clk_cpu`, and `imx_clk_fixed_factor`.
- Direct register access via CCM register-offset macros like `MXC_CCM_CBCDR`, `MXC_CCM_CSCMR1`, `MXC_CCM_CCGR*`, and raw `readl`/`writel` for revision-specific policy bits.

## Control flow
The file starts by declaring parent-name arrays that encode mux topology, then exposes one shared initializer and three SoC-specific initializers. `mx5_clocks_common_init()` first obtains fixed sources (`ckil`, `osc`, `ckih1`, `ckih2`), registers common bus clocks, peripheral roots, serial/audio/display related dividers, and a large set of CCGR gates. It also registers a few `clkdev` aliases and forces the USB PHY path onto the oscillator.

Each SoC-specific init function maps PLL register blocks with `ioremap`, maps the CCM block with `of_iomap`, creates the SoC PLL outputs, and calls `mx5_clocks_common_init()`. After the shared tree exists, the function adds SoC-specific branches:
- `mx50_clocks_init()` adds i.MX50 bus semantics, SDHC selection, USB PHY gates, extra UART/I2C clocks, and CKO outputs.
- `mx51_clocks_init()` adds periph APM, IPU/TVE routing, MIPI-related gates, SPDIF1, and writes power-saving bits to `CCDR` and `CLPCR`.
- `mx53_clocks_init()` adds PLL4-based display/LDB paths, CAN, SATA, FIRI, IEEE1588, and CPU clock registration through `imx_clk_cpu`.

Each init ends by validating the array with `imx_check_clocks`, installing the OF provider via `of_clk_add_provider`, setting critical parent/rate defaults such as SDHC roots and USBOH3 rate, printing silicon revision while temporarily enabling `IIM`, and registering UART clocks with `imx_register_uart_clocks()`.

## Dependencies
- Linux common clock framework headers: `linux/clk.h`, `linux/clk-provider.h`, `linux/clkdev.h`.
- Device tree and MMIO helpers: `linux/of.h`, `linux/of_address.h`, `linux/io.h`.
- SoC revision support: `soc/imx/revision.h`.
- Clock ID contract: `dt-bindings/clock/imx5-clock.h`.
- Internal i.MX clock helper layer in local `clk.h`.
- Runtime dependence on valid CCM and DPLL register mappings and on external fixed clocks named in DT.

## Integration points
- Exports clocks to DT consumers through `of_clk_add_provider(np, of_clk_src_onecell_get, &clk_data)`.
- Registers `cpu0` and `gpc_dvfs` aliases through `clk_register_clkdev`.
- Couples to silicon-revision reporting through `imx_print_silicon_rev`, `mx51_revision()`, and `mx53_revision()`.
- Supplies UART clock setup to the serial subsystem through `imx_register_uart_clocks()`.
- Hard-codes several initial parent and rate decisions that downstream peripheral drivers implicitly rely on, especially SDHC, USBOH3, CAN, step clock, and display paths.

## Risks
- The file mixes generic clock registration with direct register writes and SoC errata workarounds, so incorrect sequencing can leave clocks running from unsafe or unintended parents.
- Several defaults are policy decisions rather than pure hardware description, such as forcing SDHC to PLL2, forcing the USB PHY path to `osc`, and selecting `lp_apm` for some low-power paths.
- `WARN_ON` on failed mappings does not fully recover; later registration may proceed with invalid assumptions.
- i.MX51 power-saving register writes are undocumented in-code beyond comments and could be easy to regress if refactored.
- The single global `clk[]` array is reused across three SoC initializers, so the file depends on the correct `CLK_OF_DECLARE` entry point and matching compatible string.

## Test/build signals
- Build-time binding is explicit through `CLK_OF_DECLARE(imx50_ccm, ...)`, `CLK_OF_DECLARE(imx51_ccm, ...)`, and `CLK_OF_DECLARE(imx53_ccm, ...)`.
- Structural validation is limited to `imx_check_clocks(clk, ARRAY_SIZE(clk))`, `WARN_ON`, and return values from parent/rate programming that are mostly ignored.
- Successful boot-time operation is signaled indirectly by silicon-revision printing, UART registration, and downstream peripheral bring-up.
- The file has no local unit tests; realistic verification is kernel build coverage plus early-boot probing on i.MX50/51/53 boards with DT clock consumers.
