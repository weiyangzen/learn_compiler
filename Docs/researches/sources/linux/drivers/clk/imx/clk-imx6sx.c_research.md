# Research: sources/linux/drivers/clk/imx/clk-imx6sx.c

## Purpose
This file initializes the i.MX6SX clock tree. Compared with smaller i.MX6 variants, it covers a broader mix of domains including dual LCDIFs, dual ENET references, PCIe, GPU, QSPI, M4, audio blocks, and more aggressive boot-time policy for default parents and rates.

## Important APIs/data structures
- `static struct clk_hw **hws` and `static struct clk_hw_onecell_data *clk_hw_data`: registry for `IMX6SX_CLK_*`.
- Divider tables `clk_enet_ref_table`, `post_div_table`, and `video_div_table`.
- Shared counters `share_count_asrc`, `share_count_audio`, `share_count_esai`, `share_count_ssi1/2/3`, and `share_count_sai1/2`.
- `imx6sx_clocks_init(struct device_node *ccm_node)`: main entry point.
- Helpers from `clk.h` and CCF such as `imx_clk_hw_pllv3`, `imx_clk_hw_pfd`, `imx_clk_hw_busy_divider`, `imx_clk_hw_gate2_shared`, and exclusive LVDS gates.
- DT lookup helpers `of_find_node_by_path()` and `of_find_property()` used to detect whether LCDIF1 parents were already assigned in device tree.

## Control flow
The initializer allocates the onecell storage, gets fixed clocks (`ckil`, `osc`, `ipp_di0/1`, `anaclk1/2`), maps the anatop block, registers PLL bypass source muxes, PLLs, bypass muxes, gated PLL outputs, USBPHY pseudo-gates, PCIe/ENET/LVDS helpers, PFDs, fixed-factor derivatives, and PLL4/PLL5 post-dividers.

It then maps the CCM block and constructs the main clock tree: bus selectors, multimedia and peripheral muxes, QSPI, ENET, M4, display, CSI, CKO, LDB, LCDIF1/2, busy dividers for buses, rate dividers for many peripheral roots, and a broad CCGR gate set. After registration, it masks MMDC handshakes, validates the tree, and publishes the OF provider.

The tail contains substantial policy configuration:
- Optionally enables USB PHY gates.
- Forces EIM slow clock to 132 MHz.
- Checks a hard-coded LCDIF1 DT node path to decide whether to override LCDIF1 parentage.
- Assigns LVDS1 to PCIe ref, ENET AHB and ENET refs to specific rates, and several audio domains to fixed parents and sample-friendly rates.
- Sets `vid_sel`, fixes an invalid default CAN parent, raises GPU clocks to use `pll3_pfd0`, routes both QSPI selectors to `pll2_bus`, and finally registers UART clocks.

## Dependencies
- Linux clock framework, DT, MMIO, and bit helper headers.
- Clock IDs from `dt-bindings/clock/imx6sx-clock.h`.
- Local `clk.h` helper layer.
- Optional runtime behavior under `CONFIG_USB_MXS_PHY`.
- DT topology assumptions for fixed inputs and for the LCDIF1 path `/soc/bus@2200000/spba-bus@2240000/lcdif@2220000`.

## Integration points
- Exports the clock tree with `of_clk_add_hw_provider`.
- Uses external fixed clocks `ipp_di0/1`, `anaclk1/2`, `ckil`, and `osc` as named DT inputs.
- Encodes boot-time integration with PCIe by steering `lvds1_sel` to `pcie_ref_125m`.
- Encodes boot-time integration with Ethernet by programming ENET AHB/ref defaults and reference rates.
- Registers UART clocks with `imx_register_uart_clocks()`.
- Avoids overriding LCDIF1 parentage when DT `assigned-clock-parents` is present on the specific LCDIF1 node.

## Risks
- The hard-coded DT path for LCDIF1 is fragile; changes in node hierarchy or address formatting can cause the driver to ignore intended DT assignments or apply defaults unexpectedly.
- Several parent and rate decisions are board-policy assumptions rather than pure hardware description, especially PCIe on LVDS1, ENET rates, CAN parent fixup, and audio sample-rate setup.
- The file programs many fixed rates without checking most return values, so clock framework failures may only surface as later peripheral malfunction.
- Shared gate counters mean multiple logical clocks depend on correct refcount discipline across audio and SSI/SAI consumers.
- The clock tree spans many subsystems, so regressions can be broad even when the change appears local.

## Test/build signals
- Boot-time registration is provided by `CLK_OF_DECLARE(imx6sx, "fsl,imx6sx-ccm", imx6sx_clocks_init)`.
- Internal structural validation uses `imx_check_clk_hws`, `WARN_ON`, and some explicit error logging such as the PCIe parent setup failure path.
- Kconfig and DT content materially change runtime behavior, so successful compilation does not cover the LCDIF1 override branch, USB gate branch, or all peripheral defaults.
- Real validation signals are successful early boot plus correct probe of PCIe, ENET, LCDIF1/2, QSPI, GPU, audio, and UART consumers with expected clock rates.
