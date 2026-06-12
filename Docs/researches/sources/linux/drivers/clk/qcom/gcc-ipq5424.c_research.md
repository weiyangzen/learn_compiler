# Research: sources/linux/drivers/clk/qcom/gcc-ipq5424.c

## Purpose
This file implements the Qualcomm IPQ5424 GCC driver. It describes the platform's PLL roots, parent mux topology, rate generators, branch gates, external PHY-backed pipe clock sources, reset map, and interconnect clock bindings, then registers that bundle as the SoC-wide clock controller for IPQ5424.

## Important APIs/data structures
- `struct clk_alpha_pll`, `struct clk_alpha_pll_postdiv`, and `struct clk_fixed_factor` build the top of the clock tree around `gpll0`, `gpll2`, `gpll4`, `gpll0_div2`, and `gpll2_out_main`.
- `gpll4` is marked with `CLK_IGNORE_UNUSED`, which is a notable policy choice: boot firmware leaves consumers on this PLL, so the kernel must avoid disabling it before in-kernel consumers exist.
- `struct parent_map` and `struct clk_parent_data` arrays encode multiplexed parent choices, combining internal GPLLs with DT roots such as `xo`, `sleep_clk`, four PCIe PHY pipe clocks, and the USB/PCIe wrapper pipe clock.
- `struct freq_tbl` plus `struct clk_rcg2` define programmable sources for ADSS, QUPv3, PCIe AXI/aux, SDCC, USB, LPASS, QPIC, QDSS, NSS, and other domains.
- `struct clk_regmap_phy_mux` is used for `gcc_pcie0_pipe_clk_src` through `gcc_pcie3_pipe_clk_src` and `gcc_usb0_pipe_clk_src`, exposing externally sourced PHY pipe clocks into the GCC namespace.
- `struct clk_branch` provides the leaf gates seen by consumers; many branch clocks use `CLK_SET_RATE_PARENT` so changes flow back into the corresponding RCG.
- `gcc_ipq5424_clocks[]` is the main exported clock lookup table keyed by `dt-bindings/clock/qcom,ipq5424-gcc.h`.
- `gcc_ipq5424_resets[]` is a large `struct qcom_reset_map` array covering block resets, ARES lines, bus timeout resets, PCIe sticky/aux/pipe resets, wireless/Q6 resets, and secondary USB reset lines.
- `icc_ipq5424_hws[]` maps interconnect master/slave node pairs to GCC clocks for PCIe, USB, NSS, and LPASS-related paths.
- `gcc_ipq5424_regmap_config`, `gcc_ipq5424_hws[]`, and `gcc_ipq5424_desc` package the register map, standard clock table, extra standalone clock hw objects, reset table, and ICC metadata for the common probe helper.

## Control flow
1. Static declarations construct the clock controller model in layers: root PLLs, parent mappings, frequency tables, RCG sources, PHY mux sources, branch gates, exported lookup arrays, reset mappings, and ICC mappings.
2. The local `DT_*` enum identifies external parent clocks expected from device tree. Those inputs are referenced directly in `clk_parent_data` arrays or wrapped by `clk_regmap_phy_mux` for pipe clock domains.
3. When a platform device matches `qcom,ipq5424-gcc`, `gcc_ipq5424_probe()` calls `qcom_cc_probe(pdev, &gcc_ipq5424_desc)`.
4. The shared Qualcomm probe logic uses `gcc_ipq5424_regmap_config` to map registers, registers all clocks from `gcc_ipq5424_clocks[]` and `gcc_ipq5424_hws[]`, publishes reset controls from `gcc_ipq5424_resets[]`, and registers interconnect helper clocks from `icc_ipq5424_hws[]`.
5. After probe, kernel consumers obtain clock and reset handles by DT binding ID, and normal common-clock operations drive rate selection, gating, and parent propagation through the topology declared in this file.
6. Driver lifetime is managed by a `core_initcall`-registered `platform_driver`; `.sync_state = icc_sync_state` coordinates final interconnect state once probe dependencies are satisfied.

## Dependencies
- Linux common clock and regmap infrastructure via `<linux/clk-provider.h>`, `<linux/regmap.h>`, and the Qualcomm helper headers.
- Qualcomm clock helper implementation headers:
  - `clk-alpha-pll.h`
  - `clk-branch.h`
  - `clk-rcg.h`
  - `clk-regmap.h`
  - `clk-regmap-divider.h`
  - `clk-regmap-mux.h`
  - `clk-regmap-phy-mux.h`
  - `common.h`
  - `reset.h`
- Device-tree binding headers for clocks, resets, and interconnect IDs:
  - `dt-bindings/clock/qcom,ipq5424-gcc.h`
  - `dt-bindings/interconnect/qcom,ipq5424.h`
  - `dt-bindings/reset/qcom,ipq5424-gcc.h`
- External DT clock providers supplying the XO, sleep clock, four PCIe PHY pipe clocks, and the USB/PCIe wrapper pipe clock.

## Integration points
- Device tree entry point: `.compatible = "qcom,ipq5424-gcc"`.
- Clock consumers across the SoC use IDs exported through `gcc_ipq5424_clocks[]`; this file covers serial/I2C/SPI, storage, PCIe, USB, LPASS, QPIC, NSS, WCSS/Q6, debug, and interconnect-facing clocks.
- Reset consumers use `gcc_ipq5424_resets[]`, which includes both coarse block reset controls and many fine-grained ARES/reset bits.
- Interconnect integration is explicit and broader than in the IPQ5332 variant, including ANOC/CNOC PCIe paths plus LPASS-related CNOC/SNOC links in addition to NSS and USB.
- PHY integration is central for PCIe/USB: five `clk_regmap_phy_mux` sources bridge external PHY clocks into GCC branch clocks.
- The `gcc_ipq5424_hws[]` array exports helper clocks that sit outside the main `struct clk_regmap *` table, including debug/divider-related clock hardware objects.

## Risks
- The driver is almost entirely declarative. A bad register offset, wrong parent encoding, or wrong frequency table ratio can compile cleanly but cause boot-time hangs, broken peripheral enumeration, or subtle timing faults.
- `CLK_IGNORE_UNUSED` on `gpll4` is a deliberate workaround for firmware/kernel handoff. If that assumption stops being true, the clock could be kept on unnecessarily; if the flag is removed too early, bootloader-configured consumers may break.
- Pipe clocks depend on external PHY clock providers being present and correctly named in DT. Probe may succeed while PCIe/USB still fail later due to missing pipe parents.
- The reset surface is very large and includes multiple buses, PCIe sticky resets, Q6/WCSS resets, and a second USB block. Consumer misuse of the binding IDs could cause broad side effects.
- The file mixes clocks for unrelated domains under one controller. Refactoring or auditing one subsystem in isolation is risky because parent maps and helper clocks are reused across domains.

## Test/build signals
- Build signal: this file should compile as part of the Linux Qualcomm clock driver set when the required IPQ5424 binding headers are available.
- Build signal: the arrays are indexed by binding constants from the clock/reset headers, so stale headers or mismatched enum values are likely to produce compile-time failures.
- Runtime signal: successful probe requires the `qcom,ipq5424-gcc` platform device, MMIO access to the GCC register space, and all DT-specified parent clocks for XO/sleep/PHY pipe inputs.
- Runtime signal: PCIe and USB initialization are high-value validation paths because they exercise PHY mux sources, branch clocks, multiple resets, and interconnect clock bindings.
- Runtime signal: LPASS and NSS bandwidth-voting scenarios help validate the `icc_ipq5424_hws[]` mappings and the driver's `icc_sync_state` participation.
