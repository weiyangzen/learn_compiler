# Research: sources/linux/drivers/clk/imx/clk-imx6ul.c

## Purpose
This file implements the i.MX6UL and i.MX6ULL clock driver. It builds a shared clock tree with conditional branches for differences between 6UL and 6ULL, including SIM versus EPDC paths, optional ESAI support, ENET reference routing through IOMUXC GPR bits, and variant-specific gate handling.

## Important APIs/data structures
- `static struct clk_hw **hws` and `static struct clk_hw_onecell_data *clk_hw_data`: hardware-clock table indexed by `IMX6UL_CLK_*` and `IMX6ULL_*` IDs.
- Variant detectors `clk_on_imx6ul()` and `clk_on_imx6ull()`.
- Divider tables `clk_enet_ref_table`, `post_div_table`, and `video_div_table`.
- ENET GPR-mux description arrays `enet1_ref_sels`, `enet1_ref_sels_table`, `enet2_ref_sels`, and matching masks for `imx_clk_gpr_mux`.
- Shared counters `share_count_asrc`, `share_count_audio`, `share_count_sai1/2/3`, and `share_count_esai`.
- Main initializer `imx6ul_clocks_init(struct device_node *ccm_node)`.

## Control flow
The file declares mux-parent arrays for the common and variant-specific branches, then `imx6ul_clocks_init()` allocates the onecell registry, gets fixed inputs (`ckil`, `osc`, `ipp_di0/1`), maps anatop, registers PLL bypass-source muxes, PLLs, bypass muxes, primary outputs, USBPHY pseudo-gates, PFDs, ENET reference dividers/gates, PLL4/PLL5 post-dividers, and fixed-factor helpers.

After mapping the CCM block, it registers top-level CPU/bus muxes, peripheral selectors, audio/QSPI/LDB/display muxes, variant-specific SIM or EPDC muxes, ENFC, CSI, CKO, LDB div selectors, busy `periph`/`periph2` muxes, many peripheral dividers, and the CCGR gate tree. Variant branches choose whether to expose ESAI and whether the `/0x34` display-related selectors represent SIM or EPDC.

At the tail, the driver masks MMDC handshake updates, obtains fixed `enet*_ref_pad` inputs, creates GPR-backed ENET reference muxes, validates the tree, and installs the hardware provider. It then performs a guarded bus retuning sequence: lower AHB to 99 MHz, temporarily reroute `periph`, switch `periph_pre` to `pll2_bus`, restore AHB to 132 MHz, and move `perclk` to `osc`. It also programs ENET ref rates to 50 MHz, CSI to 24 MHz, optionally enables `AIPSTZ3` on i.MX6ULL, optionally enables USB PHY gates, fixes the CAN parent, chooses SIM or EPDC pre-parent by variant, selects ENFC from `pll2_pfd2`, sets ENET reference muxes to the internal 125 MHz branches, and registers UART clocks.

## Dependencies
- Linux clock framework, DT, MMIO, and provider headers.
- `linux/mfd/syscon/imx6q-iomuxc-gpr.h` for ENET GPR bit definitions.
- Clock IDs from `dt-bindings/clock/imx6ul-clock.h`.
- Local helper layer in `clk.h`.
- Optional runtime branches for `CONFIG_USB_MXS_PHY`.
- DT-provided fixed clocks `ckil`, `osc`, `ipp_di0`, `ipp_di1`, `enet1_ref_pad`, and `enet2_ref_pad`.

## Integration points
- Exports the tree via `of_clk_add_hw_provider`.
- Programs IOMUXC GPR1 through `imx_clk_gpr_mux` so ENET reference consumers can choose between internal 125 MHz and pad-supplied references.
- Distinguishes i.MX6UL from i.MX6ULL at runtime and registers different muxes and defaults accordingly.
- Registers UART aliases through `imx_register_uart_clocks()`.
- Sets policy defaults for ENET, CSI, CAN, SIM/EPDC, and bus topology that many downstream peripheral drivers rely on without explicit per-board clock assignments.

## Risks
- The AHB/periph reparent sequence is safety-critical; the file explicitly lowers AHB first because the parent change would otherwise transiently violate the hardware maximum.
- The dual-variant design means a change to common code can silently affect either 6UL or 6ULL-specific branches.
- ENET routing depends on both clock-tree setup and GPR bit programming; mismatches between DT fixed inputs and GPR mux state can break Ethernet timing in non-obvious ways.
- Several boot-time rate and parent changes ignore return codes, so runtime failures may appear only as peripheral instability.
- Optional enabling of `AIPSTZ3` only on i.MX6ULL is a hidden variant-specific requirement that is easy to miss in refactors.

## Test/build signals
- Boot registration is wired through `CLK_OF_DECLARE(imx6ul, "fsl,imx6ul-ccm", imx6ul_clocks_init)`.
- Structural validation relies on `imx_check_clk_hws`, `WARN_ON`, and successful provider registration.
- Variant coverage requires both i.MX6UL and i.MX6ULL runtime exercise because compile-time success does not validate the `clk_on_imx6ul()` / `clk_on_imx6ull()` branches.
- Useful runtime signals include correct AHB retuning, working ENET reference output/input routing, CSI bring-up at 24 MHz, and successful probe of CAN, SIM or EPDC, USB PHY, UART, and storage consumers.
