# Research: sources/linux/drivers/clk/qcom/gcc-mdm9607.c

## Purpose
This file implements the Qualcomm GCC driver for the MDM9607 platform. It defines the main PLL sources and the clock tree needed for APSS, BIMC/NOC, BLSP1 serial peripherals, crypto, PDM, SDCC, USB HS/HSIC, QDSS, and modem-facing fabric clocks, then registers them as a single Qualcomm clock controller with reset support.

## Important APIs and Data Structures
- `struct clk_alpha_pll` and `struct clk_alpha_pll_postdiv` define `gpll0_early/gpll0` and `gpll2_early/gpll2`; `struct clk_pll` plus `struct clk_regmap` define `gpll1` and `bimc_pll` with voteable wrappers.
- Parent maps and `struct clk_parent_data` arrays encode which external or internal sources each root can select: `xo`, `sleep_clk`, GPLL0, GPLL1, GPLL2, and BIMC PLL vote outputs.
- `struct freq_tbl` entries drive most rate-programmable clocks. Distinct tables exist for APSS AHB, BLSP I2C/SPI/UART, crypto, SDCC, APSS TCU, USB HS system, HSIC, and other roots.
- `struct clk_rcg2` is the central source-clock abstraction. It appears for nearly every programmable root, including NoC clocks and peripheral application clocks.
- `struct clk_branch` exposes the final gates seen by consumers. Many branch clocks use `CLK_SET_RATE_PARENT`, so consumer requests can reprogram the backing RCG.
- `struct qcom_reset_map gcc_mdm9607_resets[]` provides reset control for USB HS/HSIC, the modem restart path, and USB PHY resets.
- `struct qcom_cc_desc gcc_mdm9607_desc` packages the clock array, reset array, and regmap configuration for common registration.

## Control Flow
The file is declarative until probe. It first describes the source PLLs, then parent maps, then programmable roots, then leaf branches, then the exported clock table and reset map.

Probe flow is slightly more specialized than the newer Kaanapali driver:
- `gcc_mdm9607_init()` registers the platform driver with `core_initcall`.
- The platform driver matches `"qcom,gcc-mdm9607"`.
- `gcc_mdm9607_probe()` first calls `qcom_cc_map()` to obtain the GCC regmap directly.
- After mapping, it writes `BIT(0)` to register `0x45000` with `regmap_update_bits()` to vote for GPLL0 before full registration. The comment states this is required by `acpuclock`.
- Only after that early vote does it call `qcom_cc_really_probe(&pdev->dev, &gcc_mdm9607_desc, regmap)`.

The clock tree follows a common Qualcomm pattern: PLLs feed RCG roots, and RCG roots feed branch clocks. Representative paths are:
- `gpll0/gpll1/gpll2` into BLSP1 QUP/UART roots.
- `bimc_pll_vote` into NoC clocks and BIMC-related roots.
- `usb_hs_system_clk_src`, `usb_hsic_clk_src`, and `usb_hsic_system_clk_src` into the USB and HSIC branches.
- `sdcc1_apps_clk_src` and `sdcc2_apps_clk_src` into the SD card application branches.

## Dependencies
- Linux clock, regmap, platform-driver, and reset-controller infrastructure.
- Qualcomm helper headers `common.h`, `clk-regmap.h`, `clk-alpha-pll.h`, `clk-pll.h`, `clk-rcg.h`, `clk-branch.h`, and `reset.h`.
- Device-tree clock IDs from `dt-bindings/clock/qcom,gcc-mdm9607.h`.
- External parents named in firmware data, mainly `xo` and `sleep_clk`.
- Qualcomm common clock-controller helpers `qcom_cc_map()` and `qcom_cc_really_probe()`.

## Integration Points
- APSS integration is explicit: the probe path forces a GPLL0 vote because CPU clocking depends on it before or during full driver registration.
- BLSP1 integration is extensive, with per-instance roots and branches for six QUP I2C/SPI blocks and six UART application clocks.
- Interconnect and memory-fabric integration appears through `pcnoc_bfdcd_clk_src`, `system_noc_bfdcd_clk_src`, `bimc_ddr_clk_src`, and modem/APSS-facing branches.
- USB integration spans both USB HS and USB HSIC clocks, plus reset entries for controller and PHY paths.
- Consumers use exported DT binding IDs to acquire clocks from the single `gcc_mdm9607_clocks[]` namespace.

## Risks
- The probe-time hardcoded GPLL0 vote is necessary but fragile. If that register or bit is wrong for a variant, the CPU clock dependency can fail before the rest of the driver has a chance to recover.
- The driver mixes several PLL styles: alpha PLLs, classic PLLs, and vote wrappers. Misunderstanding which object is safe to parent from or vote on can introduce subtle sequencing bugs.
- Many leaf branches depend on parent propagation through `CLK_SET_RATE_PARENT`. That makes rate changes cross subsystem boundaries and raises the chance of unintended side effects when one consumer changes a shared root.
- USB and HSIC paths are sensitive because they rely on precise fixed-rate tables and separate reset lines for controller and PHY blocks.
- Like most GCC drivers, the implementation is register-map heavy and offers little runtime validation beyond whether registration succeeds.

## Test/Build Signals
- The file carries normal kernel module metadata and a platform driver with DT match support for `"qcom,gcc-mdm9607"`.
- `core_initcall` indicates the clock controller is expected early in boot but not as early as a `subsys_initcall` driver.
- The explicit GPLL0 vote in probe is a strong bring-up signal: successful boot depends on that side effect, not only on descriptor registration.
- There is no embedded unit test or self-check. Useful integration signals are successful clock registration, working BLSP/USB/SDCC peripherals, and absence of failures when APSS-related consumers request clocks.
