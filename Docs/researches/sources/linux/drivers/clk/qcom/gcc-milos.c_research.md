# Research: sources/linux/drivers/clk/qcom/gcc-milos.c

## Purpose

`gcc-milos.c` implements the Qualcomm Global Clock Controller driver for the Milos platform. The file models the SoC's GCC register space as Common Clock Framework objects, exposes reset lines, registers power domains through GDSCs, and hands the assembled descriptor to the shared Qualcomm clock probe path. The driver covers a broad peripheral mix, including PCIe, UFS PHY, USB3, SDCC, QUPv3, GPU, display, camera, and video interconnect clocks.

## Important APIs and Data Structures

- `struct clk_alpha_pll` and `struct clk_alpha_pll_postdiv` represent the root GPLL generators (`gcc_gpll0`, `gcc_gpll2`, `gcc_gpll4`, `gcc_gpll6`, `gcc_gpll7`, `gcc_gpll9`) and the exposed even post-divider for `gcc_gpll0`. These use Lucid OLE PLL ops, which indicates the platform relies on newer alpha-PLL programming helpers rather than legacy PLL code.
- `struct parent_map` plus `struct clk_parent_data` arrays encode how firmware-provided inputs and locally registered PLL outputs map into mux selector values. The file uses several parent families to distinguish XO, sleep clock, PLL, PCIe pipe, UFS symbol, and USB3 PHY pipe inputs.
- `struct clk_rcg2` is the dominant programmable source type for rate generation. It appears on general-purpose clocks, QUPv3 serial engines, SD/eMMC, UFS PHY support clocks, PCIe auxiliary/rechange clocks, and USB clocks. Some use `clk_rcg2_shared_ops`, while SDCC-related sources use `clk_rcg2_shared_floor_ops`, showing a distinction between ordinary shared rate control and floor-constrained shared clocks.
- `struct clk_regmap_mux` is used for externally supplied high-speed pipe/symbol clocks such as PCIe pipe clocks, UFS receive/transmit symbol clocks, and the USB3 primary PHY pipe clock. Those are essentially selectors between the external pipe feed and fallback sources.
- `struct clk_regmap_div` provides read-only dividers for derived clocks such as PCIe pipe div2, QUPv3 `s2`, and the USB mock UTMI post-divider.
- `struct clk_branch` is used for nearly every gate presented to consumers. The file relies heavily on `clk_branch2_ops` and varies `halt_check` semantics between `BRANCH_HALT`, `BRANCH_HALT_VOTED`, `BRANCH_HALT_SKIP`, and `BRANCH_HALT_DELAY`, which is important because the underlying hardware blocks do not all acknowledge enable state the same way.
- `struct gdsc` instances (`pcie_0_gdsc`, `pcie_0_phy_gdsc`, `pcie_1_gdsc`, `pcie_1_phy_gdsc`, `ufs_phy_gdsc`, `ufs_mem_phy_gdsc`, `usb30_prim_gdsc`, `usb3_phy_gdsc`) represent hardware power domains attached to the GCC block.
- `struct qcom_reset_map gcc_milos_resets[]` exposes reset controls for display, camera, GPU, PCIe, QUP wrappers, SDCC, UFS, USB, and video.
- `struct clk_rcg_dfs_data gcc_milos_dfs_clocks[]` registers a subset of QUPv3 RCGs for dynamic frequency scaling support through the common Qualcomm DFS path.
- `struct qcom_cc_driver_data gcc_milos_driver_data` carries two Milos-specific runtime hints into the common probe code: a list of critical CBCR registers that must stay enabled and the DFS-capable RCG list.
- `struct qcom_cc_desc gcc_milos_desc` is the final integration object. It bundles regmap configuration, clock table, reset table, GDSC array, RPM usage flag, and driver data for `qcom_cc_probe()`.

## Control Flow

The file is primarily declarative. Control flow is simple but the static data graph is large:

1. Root sources are defined first: the driver names the DT-provided inputs and registers six GPLLs plus the exported `gcc_gpll0_out_even` post-divider.
2. Parent maps and parent-data arrays define valid selector encodings for each source family.
3. Programmable sources (`clk_rcg2`), external-input muxes (`clk_regmap_mux`), and fixed/read-only dividers (`clk_regmap_div`) are declared. Their frequency tables determine valid operating points for peripherals such as SDCC, UFS, QUPv3, PCIe aux, and USB.
4. Branch clocks wrap those sources and expose final consumer-facing gates. Many branches set `CLK_SET_RATE_PARENT`, so rate requests propagate back into source RCGs or upstream mux/divider objects.
5. GDSCs, reset maps, DFS clock metadata, critical CBCR register lists, and the regmap configuration are assembled near the end of the file.
6. `gcc_milos_probe()` simply calls `qcom_cc_probe(pdev, &gcc_milos_desc)`. All substantive registration work is delegated to the Qualcomm common clock helper.
7. `gcc_milos_init()` registers the platform driver at `subsys_initcall` time, and module exit unregisters it.

The practical runtime path is therefore: device tree match on `"qcom,milos-gcc"` -> platform probe -> common Qualcomm clock registration -> clock/reset/GDSC providers become visible to the rest of the kernel.

## Dependencies

- Linux clock framework headers: `linux/clk-provider.h` and the various local clock helper headers (`clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap-divider.h`, `clk-regmap-mux.h`).
- Qualcomm common clock infrastructure supplied through `qcom_cc_probe()` and `struct qcom_cc_desc`. Even though `common.h` is not included directly in this file, the descriptor and probe API come through the local clock support stack.
- Device tree bindings: `dt-bindings/clock/qcom,milos-gcc.h` supplies the exported clock IDs and constrains the order of the `enum` that describes DT inputs.
- Reset and GDSC support via `reset.h` and `gdsc.h`.
- RPM interaction is implied by `.use_rpm = true` in the descriptor, so this GCC instance depends on the shared RPM-aware probe behavior in the Qualcomm clock core.
- `linux/regmap.h`, because the entire controller is programmed through a 32-bit register map with a maximum register of `0x1f41f0`.

## Integration Points

- Device tree compatibility is `"qcom,milos-gcc"`.
- Consumers obtain clocks by IDs defined in `qcom,milos-gcc.h`; the `gcc_milos_clocks[]` array order is the concrete mapping used at registration time.
- Consumers can assert/deassert resets through the IDs in `gcc_milos_resets[]`.
- Power domain consumers integrate through the exported GDSCs, especially PCIe, UFS PHY, USB3 PHY, display, and similar subsystems that require coordinated power sequencing.
- QUPv3 serial engines integrate through both ordinary branch clocks and DFS-capable RCG sources, which means serial devices may rely on dynamic frequency changes instead of a single fixed parent.
- External PHY blocks integrate through DT-supplied pipe and symbol clocks. The mux objects for PCIe, UFS, and USB3 show that this driver does not generate all high-speed clocks internally; it must accept some links from dedicated PHY hardware.
- Critical CBCR handling indicates integration with always-on or early-boot display/camera/GPU/video paths that should not be accidentally disabled during registration.

## Risks

- The file is highly index-sensitive. The initial DT input `enum` must stay aligned with the DT binding order, and the large `gcc_milos_clocks[]` array must stay aligned with binding clock IDs. Any drift would silently miswire consumers.
- Parent maps are encoded with raw selector values. A wrong selector entry would still compile but route a clock to the wrong source or leave a source unreachable.
- The driver mixes many `halt_check` strategies. Incorrect choice between `BRANCH_HALT_VOTED`, `BRANCH_HALT_SKIP`, and `BRANCH_HALT_DELAY` could cause probe-time hangs or false-positive enable success.
- Several clocks are read-only or shared-floor style clocks. Treating them as freely programmable elsewhere in the stack would create rate conflicts that this file explicitly tries to avoid.
- `.use_rpm = true` adds runtime dependency on the RPM-aware common implementation. If that integration is broken, probe may succeed only partially or clocks may misbehave under power-management transitions.
- The GDSC inventory spans multiple high-speed interfaces. Any mismatch between GDSC ownership and the corresponding branch clocks or resets can break bring-up for PCIe, UFS, or USB in ways that look like link-training failures rather than obvious clock bugs.

## Test and Build Signals

- Build signal: the file is a normal platform driver translation unit with module metadata, static OF match table, and no conditional fallback logic; successful compilation requires all Qualcomm clock helper types and Milos DT bindings to be present.
- Initialization signal: `subsys_initcall(gcc_milos_init)` places registration earlier than ordinary module init, which is consistent with infrastructure clocks needed before many device drivers probe.
- Probe signal: there is no custom probe sequence beyond `qcom_cc_probe()`. If registration fails, the likely fault domain is descriptor contents, regmap reachability, or shared Qualcomm clock core behavior rather than local imperative logic.
- Runtime validation points are implicit: clock consumers for PCIe, UFS, USB3, SDCC, QUPv3, display, camera, GPU, and video should only function if the corresponding branch clocks, resets, and GDSCs are correctly registered. The critical CBCR list and DFS clock table are also observable integration points during board bring-up.
- There are no self-tests, assertions, or debug-only checks in the file itself. Verification is therefore integration-heavy: successful probe, correct clock tree exposure, and functioning subsystem bring-up are the main signals.
