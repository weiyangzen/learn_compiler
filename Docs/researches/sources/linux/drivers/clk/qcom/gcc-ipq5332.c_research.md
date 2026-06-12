# Research: sources/linux/drivers/clk/qcom/gcc-ipq5332.c

## Purpose
This file implements the Global Clock Controller (GCC) driver for the Qualcomm IPQ5332 platform. It declares the SoC's root PLLs, rate-configurable generators, branch clocks, PHY-backed pipe clock muxes, reset lines, and interconnect clock associations, then exposes all of them through the common Qualcomm clock controller registration path.

## Important APIs/data structures
- `struct clk_alpha_pll`, `struct clk_alpha_pll_postdiv`, and `struct clk_fixed_factor` model the root clock tree around `gpll0`, `gpll2`, `gpll4`, and derived fixed/post-divided outputs.
- `struct parent_map` plus `struct clk_parent_data` arrays describe each muxable parent set, mixing internal PLL outputs with DT-provided clocks such as `xo`, `sleep`, PCIe PHY pipe clocks, and the USB/PCIe wrapper pipe clock.
- `struct freq_tbl` and `struct clk_rcg2` define programmable root clock generators for functional domains such as BLSP/UART/SPI, PCIe AXI/aux, SDCC, QPIC, LPASS, USB, QDSS, and interconnect-facing clocks.
- `struct clk_regmap_phy_mux` is used for the non-register-derived pipe clock sources (`gcc_pcie3x2_pipe_clk_src`, `gcc_pcie3x1_0_pipe_clk_src`, `gcc_pcie3x1_1_pipe_clk_src`, `gcc_usb0_pipe_clk_src`) whose parents come directly from external PHY outputs described in device tree.
- `struct clk_branch` instances gate the generated clocks into consumer-visible leaf clocks, usually with `CLK_SET_RATE_PARENT` so branch rate requests can propagate upstream.
- `gcc_ipq5332_clocks[]` is the exported index-to-clock lookup table keyed by the `dt-bindings/clock/qcom,ipq5332-gcc.h` IDs.
- `gcc_ipq5332_resets[]` is a `struct qcom_reset_map` table exposing block resets, clock ares bits, sticky resets, and PHY-related reset controls.
- `icc_ipq5332_hws[]` is a `struct qcom_icc_hws_data` table binding selected interconnect paths to GCC branch clocks so the interconnect framework can enable the right clocks.
- `gcc_ipq5332_regmap_config` and `gcc_ipq5332_desc` package the register map, clocks, resets, extra standalone `clk_hw` objects, and ICC metadata for `qcom_cc_probe()`.

## Control flow
1. File-scope static declarations build the full GCC topology: PLLs first, then parent maps, frequency tables, RCGs, PHY muxes, branch clocks, lookup tables, reset mappings, and ICC associations.
2. Device tree supplies the external roots enumerated in the local `DT_*` enum. Those roots are referenced through `clk_parent_data` entries and, for pipe clocks, directly through `clk_regmap_phy_mux`.
3. When the platform device with compatible `qcom,ipq5332-gcc` is created, `gcc_ipq5332_probe()` calls `qcom_cc_probe(pdev, &gcc_ipq5332_desc)`.
4. The common Qualcomm probe path maps the GCC register space using `gcc_ipq5332_regmap_config`, registers the clocks from `gcc_ipq5332_clocks[]` and `gcc_ipq5332_hws[]`, installs reset controls from `gcc_ipq5332_resets[]`, and wires ICC helper clocks from `icc_ipq5332_hws[]`.
5. Consumers elsewhere in the kernel then acquire clocks/resets by the exported DT binding IDs. Branch clocks route enable/rate requests back through the corresponding RCGs and ultimately to PLL or DT parents.
6. Driver registration happens through `core_initcall(gcc_ipq5332_init)`, and the driver advertises `icc_sync_state` so interconnect state can be synchronized after probe ordering settles.

## Dependencies
- Linux clock framework headers and Qualcomm clock helper implementations: `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap*.h`.
- Qualcomm reset framework via `reset.h`.
- Device-tree bindings for clock IDs and interconnect node IDs:
  - `dt-bindings/clock/qcom,ipq5332-gcc.h`
  - `dt-bindings/interconnect/qcom,ipq5332.h`
- Common Qualcomm clock-controller infrastructure, indirectly reached through `qcom_cc_probe()`.
- External DT clock providers for `xo`, `sleep_clk`, PCIe PHY pipe clocks, and USB/PCIe wrapper pipe clock.

## Integration points
- Device tree integration is anchored by `.compatible = "qcom,ipq5332-gcc"`.
- Other kernel drivers consume exported GCC clocks via IDs in `gcc_ipq5332_clocks[]`; examples in this file include BLSP, NSS, PCIe, USB, LPASS, QPIC, SDCC, and debug/QDSS domains.
- Reset consumers use IDs backed by `gcc_ipq5332_resets[]`, including full block resets and fine-grained ARES/sticky reset bits.
- Interconnect integration is explicit: `icc_ipq5332_hws[]` maps PCIe, USB, and NSSNOC paths to branch clocks so bandwidth voting can drive clock enablement.
- PHY integration is non-trivial: PCIe and USB pipe leaf clocks are not pure GCC-generated clocks; they are mux wrappers around external PHY clocks registered through `clk_regmap_phy_mux`.
- The additional `clk_hw` array (`gcc_ipq5332_hws[]`) exposes helper clocks that are not represented as standard `struct clk_regmap *` entries, such as divider-only and debug timestamp derived clocks.

## Risks
- The file is a dense table-driven register description; wrong offsets, parent maps, or frequency table entries would not be caught at compile time and could manifest as silent clock misprogramming.
- Pipe clock behavior depends on DT-supplied PHY clocks. Missing or mismatched PHY clock providers can break PCIe/USB enable flows even if the GCC driver probes successfully.
- Several frequency tables use fractional divisors encoded through the Qualcomm clock macros. Maintenance changes must preserve parent/ratio assumptions exactly or peripheral baud/rate accuracy will regress.
- Reset coverage is broad and includes sticky and per-clock ARES bits. Incorrect binding ID usage in consumers could reset larger hardware domains than intended.
- ICC associations only cover selected paths. If downstream consumers rely on an unmapped path, bandwidth voting may not imply the clock enable behavior developers expect.

## Test/build signals
- Build signal: this file is a normal Linux kernel C source and should compile when the Qualcomm GCC clock driver path and the referenced IPQ5332 DT binding headers are enabled.
- Build signal: all exported clock/reset indices are tied to DT binding headers, so mismatches are likely to surface as compile-time array index issues or missing symbols.
- Runtime signal: successful probe requires the `qcom,ipq5332-gcc` platform device, MMIO mapping of the GCC register block, and presence of the DT-supplied parent clocks referenced by the local `DT_*` enum.
- Runtime signal: PCIe and USB bring-up is a practical validation path because those domains exercise the special PHY mux-backed pipe clocks as well as several reset lines.
- Runtime signal: interconnect-related activity on PCIe/USB/NSS paths is a validation point for the `icc_ipq5332_hws[]` mappings and `icc_sync_state` integration.
