# Research: sources/linux/drivers/clk/qcom/gcc-eliza.c

## Purpose
This driver implements the Global Clock Controller for the Eliza platform. It registers SoC-wide PLLs and post-dividers, programmable roots, branch clocks, reset lines, power domains, and DFS-aware QUPv3 clocks that feed PCIe, UFS, USB3, SDCC, QUP serial engines, GPU, camera, display, video, and interconnect clients.

## Important APIs/Data Structures
- `gcc_gpll0`, `gcc_gpll4`, `gcc_gpll7`, `gcc_gpll8`, and `gcc_gpll9` are `struct clk_alpha_pll` sources; `gcc_gpll0_out_even` is a `struct clk_alpha_pll_postdiv` exported as a reusable even-output parent.
- The `gcc_parent_map_*` and `gcc_parent_data_*` arrays describe selector encodings for various classes of muxes, including TCXO, sleep clock, multiple GPLLs, PCIe/UFS PHY symbol clocks, and the USB3 pipe clock.
- `struct clk_regmap_phy_mux` objects such as `gcc_pcie_0_pipe_clk_src` and `gcc_ufs_phy_rx_symbol_0_clk_src` bridge external PHY-generated clocks into the GCC graph.
- `struct clk_regmap_mux gcc_usb3_prim_phy_pipe_clk_src` is a closests-rate mux for USB3 pipe clock parent selection, which is a notable special case compared with standard RCGs.
- Numerous `struct clk_rcg2` entries define rate-programmable roots for GP clocks, PCIe aux/rechange clocks, PDM, QUPv3 wrapper serial clocks, SDCC, UFS PHY support clocks, USB3 support clocks, and GPU helper clocks.
- `gcc_eliza_clocks[]` exports both source and branch clocks for the full controller.
- `gcc_eliza_gdscs[]` exposes GDSCs for PCIe, PCIe PHY, UFS MEM PHY, UFS PHY, USB30 primary, and USB3 PHY domains.
- `gcc_eliza_resets[]` supplies block resets for camera, display, GPU, PCIe, QUP wrappers, PHYs, SDCC, UFS, USB, and video.
- `gcc_eliza_critical_cbcrs[]` lists CBCR offsets that must remain treated as critical by the Qualcomm CC core.
- `gcc_eliza_dfs_clocks[]` enumerates DFS-capable QUPv3 RCGs using `DEFINE_RCG_DFS(...)`.
- `gcc_eliza_driver_data` adds controller-specific behavior: critical clock handling, DFS registration, and post-map register configuration via `clk_eliza_regs_configure()`.

## Control Flow
Probe is minimal at the file level: `gcc_eliza_probe()` directly calls `qcom_cc_probe()` with `gcc_eliza_desc`. The interesting dynamic behavior is carried through the descriptor’s `driver_data`. After the regmap is set up, the Qualcomm CC core can use `gcc_eliza_driver_data` to register the DFS-enabled RCGs, keep the listed critical CBCRs protected, and invoke `clk_eliza_regs_configure()`.

`clk_eliza_regs_configure()` performs the one explicit register-policy override in this file. It forces memory-core handling on for `gcc_ufs_phy_ice_core_clk` and `gcc_ufs_phy_axi_clk` through `qcom_branch_set_force_mem_core(...)`, which indicates those UFS-related branches require special memory-retention semantics rather than generic branch treatment.

The static clock graph then defines the rest of the behavior. PLLs and the even post-divider serve as top-level sources. PHY muxes import external pipe or symbol clocks. RCGs select parents and rates for serial, storage, PCIe, and USB support domains. Branch clocks gate those sources into consumer-visible outputs, while GDSCs and resets are registered alongside them for the blocks that also need power-domain or reset coordination.

## Dependencies
- Linux common clock framework, regmap, module/platform driver support, and DT matching.
- Qualcomm helper headers including `clk-alpha-pll.h`, `clk-branch.h`, `clk-pll.h`, `clk-rcg.h`, `clk-regmap.h`, `clk-regmap-divider.h`, `clk-regmap-mux.h`, `clk-regmap-phy-mux.h`, `common.h`, `gdsc.h`, and `reset.h`.
- Device-tree bindings from `dt-bindings/clock/qcom,eliza-gcc.h`.
- External DT-provided inputs for TCXO, sleep clock, PCIe pipe clocks, UFS PHY symbol clocks, and USB3 wrapper pipe clock.
- Qualcomm CC core support for driver-data callbacks, critical CBCR lists, and DFS registration.

## Integration Points
- Bound through the DT compatible `qcom,eliza-gcc`.
- Serves as the central clock/reset/power provider for multiple Eliza subsystems: PCIe, UFS, USB3, SDCC, QUPv3 serial engines, PDM, GPU, camera, display, video, and interconnect paths.
- Integrates closely with PHY drivers via `clk_regmap_phy_mux` imports of PCIe and UFS symbol clocks and via the USB3 pipe-clock mux.
- The DFS list specifically integrates QUPv3 wrapper serial clocks with Qualcomm’s dynamic frequency scaling support, so serial consumers can participate in rate changes without a full reinitialization path in this driver.
- Critical CBCR handling means some infrastructure clocks are intentionally kept outside normal disable behavior, which matters for camera/display/GPU/video/PCIe RSCC bring-up ordering.

## Risks
- This file mixes several special mechanisms beyond plain clock registration: imported PHY clocks, critical CBCR protection, DFS-aware RCGs, and force-memory-core branch handling. Regressions can come from interactions between those mechanisms, not only from bad offsets.
- The `gcc_eliza_critical_cbcrs[]` list contains hand-maintained raw offsets, including repeated `0x52010` entries with different comments. That makes review more fragile than symbolic references.
- DFS registration is limited to selected QUPv3 clocks. If additional serial roots need DFS later and are not added consistently to `gcc_eliza_dfs_clocks[]`, runtime behavior can diverge across otherwise similar wrappers.
- The file depends on several external PHY clock inputs; mismatched DT wiring or absent providers will break clock-tree completeness even if the GCC block itself probes successfully.
- `clk_eliza_regs_configure()` encodes board-independent policy for UFS memory-core behavior. If the hardware expectation changes, the issue would present as runtime UFS instability rather than a straightforward probe failure.

## Test/Build Signals
- Build-time inclusion is controlled by the Eliza GCC kernel configuration in the Qualcomm clock driver set.
- `subsys_initcall(gcc_eliza_init)` shows this controller is expected to register at subsystem-init time, later than core init but still early enough for dependent platform devices.
- Functional probe success depends on `qcom_cc_probe()` registering clocks, resets, GDSCs, critical CBCR metadata, DFS clocks, and the UFS-specific register configuration callback.
- The presence of `DEFINE_RCG_DFS(...)` entries is a concrete signal that QUPv3 serial clocks are intended to support DFS through the shared Qualcomm infrastructure.
- No file-local self-tests are present. Real validation signals are successful probe, usable imported PHY clocks, correct QUPv3 DFS behavior, and stable UFS/PCIe/USB bring-up under runtime clock transitions.
