# Research: sources/linux/drivers/clk/qcom/gcc-ipq5018.c

## Purpose
This file implements the GCC driver for Qualcomm IPQ5018. It defines the platform PLLs, root clock generators, fixed dividers, branch gates, pipe-clock muxes, and reset lines needed to expose the SoC clock topology to Linux. Compared with the older IPQ4019 file, this driver is mostly declarative and uses Qualcomm alpha-PLL helpers rather than custom FEPLL math.

## Important APIs/Data Structures
- `struct clk_alpha_pll` instances (`gpll0_main`, `gpll2_main`, `gpll4_main`, `ubi32_pll_main`) represent primary PLLs sourced from XO.
- `struct clk_alpha_pll_postdiv` instances (`gpll0`, `gpll2`, `gpll4`, `ubi32_pll`) expose read-only post-divider outputs, with `ubi32_pll` marked `CLK_SET_RATE_PARENT`.
- `struct alpha_pll_config ubi32_pll_config` provides the explicit hardware programming values applied during probe for the UBI32 PLL.
- `struct clk_fixed_factor gpll0_out_main_div2` creates a derived divide-by-2 source reused across many parent maps.
- Many `struct clk_rcg2` objects implement programmable root generators for subsystems such as BLSP, GMAC, PCIe, QDSS, QPIC, SDCC, UBI0, USB0, LPASS, Q6, and WCSS.
- `struct clk_regmap_div` instances on GMAC RX/TX paths provide read-only divider stages between RCG sources and branch clocks.
- `struct clk_regmap_mux` and `struct clk_regmap_phy_mux` instances select external pipe clocks for PCIe and USB PHY-related branches.
- `gcc_ipq5018_clks[]` is the main clock registration table, while `gcc_ipq5018_hws[]` exports extra `clk_hw` handles for derived clocks that are not represented only as `clk_regmap`.
- `gcc_ipq5018_resets[]` maps DT reset IDs to hardware reset bits, and `gcc_ipq5018_desc` bundles all registration data for probing.

## Control Flow
- `core_initcall(gcc_ipq5018_init)` registers a platform driver for `qcom,gcc-ipq5018`.
- `gcc_ipq5018_probe()` copies `gcc_ipq5018_desc`, maps the register space with `qcom_cc_map()`, programs `ubi32_pll_main` through `clk_alpha_pll_configure()`, and then finishes registration through `qcom_cc_really_probe()`.
- Once probed, the common clock framework owns rate selection, parent switching, and gate enable/disable through the ops embedded in the RCG, branch, divider, mux, and PLL objects.
- The static parent maps ensure software-visible parent indices match hardware mux select values; the frequency tables on RCGs drive requested-rate selection.

## Dependencies
- Linux common clock framework core types plus Qualcomm-specific helpers from `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap.h`, `clk-regmap-divider.h`, `clk-regmap-mux.h`, and `clk-regmap-phy-mux.h`.
- Qualcomm reset helper definitions from `reset.h`.
- DT binding IDs from `dt-bindings/clock/qcom,gcc-ipq5018.h` and `dt-bindings/reset/qcom,gcc-ipq5018.h`.
- `regmap` APIs for MMIO-backed register access during probe and later framework operations.

## Integration Points
- Bound through the device tree compatible string `qcom,gcc-ipq5018`.
- Supplies clocks to a broad set of clients: BLSP serial engines, GMAC0/1, PCIe0/1, USB0, SDCC1, QPIC, QDSS trace/debug, LPASS, UBI0, Q6, WCSS, and supporting interconnect domains.
- Exposes hardware-derived clocks such as `gpll0_out_main_div2`, `pcnoc_clk_src`, `system_noc_clk_src`, `qdss_dap_sync_clk_src`, `qdss_tsctr_div2_clk_src`, and `eud_at_clk_src` through the `clk_hws` array for consumers that need direct handles.
- Reset mappings integrate the file with subsystem bring-up and teardown for device drivers using GCC-managed resets.

## Risks
- The driver encodes a very large clock and reset surface manually. Parent-map mistakes, wrong offsets, or incorrect frequency tables would not be caught locally and would surface only as broken peripherals or unstable rate changes.
- Probe depends on `clk_alpha_pll_configure()` being applied only to `ubi32_pll_main`; other PLLs are assumed to be usable via their declared register blocks without extra programming in this file.
- Pipe-clock muxes depend on external PHY-provided clock inputs and accurate DT wiring. Misalignment between DT indices and the mux parent tables can break PCIe or USB link bring-up.
- Many branches are marked `CLK_SET_RATE_PARENT`, so rate requests from leaf consumers can propagate upward into shared roots. That is useful, but it increases the chance of unintended coupling between consumers if the tree description is wrong.

## Test/Build Signals
- Build structure is clear: module metadata, OF match table, regmap config, descriptor registration, and a single probe entry point all line up with the standard Qualcomm GCC pattern.
- There are no explicit tests in the file. Validation is primarily integration-based: successful probe, correct PLL configuration, and working consumers across GMAC, PCIe, USB, storage, debug, and wireless blocks.
- The presence of both `clks` and `clk_hws` tables is a useful signal that this driver expects some derived clocks to be consumed directly, so build or runtime failures around missing clock IDs would likely show up quickly during consumer probe.
