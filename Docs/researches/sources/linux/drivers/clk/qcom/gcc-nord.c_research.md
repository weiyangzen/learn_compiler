# Research: sources/linux/drivers/clk/qcom/gcc-nord.c

## Purpose
This file implements the GCC driver for the Qualcomm Nord platform. Compared with the older MSM8996/MSM8998 drivers, it is more focused around PCIe complexes and a QUPv3 wrapper, and it leans more heavily on generic Qualcomm registration helpers for runtime setup.

## Important APIs and Data Structures
- `struct clk_alpha_pll gcc_gpll0` and `struct clk_alpha_pll_postdiv gcc_gpll0_out_even` provide the main Lucid OLE PLL root and its exported even post-divider.
- `enum` blocks define both external parent indices (`DT_BI_TCXO`, `DT_SLEEP_CLK`, `DT_PCIE_*_PIPE_CLK`) and internal parent selector IDs used by the parent maps.
- `struct parent_map` plus `struct clk_parent_data` arrays describe reusable parent topologies for generic sources, sleep-capable sources, and PCIe/QUP-related roots.
- `struct clk_regmap_phy_mux` objects (`gcc_pcie_[a-d]_pipe_clk_src`) wrap externally supplied PCIe PHY pipe clocks as GCC-visible muxed sources.
- `struct clk_rcg2` objects, mostly using `clk_rcg2_shared_ops`, drive GP clocks, four PCIe aux/PHY/rechange sources, PCIe NOC reference and safety clocks, PDM, and QUPv3 wrapper sources. One QSPI path uses `clk_rcg2_shared_no_init_park_ops`.
- `struct clk_regmap_divider` appears in the QUPv3 wrapper clock path, showing that not all exports are simple gates or RCGs.
- `struct clk_branch` entries gate the PCIe controllers, PCIe NOC, PDM, and QUPv3 wrapper outputs with extensive use of voted and skip halt modes plus hardware clock-gating bits.
- `struct gdsc` entries describe separate GDSCs for PCIe A-D, their PHY domains, and the PCIe NOC domain.
- `static const struct clk_rcg_dfs_data gcc_nord_dfs_clocks[]` marks `gcc_qupv3_wrap3_qspi_ref_clk_src` as DFS-managed, and `struct qcom_cc_driver_data gcc_nord_driver_data` passes that information into the generic probe path.
- `gcc_nord_desc` is the top-level descriptor and sets both `.use_rpm = true` and `.driver_data = &gcc_nord_driver_data`.

## Control Flow
The driver registers itself at `subsys_initcall(gcc_nord_init)` with a `platform_driver` matching `qcom,nord-gcc`. Probe is intentionally minimal: `gcc_nord_probe()` directly returns `qcom_cc_probe(pdev, &gcc_nord_desc)`. That means the file pushes nearly all operational logic into the shared Qualcomm helper layer. The helper is responsible for mapping registers, registering every clock in `gcc_nord_clocks[]`, wiring resets and GDSCs, enabling RPM-aware behavior because `.use_rpm` is set, and applying DFS handling for the listed RCGs.

Runtime behavior is therefore driven almost entirely by the static tables. Clock consumers select from the exported dt-binding IDs, PCIe pipe clocks enter through dedicated PHY mux wrappers, and QUPv3 QSPI DFS support is surfaced through the driver-data hook rather than ad hoc code in probe.

## Dependencies
- Linux common clock framework, `platform_device`, `module`, `mod_devicetable`, and `regmap`.
- Qualcomm helper headers `clk-alpha-pll.h`, `clk-branch.h`, `clk-pll.h`, `clk-rcg.h`, `clk-regmap.h`, `clk-regmap-divider.h`, `clk-regmap-mux.h`, `clk-regmap-phy-mux.h`, `common.h`, `gdsc.h`, and `reset.h`.
- Device-tree IDs from `dt-bindings/clock/qcom,nord-gcc.h`.

## Integration Points
- Device tree integration is through `qcom,nord-gcc`.
- The driver expects external parent clocks from the board description, especially the TCXO, sleep clock, and four PCIe PHY pipe clocks.
- PCIe host, PHY, interconnect, and SMMU-related consumers integrate heavily through the exported branch clocks, resets, and GDSCs.
- QUPv3 wrapper consumers integrate through the wrapper core, serial engine, and QSPI reference clocks, with DFS support explicitly declared for the QSPI reference root.
- Because `.use_rpm = true`, this driver is also integrated with the Qualcomm RPM-aware clock-control path rather than only direct MMIO registration.

## Risks
- The driver depends on externally supplied PCIe pipe clocks; a device-tree parent mismatch can leave GCC registration intact while PCIe data-path clocks are wrong or absent.
- Extensive use of `clk_rcg2_shared_ops` and voted halt modes implies shared ownership across clients. Incorrect enable/disable sequencing can be harder to diagnose than in simpler dedicated-gate trees.
- DFS is declared for only one RCG. If more Nord clocks require dynamic frequency scaling in practice, the omission would not be obvious from probe behavior alone.
- The file is dominated by repeated PCIe A/B/C/D definitions. That symmetry is useful, but it also raises the risk of copy/paste errors in offsets, halt bits, or GDSC bindings.

## Test/Build Signals
- The source contains no dedicated tests; verification is expected through successful build and platform bring-up.
- The use of `qcom_cc_probe()` instead of a custom probe reduces local control-flow complexity and is a signal that the file is meant to conform to the shared GCC descriptor contract.
- Compile-time consistency is reinforced by static initializers, `ARRAY_SIZE()` use, and explicit driver-data wiring for DFS clocks.
- Runtime success depends on correct MMIO coverage up to `0x1f41f0`, valid external parents from device tree, and functioning RPM-aware registration because `.use_rpm` is enabled.
- The `subsys_initcall` registration level is itself a small build/integration signal: this controller is expected to appear early enough for subsystem consumers rather than only as a late module convenience.
