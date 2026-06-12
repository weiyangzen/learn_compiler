# Research: sources/linux/drivers/clk/qcom/gcc-sm4450.c

## Purpose
This file implements the Qualcomm Global Clock Controller driver for the SM4450 platform. In addition to standard peripheral clocks, it covers multimedia and storage-facing domains such as camera, display, GPU, UFS PHY, video codec, and Venus, making it the GCC description that ties those subsystem clocks, resets, and power domains into the kernel.

## Important APIs and Data Structures
- The root clock set is broader and more customized than the SDX drivers: `gcc_gpll0`, `gcc_gpll1`, `gcc_gpll3`, `gcc_gpll4`, `gcc_gpll9`, and `gcc_gpll10` are declared, with `gcc_gpll0_out_even` and `gcc_gpll0_out_odd` post-dividers. `gcc_gpll3` also has an explicit `alpha_pll_config` and VCO table.
- Parent maps and parent data combine fixed parents with external device-tree clocks such as PCIe pipe, UFS PHY symbol clocks, and USB3 PHY pipe clocks.
- `struct clk_regmap_phy_mux` and `struct clk_regmap_mux` are used for PCIe, UFS PHY symbol routing, and USB3 PHY pipe source selection.
- Many `struct clk_rcg2` instances generate rates for GP clocks, PCIe helpers, PDM, two QUPv3 wrappers, SDCC, UFS PHY internal clocks, USB3 primary clocks, and the video/Venus path.
- `struct clk_branch` coverage extends across camera, display, GPU, PCIe, PDM, QUPv3, SDCC, UFS, USB3, vcodec, and Venus/video branches, including paired hardware-control branches for several UFS PHY clocks.
- `struct gdsc` objects model five power domains: PCIe0, UFS PHY, USB30 primary, VCODEC0, and Venus. Their flags differ, notably `VOTABLE` on PCIe0 and `HW_CTRL` on VCODEC0.
- `gcc_sm4450_resets[]` includes both simple block resets and two resets with `udelay` fields for Venus control clock assert/deassert timing.
- `gcc_dfs_clocks[]` registers both QUPv3 wrapper 0 and wrapper 1 serial-engine sources for dynamic frequency scaling.
- `gcc_sm4450_desc` is the top-level descriptor used by the shared Qualcomm registration helpers.

## Control Flow
The file defines static clock-controller metadata, then wires it into the platform-driver lifecycle. `gcc_sm4450_init()` registers the driver, device-tree matching selects it via `qcom,sm4450-gcc`, and `gcc_sm4450_probe()` performs the active setup. Probe maps registers with `qcom_cc_map()`, explicitly programs `gcc_gpll3` by calling `clk_lucid_evo_pll_configure()`, registers DFS-capable QUPv3 RCGR clocks through `qcom_cc_register_rcg_dfs()`, forces the UFS ICE core branch into memory/core retention handling with `qcom_branch_set_force_mem_core()`, marks several camera/display/GPU/video support clocks always enabled, sets an extra control bit with `regmap_update_bits()`, and finally calls `qcom_cc_really_probe()`. After registration, all consumers interact through exported framework objects rather than direct driver entry points.

## Dependencies
- Linux common clock, platform-device, and regmap infrastructure.
- Qualcomm helper headers for alpha PLLs, branches, RCGs, regmap muxes, PHY muxes, GDSCs, and reset handling.
- Device-tree constants from `<dt-bindings/clock/qcom,sm4450-gcc.h>`.
- Shared Qualcomm clock-controller services for mapping, DFS registration, branch programming, PLL configuration, and final controller registration.

## Integration Points
- Device tree integration is via the `qcom,sm4450-gcc` compatible and a set of indexed parent clocks for TCXO, sleep clock, PCIe0 pipe, UFS PHY symbol lanes, and USB3 PHY wrapper pipe clock.
- Consumer subsystems include camera, display, GPU, PCIe, QUPv3 serial, SD/MMC, UFS PHY, USB3, vcodec, and Venus/video clients that request IDs from `qcom,sm4450-gcc.h`.
- The driver integrates storage and multimedia power sequencing through GDSCs for PCIe, UFS PHY, USB, VCODEC0, and Venus.
- DFS support specifically ties the QUPv3 serial-engine RCGR clocks into shared DFS logic.
- Probe also integrates special policy hooks: a custom PLL programming step for `gcc_gpll3`, forced mem/core handling for the UFS ICE clock, and permanent enablement of several fabric/support clocks needed before consumers fully manage them.

## Risks
- `gcc_gpll3` is actively configured in probe rather than treated as a fixed preconfigured PLL. Incorrect configuration data would affect every downstream branch that depends on that source and may fail only on real hardware.
- Several UFS PHY clocks exist in both software-controlled and hardware-controlled variants. Misunderstanding which branch a consumer should use can produce sequencing bugs that are hard to detect from static registration alone.
- The driver mixes multimedia support clocks, power domains, and resets with storage and interconnect clocks; a bad always-on write or control-bit update can create cross-subsystem failures outside the originally targeted block.
- GDSC flags such as `VOTABLE` and `HW_CTRL` carry behavioral meaning for power sequencing. Incorrect flagging would not necessarily fail compilation but could break suspend, resume, or autonomous power-control scenarios.
- The reset map includes timed assertions for Venus control clocks. If those delays are wrong, reset handling can appear flaky rather than obviously broken.

## Test and Build Signals
- Build-time signals include successful compilation against `qcom,sm4450-gcc.h`, especially for the large clock array and mixed reset definitions.
- Probe-time signals are successful regmap mapping, successful `clk_lucid_evo_pll_configure()` of `gcc_gpll3`, successful DFS registration for both QUPv3 wrappers, and final success from `qcom_cc_really_probe()`.
- Runtime signals include healthy camera/display/GPU/video support clocks, functioning UFS PHY and ICE paths, working PCIe0 and USB3 bring-up, and correct power-domain transitions for VCODEC0 and Venus under media workloads.
