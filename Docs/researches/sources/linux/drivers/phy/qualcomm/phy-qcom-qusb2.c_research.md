# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qusb2.c

## Purpose
This file implements the Qualcomm QUSB2 high-speed USB2 PHY platform driver. It supports multiple Qualcomm SoCs through register layouts, initialization tables, board tuning overrides, optional nvmem trim data, TCSR clock-scheme detection, and runtime PM wake handling.

## Important APIs/Data Structures
- `struct qusb2_phy` holds the generic PHY, MMIO base, clocks (`cfg_ahb`, `ref`, optional `iface`), reset, regulators, optional TCSR regmap, nvmem cell, tuning overrides, config pointer, mode, and initialization state.
- `struct qusb2_phy_cfg` describes per-compatible init tables, register layout, clock scheme behavior, powerdown bits, PLL status mask, autoresume bit, and efuse/TUNE register behavior.
- `struct qusb2_phy_init_tbl` and `enum qusb2phy_reg_layout` allow tables to reference either fixed offsets or layout-indexed offsets.
- `struct override_params` groups DT tuning overrides such as impedance offset, HSTX trim, pre-emphasis, bias, charge, and disconnect trim.
- PHY ops are `qusb2_phy_init`, `qusb2_phy_exit`, and `qusb2_phy_set_mode`.
- PM ops are `qusb2_phy_runtime_suspend` and `qusb2_phy_runtime_resume`.

## Control Flow
Probe maps MMIO, gets clocks/resets/regulators, stores match config, looks up optional TCSR and nvmem cells, reads optional DT tuning properties, enables runtime PM in forbidden-by-default mode, creates the generic PHY, and registers an OF PHY provider.

`qusb2_phy_init()` enables regulators and clocks, resets the PHY, powers it down, applies the compatible-specific init table, applies board overrides and nvmem trim, powers the PHY up, determines single-ended versus differential clock scheme, optionally enables the reference clock, writes PLL clock selection, and checks the configured lock/status bit.

`qusb2_phy_exit()` powers the PHY down, disables clocks/regulators, asserts reset, and clears `phy_initialized`. Runtime suspend configures DP/DM wake interrupts based on the stored USB speed/mode, optionally holds the PLL in reset, toggles autoresume for connected buses, and disables clocks. Runtime resume reverses this and clears interrupts.

## Dependencies
- Linux platform, PHY, runtime PM, regulator, clock, reset, syscon/regmap, nvmem, and OF APIs.
- DT binding constants from `dt-bindings/phy/phy-qcom-qusb2.h`.
- Compatible match data covers IPQ, MSM, QCS/QCM, SDM, and SM QUSB2 variants.
- Optional DT properties include `qcom,tcsr-syscon`, nvmem cell, and several `qcom,*-value` tuning overrides.

## Integration Points
- USB controllers consume the PHY through `of_phy_simple_xlate`.
- TCSR syscon selects reference clock scheme where readable; otherwise the config default is used.
- NVMEM provides HS transmit trim values and DT properties provide board-specific electrical tuning.
- Runtime PM relies on USB core calls to `set_mode` so wake interrupt polarity matches current DP/DM line state.

## Risks
- The visible source contains syntactic anomalies such as an extra `};`, duplicated `writel()` in `qcom_qusb2_phy_configure()`, and duplicated `if (!qphy->has_se_clk_scheme)` lines. These are likely build-breaking or at least need confirmation.
- If an optional `iface_clk` is absent, code paths still pass it to `clk_prepare_enable`; expected kernel helper behavior should be verified.
- Tuning values are written directly from DT/nvmem after narrowing to `u8`; invalid property ranges may be silently truncated.
- Runtime wake handling depends on accurate `qphy->mode`.
- PLL lock checking uses byte reads from layout-specific status registers; wrong layout data causes false lock failures or missed failures.

## Test/Build Signals
- Build signal: compile this file to catch the visible syntax/duplication issues.
- Probe signal: required clocks, resets, and regulators must resolve; optional TCSR/nvmem absence should be non-fatal except probe defer.
- Init signal: PHY should reach PLL/core-ready status after table programming and clock-scheme selection.
- PM signal: runtime suspend should arm DP/DM wake interrupts and runtime resume should clear them and restore clocks.
- Board signal: DT/nvmem tuning should alter the intended TUNE/IMP/BIAS/CHG registers without breaking USB2 enumeration.
