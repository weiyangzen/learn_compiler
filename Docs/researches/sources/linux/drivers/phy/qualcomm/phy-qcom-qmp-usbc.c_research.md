# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-usbc.c

## Purpose
This file implements the Qualcomm QMP USB-C PHY platform driver. It provides a USB3 PHY and, for combined USB3/DisplayPort configurations, a DP PHY over one QMP block. The driver programs SoC-specific QSERDES/PCS initialization tables, manages shared resets, clocks, regulators, Type-C orientation changes, optional TCSR registers, and runtime suspend autonomous wake detection.

## Important APIs/Data Structures
- `struct qmp_usbc` is the runtime state: mapped register windows, clock/reset/regulator handles, USB and DP `struct phy` instances, Type-C orientation, DP link options, TCSR regmap fields, and init counts.
- `struct qmp_phy_cfg` describes each compatible: register offsets, USB/DP init tables, regulator/reset lists, register layout array, and DP callback hooks.
- `struct qmp_usbc_offsets` maps single-MMIO resources into SERDES, PCS, TX/RX, and optional DP sub-block pointers.
- USB PHY ops are `qmp_usbc_usb_enable`, `qmp_usbc_usb_disable`, and `qmp_usbc_usb_set_mode`.
- DP PHY ops are `qmp_usbc_dp_enable`, `qmp_usbc_dp_disable`, `qmp_usbc_dp_configure`, `qmp_usbc_dp_calibrate`, `qmp_usbc_dp_power_on`, and `qmp_usbc_dp_power_off`.
- Clock provider APIs expose a fixed USB pipe clock plus DP link and pixel clocks through `qmp_usbc_clks_hw_get`.
- Type-C integration is through `typec_switch_register()` and `qmp_usbc_typec_switch_set()` when `CONFIG_TYPEC` is enabled.

## Control Flow
Probe allocates `qmp_usbc`, stores match data, gets regulators, optionally registers a Type-C switch, parses TCSR phandles, and parses either the legacy child-node binding or the newer single-resource binding. It then enables runtime PM in forbidden-by-default mode, registers PHY-generated clocks, creates the USB PHY, optionally creates the DP PHY, and registers an OF PHY provider with `qmp_usbc_phy_xlate`.

USB initialization uses `qmp_usbc_com_init()` to enable supplies/clocks and deassert resets, sets USB mode, powers on the USB PCS/SERDES path with the configured tables, waits for PHY status, and increments `usb_init_count`. USB exit reverses the power state and tears down shared resources when no function remains active.

DP initialization shares the common init path, configures AUX and DP TX, accepts DP link configuration through `phy_configure`, calibrates swing/pre-emphasis, programs rate-specific SERDES values during power-on, and reports link/pixel rates through the registered clock ops.

Runtime suspend enables autonomous mode interrupts and optional clamp control before disabling clocks. Runtime resume reenables clocks and clears autonomous mode. Type-C orientation changes reinitialize the active USB path under `phy_mutex`.

## Dependencies
- Linux PHY framework, platform driver, runtime PM, reset, regulator, clock, regmap, syscon, and OF APIs.
- Qualcomm QMP register headers included by `phy-qcom-qmp.h`, `phy-qcom-qmp-common.h`, `phy-qcom-qmp-dp-phy.h`, and `phy-qcom-qmp-dp-phy-v2.h`.
- Device-tree compatibles include `qcom,msm8998-qmp-usb3-phy`, `qcom,qcm2290-qmp-usb3-phy`, `qcom,qcs615-qmp-usb3-dp-phy`, `qcom,qcs615-qmp-usb3-phy`, `qcom,sdm660-qmp-usb3-phy`, and `qcom,sm6115-qmp-usb3-phy`.
- Optional Type-C support depends on `CONFIG_TYPEC`; DP clock IDs come from `dt-bindings/phy/phy-qcom-qmp.h`.

## Integration Points
- USB and DP consumers obtain PHYs through the OF xlate IDs `QMP_USB43DP_USB3_PHY` and `QMP_USB43DP_DP_PHY`; no-argument legacy consumers get the USB PHY.
- GCC/display clock controllers consume the fixed pipe, DP link, and DP VCO-div clocks registered by this PHY.
- TCSR syscon entries provide VLS clamp and optional DP PHY mode registers.
- Type-C switch callbacks let connector orientation changes update lane selection while the PHY is active.
- Runtime PM coordinates low-power autonomous wake behavior with USB link state in `qmp->mode`.

## Risks
- The source contains duplicated initializer/member lines in the visible subset, such as duplicate `.determine_rate` and duplicated RX table entries; these should be checked with a real build.
- Shared USB/DP resource lifetime is subtle: `usb_init_count`, `dp_init_count`, and `phy_mutex` must remain consistent across error paths and Type-C reconfiguration.
- Register table values are SoC-specific magic constants, so wrong match data or offsets can silently misprogram hardware.
- Runtime suspend depends on the current USB mode to select wake interrupts; stale mode values can make wake unreliable.
- Legacy and new DT parsing paths map resources differently, increasing binding compatibility risk.

## Test/Build Signals
- Build signal: compile with the relevant Qualcomm PHY Kconfig option and the listed compatibles enabled in DT; syntax and duplicate-initializer warnings are important for this file.
- Runtime signal: probe should create one USB PHY and, on DP-capable configs, one DP PHY plus clock providers.
- USB signal: `phy_init` should complete without PHY status timeout and SuperSpeed link training should succeed.
- DP signal: DP `phy_configure`, calibration, link clock, and pixel clock rates should match requested link rates of 1.62, 2.7, or 5.4 Gbps.
- PM signal: runtime suspend/resume should preserve wake behavior and recover clocks without reinitialization failures.
