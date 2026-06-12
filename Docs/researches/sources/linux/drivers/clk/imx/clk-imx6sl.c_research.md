# Research: sources/linux/drivers/clk/imx/clk-imx6sl.c

## Purpose
This file initializes the i.MX6SL clock tree and also provides a special wait-mode clock transition helper for an ARM/IPG ratio erratum. It sets up PLLs, PFDs, bus clocks, LCDIF/EPDC paths, audio roots, and peripheral gates, then exports them as a DT clock provider.

## Important APIs/data structures
- `static struct clk_hw **hws` and `static struct clk_hw_onecell_data *clk_hw_data`: `clk_hw` registry for `IMX6SL_CLK_*` IDs.
- `static void __iomem *ccm_base` and `static void __iomem *anatop_base`: persistent register bases reused by the wait-mode helper.
- Divider tables `clk_enet_ref_table`, `post_div_table`, and `video_div_table`.
- Shared-gate counters `share_count_ssi1`, `share_count_ssi2`, `share_count_ssi3`, and `share_count_spdif`.
- Wait/erratum helpers:
  - `imx6sl_get_arm_divider_for_wait()`
  - `imx6sl_enable_pll_arm(bool enable)`
  - `imx6sl_set_wait_clk(bool enter)`
- Clock constructors such as `imx_clk_hw_pllv3`, `imx_clk_hw_pfd`, `imx_clk_hw_fixup_mux`, `imx_clk_hw_busy_divider`, and `imx_clk_hw_gate2_shared`.

## Control flow
The file first defines parent arrays and divider tables, then implements the low-power helper path. `imx6sl_set_wait_clk()` computes a safe ARM divider for WAIT mode, temporarily forces PLL1 on when required, saves/restores `CACRR`, and polls `CDHIPR` until the ARM podf transition completes. This is separate from normal common-clock operations because the code comment states clk APIs cannot be used safely in the idle thread.

`imx6sl_clocks_init()` allocates the onecell array, obtains fixed clocks (`ckil`, `osc`, `anaclk1`), maps the `anatop` block, registers PLL bypass muxes and PLL outputs, forces PLLs out of bypass by selecting their PLL parents, creates USBPHY pseudo-gates, post-dividers, PFDs, fixed factors, then maps the CCM block and registers top-level muxes, dividers, busy dividers, and CCGR gates for buses and peripherals.

At the tail, the function masks MMDC CH0 handshake updates with `imx_mmdc_mask_handshake(base, 0)`, validates the registry with `imx_check_clk_hws`, installs the OF provider, forces AHB to 132 MHz, optionally enables USB PHY gates under `CONFIG_USB_MXS_PHY`, and sets default parents for SPDIF and LCDIF clocks before calling `imx_register_uart_clocks()`.

## Dependencies
- Linux clock framework and DT/MMIO infrastructure.
- `linux/clk/imx.h` plus local `clk.h` helpers for i.MX-specific mux fixups and busy dividers.
- Clock ID definitions from `dt-bindings/clock/imx6sl-clock.h`.
- External fixed clocks named `ckil`, `osc`, and `anaclk1`.
- Optional USB PHY bring-up path behind `CONFIG_USB_MXS_PHY`.

## Integration points
- Exports the full clock set through `of_clk_add_hw_provider`.
- `imx6sl_set_wait_clk(bool enter)` is an integration hook for low-power or platform code that needs the WAIT-mode erratum workaround.
- Uses `imx_register_uart_clocks()` to make UART aliases visible to serial consumers.
- Programs boot-time defaults for AHB, SPDIF parentage, LCDIF pixel source, and LCDIF AXI source that downstream display and audio blocks depend on.
- Shared gate counters deliberately model multi-function CCGR entries so different logical consumers can coordinate a single hardware gate.

## Risks
- The wait-mode helper directly manipulates PLL and divider registers and busy-waits for lock/busy bits; incorrect sequencing here can break suspend/idle transitions rather than ordinary probe-time clock setup.
- The file relies on persistent global MMIO bases for later low-power transitions, so future changes must preserve their lifetime and initialization order.
- Parent/rate defaults for LCDIF and SPDIF are not DT-driven in this file, so board-specific expectations can diverge from the hard-coded setup.
- `WARN_ON` on failed mappings does not stop all later work.
- Shared-gate modeling means misuse of refcounts can keep audio clocks enabled or disabled unexpectedly across logical users.

## Test/build signals
- Boot binding is through `CLK_OF_DECLARE(imx6sl, "fsl,imx6sl-ccm", imx6sl_clocks_init)`.
- Internal structural checks are `imx_check_clk_hws`, `WARN_ON`, return-value checking for the AHB rate set, and optional USB gate enables.
- A successful build proves only symbol and macro consistency; meaningful runtime validation requires early boot on i.MX6SL hardware plus suspend/WAIT-mode exercise for `imx6sl_set_wait_clk()`.
- Peripheral probe success for LCDIF, EPDC, SPDIF, UART, USDHC, and USB PHY consumers is a practical downstream signal that the configured parents and dividers are coherent.
