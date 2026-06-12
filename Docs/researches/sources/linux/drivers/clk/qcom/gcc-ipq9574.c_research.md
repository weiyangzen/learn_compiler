# Research: sources/linux/drivers/clk/qcom/gcc-ipq9574.c

## Purpose

This file implements the Qualcomm Global Clock Controller driver for the IPQ9574 SoC. It defines PLLs, parent maps, root clock generators, branch gates, PHY-fed pipe clocks, reset lines, and interconnect-clock metadata, then registers them as the GCC provider for devices matched by `qcom,ipq9574-gcc`.

## Important APIs/Data Structures

- `struct clk_alpha_pll` and `struct clk_alpha_pll_postdiv` declare the shared PLL sources `gpll0`, `gpll2`, `gpll4`, and auxiliary outputs such as `gpll0_out_main_div2` and `gpll0_out_aux`.
- `struct clk_rcg2` plus `freq_tbl` arrays form the programmable clock roots for APSS, BLSP serial engines, crypto, PCIe AXI and rate-change clocks, USB, SDCC, NOC clocks, QDSS, QPIC, LPASS, NSS timing, and miscellaneous GP/adss clocks.
- `struct clk_branch` instances publish the enable/disable gates that consumers actually request. Many are paired with `CLK_SET_RATE_PARENT`, so rate changes propagate back into the associated RCG.
- `struct clk_regmap_phy_mux` is a notable IPQ9574-specific piece. `pcie{0,1,2,3}_pipe_clk_src` bridge GCC to external PCIe PHY pipe clocks supplied through DT indices such as `DT_PCIE30_PHY0_PIPE_CLK`.
- `struct qcom_reset_map gcc_ipq9574_resets[]` covers standard block resets and numerous lane- or fabric-specific reset assertions for PCIe, NSS, UNIPHY, WCSS, Q6, QPIC, USB, and common blocks.
- `struct qcom_icc_hws_data icc_ipq9574_hws[]` links specific clock IDs to interconnect master/slave node pairs. This lets the common clock controller also serve as an interconnect-clk provider.
- `struct qcom_cc_desc gcc_ipq9574_desc` is the central descriptor tying together regmap config, clock arrays, reset map, hardware clocks, and interconnect-clock metadata.

## Control Flow

- The file is primarily declarative: it encodes register offsets, parent maps, and rate tables for the IPQ9574 GCC register block.
- During driver bind, `gcc_ipq9574_probe()` delegates directly to `qcom_cc_probe(pdev, &gcc_ipq9574_desc)`, so this variant relies entirely on the common Qualcomm probe helper instead of custom per-SoC probe sequencing.
- `qcom_cc_probe()` consumes `gcc_ipq9574_desc` to map the register space, register the clocks, register the reset controller, and publish the interconnect-clk mappings declared in `icc_ipq9574_hws[]`.
- The platform driver's `.sync_state = icc_sync_state` callback aligns this clock controller with the interconnect framework's deferred synchronization model after consumers have probed.
- Like the IPQ8074 driver, lifecycle management is thin outside probe: `core_initcall(gcc_ipq9574_init)` registers the platform driver and `module_exit(gcc_ipq9574_exit)` removes it.

## Dependencies

- Linux kernel subsystems: platform bus, OF, regmap, common clock framework, and the interconnect/interconnect-clk frameworks.
- Device tree binding headers: `<dt-bindings/clock/qcom,ipq9574-gcc.h>`, `<dt-bindings/reset/qcom,ipq9574-gcc.h>`, and `<dt-bindings/interconnect/qcom,ipq9574.h>`.
- Qualcomm clock support headers: `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap.h`, `clk-regmap-divider.h`, `clk-regmap-mux.h`, `clk-regmap-phy-mux.h`, `common.h`, and `reset.h`.
- Shared helper entry points such as `qcom_cc_probe()` and `icc_sync_state()` are external to this file and define most of the runtime behavior.

## Integration Points

- Device tree integration uses the `qcom,ipq9574-gcc` compatible plus ordered DT parent indices. The `DT_*` enum at the top must match the binding-defined clock input order exactly.
- PCIe integration is deeper than simple branch clocks: GCC exposes AXI master/slave clocks, AUX and rate-change clocks, and PHY-derived pipe clocks, while also exporting interconnect clock handles for ANOC/SNOC PCIe paths.
- USB, SDCC, BLSP, crypto, WCSS, LPASS, QPIC, and debug consumers all receive clock/reset services from this single provider.
- Interconnect consumers integrate through `icc_ipq9574_hws[]`, where clock IDs such as `GCC_ANOC_PCIE0_1LANE_M_CLK` are bound to interconnect node pairs like `MASTER_ANOC_PCIE0` to `SLAVE_ANOC_PCIE0`.
- PHY and external clock providers must be present for parents like `DT_PCIE30_PHY*_PIPE_CLK`, `DT_USB3PHY_0_CC_PIPE_CLK`, and `DT_BIAS_PLL_UBI_NC_CLK`, so this file sits in the middle of a multi-provider dependency chain.

## Risks

- The top-level DT parent enum explicitly depends on binding order. Any reordering between binding headers and this enum would remap parents incorrectly with little local type safety.
- The driver exports both normal clocks and interconnect clocks. A change that preserves plain clock registration but breaks `icc_ipq9574_hws[]` can produce bandwidth or fabric programming failures that are harder to trace.
- PHY mux clocks are single-parent wrappers around external clocks; if the referenced PHY provider or DT wiring is wrong, PCIe pipe clocks fail indirectly and downstream link bring-up may stall.
- The reset table is broad and fabric-oriented, covering ANOC, SNOC, NSSNOC, WCSS, and multiple PCIe instances. Mistakes here can affect shared infrastructure rather than one isolated peripheral.
- Because probe is a thin wrapper around shared helpers, debugging runtime issues often requires understanding descriptor contents instead of looking for imperative logic in this file.

## Test/Build Signals

- Build signal: this file must compile with both clock/reset binding headers and the interconnect binding header, which is a stronger contract surface than older GCC drivers.
- Probe signal: successful `qcom_cc_probe()` on an `qcom,ipq9574-gcc` node indicates the descriptor, regmap configuration, and static arrays are coherent enough for registration.
- Interconnect signal: consumers requesting ICC paths backed by entries in `icc_ipq9574_hws[]` should observe matching clock-backed path availability, and `icc_sync_state` should complete without dangling providers.
- Behavioral signal: functioning PCIe, USB, BLSP, SDCC, WCSS, NSS, and QDSS subsystems are the practical validation that parent maps, muxes, rate tables, and resets line up with the SoC hardware.
- Failure signal: common regressions would present as missing exported clock IDs, PCIe pipe/link issues, interconnect path setup failures, or peripherals that probe but cannot sustain required rates.
