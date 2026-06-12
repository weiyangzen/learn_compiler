# Research: sources/linux/drivers/clk/qcom/gcc-ipq5210.c

## Purpose
This file implements the GCC driver for Qualcomm IPQ5210. It describes the SoC-wide clock tree for PCIe, USB, QUPv3 serial engines, SDCC, NSS, QPIC, PON timing, LPASS, UNIPHY, MDIO/GEPHY, and debug fabrics, then registers the associated resets with the Qualcomm common clock controller framework.

## Important APIs/Data Structures
- `struct clk_alpha_pll` definitions for `gpll0_main`, `gpll2_main`, and `gpll4_main` provide the primary synthesized sources. `gpll4_main` is flagged `CLK_IS_CRITICAL` because boot firmware may leave consumers dependent on it before kernel consumers exist.
- `struct clk_alpha_pll_postdiv gpll0` and `gpll2`, plus fixed-factor helpers `gpll0_div2`, `gcc_xo_div4_clk_src`, and `gcc_pon_tm_div_clk_src`, create derived reusable sources exported to other clock nodes.
- Parent routing is captured in multiple `parent_map` / `clk_parent_data` arrays, including special cases for NSS common clock input, sleep clock, XO, and PHY-provided pipe clocks.
- `struct clk_rcg2` instances implement programmable roots for PCIe AXI/rechange clocks, QUPv3 serial engines, SDCC, NSS, USB, QDSS, QPIC, PON timing, LPASS, and bus fabric clocks.
- `struct clk_regmap_div` instances such as `gcc_nssnoc_memnoc_div_clk_src` and `gcc_usb0_mock_utmi_div_clk_src` expose read-only divider stages.
- `struct clk_regmap_phy_mux` instances for `gcc_pcie0_pipe_clk_src`, `gcc_pcie1_pipe_clk_src`, and `gcc_usb0_pipe_clk_src` select externally supplied PHY pipe clocks.
- `gcc_ipq5210_clocks[]`, `gcc_ipq5210_hws[]`, and `gcc_ipq5210_resets[]` are the exported registration tables, with `gcc_ipq5210_hws[]` specifically exposing `gpll0_div2`, `gcc_xo_div4_clk_src`, and `gcc_pon_tm_div_clk_src`.

## Control Flow
- `core_initcall(gcc_ipq5210_init)` registers the platform driver for compatible string `qcom,gcc-ipq5210`.
- `gcc_ipq5210_probe()` is simple: it delegates directly to `qcom_cc_probe()` with `gcc_ipq5210_desc`.
- During probe, the common Qualcomm clock controller infrastructure maps the register space using `gcc_ipq5210_regmap_config`, registers all clock providers, and registers reset controls.
- After registration, normal clock framework operations drive enable, disable, parent selection, and rate propagation through the declared ops on each PLL, RCG, divider, branch, and mux node.

## Dependencies
- Linux clock framework core and Qualcomm helper layers from `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap.h`, `clk-regmap-divider.h`, `clk-regmap-mux.h`, and `clk-regmap-phy-mux.h`.
- Reset integration through `reset.h`.
- Device-tree contracts from `dt-bindings/clock/qcom,ipq5210-gcc.h` and `dt-bindings/reset/qcom,ipq5210-gcc.h`.
- `regmap` for register-backed clock controller access.

## Integration Points
- Activated by the device tree compatible `qcom,gcc-ipq5210`.
- Supplies clocks for major peripheral families: PCIe0/1 including pipe and rechange clocks, USB0 including pipe and mock-UTMI paths, QUPv3 serial engines, SD/eMMC, QPIC, NSS and its interconnects, PON timing, LPASS, and UNIPHY/GEPHY support clocks.
- Depends on external inputs declared in DT such as XO, sleep clock, NSS common clock, and PHY pipe clocks.
- Exposes resets for GCC-managed blocks so consumer drivers can assert/deassert subsystem resets in sync with clock enablement.

## Risks
- The file is almost entirely a large declarative hardware map. The main failure mode is inaccurate register offsets, parent selection tables, or binding IDs rather than algorithmic bugs.
- `gpll4_main` is kept critical specifically because the kernel currently lacks some consumers while firmware may still rely on the PLL. If that assumption changes and the flag is removed too early, bootloader-initialized users could break.
- Several parent tables reuse the same underlying hardware clock in multiple semantic roles, such as `gpll0` appearing as both main and aux-like parents in mappings. Incorrect interpretation by future maintainers could introduce subtle mux regressions.
- Pipe-clock muxes and external parent indices make the driver sensitive to DT correctness and PHY integration order.

## Test/Build Signals
- The probe path follows the standard Qualcomm GCC pattern with OF match table, regmap config, `qcom_cc_desc`, and module metadata, which is a good build-time consistency signal.
- There are no explicit tests or runtime assertions in the file. Verification is integration-driven: successful probe, visible clocks/resets, and working PCIe, USB, serial, storage, NSS, and debug subsystems.
- The explicit `clk_hws` exports and `CLK_IS_CRITICAL` markings are important runtime signals that some derived clocks and firmware-dependent roots must remain available even when ordinary consumer coverage is incomplete.
