# Research: sources/linux/drivers/clk/qcom/gcc-qdu1000.c

## Purpose

This file implements the Qualcomm Global Clock Controller driver for the QDU1000 platform. Like other GCC drivers, it defines the platform's register-level clock topology and registers it with the Qualcomm common clock framework. Compared with the QCS8300 variant, this driver is narrower in scope but still broad enough to cover PCIe, USB3, SDCC5, PDM, QUPV3 serial wrappers, SM bus, TSC, and a notable eCPRI/Ethernet-oriented clock cluster.

The file primarily serves as a declarative hardware description. It encodes the available PLL roots, allowed parent selections, rate tables, gate clocks, resets, and GDSCs, then wires those objects into framework registration at probe time.

## Important APIs and Data Structures

### Root clocks and parent definitions

- `struct clk_alpha_pll` is used to model eight root GPLLs (`gcc_gpll0` through `gcc_gpll8`, with some gaps in derived outputs). Each PLL is rooted in the board TCXO and uses Lucid Evo fixed PLL operations.
- `struct clk_alpha_pll_postdiv` exposes even-divided outputs for `gcc_gpll0`, `gcc_gpll1`, `gcc_gpll2`, and `gcc_gpll5`. Those divided outputs are important because several eCPRI-related clocks explicitly consume the "even" variants.
- The top-level `enum` definitions again split internal parent IDs (`P_*`) from device-tree supplied input indexes (`DT_*`). This is how the driver distinguishes internal GPLLs from external inputs such as sleep clock, PCIe pipe, PCIe PHY aux, and USB3 wrapper pipe.
- `struct parent_map` plus `struct clk_parent_data` arrays define the selector-to-parent mapping for each source clock family.

### Source clocks and rate programming

- `struct clk_rcg2` is the main programmable source type. It is used for eCPRI DMA/GSI clocks, GP clocks, PCIe auxiliary and rechange clocks, PDM, QUPV3 serial engine sources, SDCC5, SM bus XO, TSC, USB30 primary master, mock UTMI, and PHY auxiliary paths.
- `struct freq_tbl` arrays provide the legal rates and parent selections for those source clocks. This is the file's main encoding of supported performance points.
- `struct clk_regmap_mux` and `struct clk_regmap_phy_mux` handle source selection for PCIe PHY auxiliary, PCIe pipe, and USB3 primary PHY pipe clocks, which are not purely synthesized from internal PLLs.
- `struct clk_regmap_div gcc_usb30_prim_mock_utmi_postdiv_clk_src` adds a divider stage on the USB mock-UTMI path.

### Gated outputs, resets, and domains

- `struct clk_branch` is used for the exported on/off gates. The branch set is diverse: interconnect clocks, peripheral functional clocks, eCPRI/Ethernet support clocks, PCIe clocks, USB clocks, SDCC5, SM bus, and TSC.
- `struct gdsc` models three power domains: `pcie_0_gdsc`, `pcie_0_phy_gdsc`, and `usb30_prim_gdsc`.
- `struct qcom_reset_map gcc_qdu1000_resets[]` defines reset lines for eCPRI, Ethernet wrapper, PCIe, PHY blocks, PDM, QUPV3 wrappers, SDCC5, TSC, and USB/PHY resets.
- `struct clk_regmap *gcc_qdu1000_clocks[]` is the exported clock table indexed by `dt-bindings/clock/qcom,qdu1000-gcc.h`. This table is the main API surface used by other drivers.
- `struct clk_rcg_dfs_data gcc_dfs_clocks[]` opts the QUPV3 wrapper serial engine sources into DFS support.
- `struct qcom_cc_desc gcc_qdu1000_desc` packages the regmap config plus clock, reset, and GDSC tables for framework registration.

One distinguishing feature of this file is the visible eCPRI and Ethernet-related clock surface. The clock array exports eCPRI CC GPLL source branches, eCPRI XO/AHB paths, Ethernet HM APB clocks, and debug/interconnect clocks that are not present in a more consumer-device-centric GCC driver.

## Control Flow

### Static graph

Most control flow is encoded through object relationships:

1. TCXO and a few external inputs enter through `DT_*` indexes.
2. GPLLs and post-dividers create internal high-frequency roots.
3. Parent maps define legal mux selections for each source clock.
4. RCGs and muxes choose or synthesize rates for subsystem-specific sources.
5. Branch clocks gate those sources for consumers.
6. Export arrays publish the final clocks, resets, and GDSCs by binding-defined ID.

This is the standard Qualcomm GCC pattern, but the subsystem mix here leans toward PCIe plus eCPRI/Ethernet infrastructure.

### Probe path

`gcc_qdu1000_probe()` performs the runtime registration:

1. `qcom_cc_map()` maps the controller registers according to `gcc_qdu1000_desc`.
2. `regmap_update_bits(regmap, 0x9d024, BIT(14), BIT(14))` forces `FORCE_MEM_CORE_ON` for `gcc_pcie_0_mstr_axi_clk`. Unlike the QCS8300 driver, this is done with a direct register write rather than a named helper.
3. `qcom_cc_register_rcg_dfs()` registers the DFS-capable QUPV3 source clocks.
4. `qcom_cc_really_probe()` publishes all clocks, resets, and GDSCs.
5. Any registration failure is routed through `dev_err_probe()` with a GCC-specific error message.

The module is registered through `subsys_initcall(gcc_qdu1000_init)` and removed through the matching `module_exit()` path.

## Dependencies

The file depends on the Linux clock/provider stack and Qualcomm clock helper types:

- Linux headers: `clk-provider`, `module`, `of`, `platform_device`, and `regmap`.
- Qualcomm clock helper headers: `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap.h`, `clk-regmap-divider.h`, `clk-regmap-mux.h`, `clk-regmap-phy-mux.h`, `gdsc.h`, and `reset.h`.
- Device-tree clock IDs from `dt-bindings/clock/qcom,qdu1000-gcc.h`.

It also depends on external parent clock providers for:

- TCXO.
- Sleep clock.
- PCIe 0 pipe clock.
- PCIe 0 PHY auxiliary clock.
- USB3 PHY wrapper pipe clock.

Those inputs are referenced by index and must exist in the device-tree clock topology for runtime registration to function correctly.

## Integration Points

The driver integrates into the kernel through:

- `of_device_id gcc_qdu1000_match_table[]` with compatible `qcom,qdu1000-gcc`.
- `gcc_qdu1000_clocks[]`, which is the primary provider table for client drivers requesting GCC clocks by binding ID.
- `gcc_qdu1000_resets[]`, which exposes reset-controller services for the covered peripherals.
- `gcc_qdu1000_gdscs[]`, which exposes PCIe and USB30 power domains.
- DFS registration for QUPV3 wrapper serial clocks.

The strongest subsystem integration points visible in this file are:

- PCIe 0: aux, PHY aux, rechange, pipe, AXI, clockref, reset, and separate controller/PHY GDSCs.
- USB30 primary: master, mock UTMI, sleep, PHY aux/com aux, pipe, reset, and GDSC.
- QUPV3 wrappers 0 and 1: core/core_2x clocks plus eight serial engine clocks each, with DFS registration on the source RCGs.
- Storage and utility clocks: SDCC5, PDM, SM bus, and TSC.
- eCPRI/Ethernet-facing infrastructure: eCPRI CC source branches, DMA/GSI clocks, Ethernet HM APB clocks, and debug/interconnect paths.

## Risks

- The file contains many raw register offsets and bit encodings. A single wrong register address, halt register, or reset entry would not be caught by the compiler and would likely manifest as probe-time or peripheral bring-up failure.
- The direct `regmap_update_bits()` call for PCIe memory-core forcing is less self-documenting than the helper-based approach used in some sibling drivers. Future maintainers must know the semantic meaning of register `0x9d024` bit 14.
- Parent-map and frequency-table correctness is critical for eCPRI and PCIe paths. Wrong parent IDs or rate encodings could produce subtle timing failures rather than obvious hard failures.
- DFS registration only covers QUPV3 serial source clocks. If other programmable sources later need DFS participation, the omission would be silent.
- This driver mixes ordinary peripheral clocks with platform-specific eCPRI/Ethernet clocking. That broad surface area increases regression risk when changing shared PLL roots or export-table ordering.
- The GDSC coverage is relatively small compared with the total clock surface. If additional domains require explicit power control, this file does not currently express them.

## Test and Build Signals

- The file has the structure of a normal Linux kernel platform driver: `MODULE_DEVICE_TABLE`, `subsys_initcall`, `module_exit`, and module metadata are all present.
- There are no in-file tests, assertions, or debug self-checks. The expected validation path is kernel compilation plus runtime probing on QDU1000 hardware.
- Build correctness depends on the binding header IDs matching the `gcc_qdu1000_clocks[]` and reset/GDSC tables. A mismatch here would break consumers even if the file still compiles.
- Runtime correctness depends on a valid `qcom,qdu1000-gcc` device-tree node, accessible MMIO matching the `regmap_config`, and availability of the external parent clocks referenced by the `DT_*` indexes.
- Probe has explicit failure points for register mapping, DFS registration, and final framework publication. The final registration error path uses `dev_err_probe()`, which is a signal that deferred-probe and standard kernel error reporting are expected parts of deployment.
