# Research: sources/linux/drivers/clk/qcom/gcc-sdx65.c

## Purpose
This file implements the Qualcomm Global Clock Controller driver for the SDX65 platform. It declares the clock tree, reset lines, and power domains that the common Qualcomm clock-controller framework exposes to the rest of the kernel, then binds them to the `qcom,gcc-sdx65` device-tree compatible during early boot.

## Important APIs and Data Structures
- `struct clk_alpha_pll gpll0` and `struct clk_alpha_pll_postdiv gpll0_out_even` provide the root programmable sources used by many downstream clocks.
- `struct parent_map`, `struct clk_parent_data`, and many `struct clk_rcg2` instances describe rate-generating command RCGR clocks for BLSP QUP, UART, CPU AHB, PCIe, PDM, SDCC, and USB blocks.
- `struct clk_regmap_mux` objects such as `gcc_pcie_pipe_clk_src` and `gcc_usb3_phy_pipe_clk_src` model mux-only sources that switch between external pipe clocks and `bi_tcxo`.
- `struct clk_branch` instances gate consumer-visible clocks and encode halt-register behavior; several PCIe and USB branches explicitly avoid normal halt checking because their domains can be hardware-controlled through GDSCs.
- `struct gdsc usb30_gdsc` and `struct gdsc pcie_gdsc` describe the controller power domains exported alongside the clocks.
- `static const struct qcom_reset_map gcc_sdx65_resets[]` maps GCC reset IDs to register offsets.
- `static const struct qcom_cc_desc gcc_sdx65_desc` is the descriptor handed to the shared Qualcomm clock-controller helpers.

## Control Flow
The file is almost entirely declarative: static tables define parents, frequency tables, branches, resets, and GDSCs. At runtime, `gcc_sdx65_init()` registers a `platform_driver`, the kernel matches it through `gcc_sdx65_match_table`, and `gcc_sdx65_probe()` performs bring-up. Probe maps the controller registers with `qcom_cc_map()`, marks a small CPUSS/NOC clock subset always enabled with `qcom_branch_set_clk_en()` and `regmap_update_bits()`, then finalizes registration through `qcom_cc_really_probe()`. After that point, other kernel subsystems consume the registered clocks, resets, and power domains through the common clock, reset, and genpd interfaces.

## Dependencies
- Linux common clock framework headers such as `<linux/clk-provider.h>`.
- Qualcomm internal clock helpers from `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap*.h`, `common.h`, `gdsc.h`, and `reset.h`.
- Device-tree clock IDs from `<dt-bindings/clock/qcom,gcc-sdx65.h>`.
- Regmap and platform-driver infrastructure for MMIO access and device binding.

## Integration Points
- Device tree integration is through the single compatible string `qcom,gcc-sdx65`.
- Consumers elsewhere in the kernel reference IDs from `qcom,gcc-sdx65.h` to request clocks such as BLSP serial clocks, PCIe clocks, SDCC clocks, and USB clocks.
- Reset consumers use the `gcc_sdx65_resets` map for peripheral block resets including PCIe, USB, QUP/UART, PDM, and SDCC.
- Power-domain users integrate through the two exported GDSCs for USB3 and PCIe.
- The probe path depends on the shared Qualcomm CC registration helpers, so any framework-side change in `qcom_cc_map()` or `qcom_cc_really_probe()` directly affects this driver.

## Risks
- The driver is register-layout specific; incorrect offsets or bit definitions would silently misconfigure clocks or resets because most logic is static data.
- Several branch clocks associated with hardware-controlled power domains intentionally bypass normal halt-status checking. That avoids false negatives, but it also reduces software visibility into whether a branch actually stabilized.
- The always-on CPUSS/NOC programming in probe is a board-critical policy decision. If those writes are wrong, early interconnect or CPU-facing access can become unstable before clients request clocks explicitly.
- Frequency tables are hand-authored. Unsupported rates or parent selections would surface as runtime clock-rate failures for serial, PCIe, SDCC, or USB consumers.

## Test and Build Signals
- Build-time confidence comes from compiling this file within the Qualcomm clock-controller subsystem and validating that the `qcom,gcc-sdx65.h` identifiers line up with the `gcc_sdx65_clocks` and reset arrays.
- Probe success depends on `qcom_cc_map()` returning a valid regmap and `qcom_cc_really_probe()` accepting the descriptor.
- Runtime smoke signals are successful registration of the GCC provider, working BLSP/UART/SDCC/PCIe/USB consumers, and absence of halt or reset timeouts when those peripherals are exercised.
