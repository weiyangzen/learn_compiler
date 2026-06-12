# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-edp.c

## Purpose
This file implements Qualcomm eDP/DP QMP PHY support for several SoCs. It handles power sequencing, AUX configuration, lane voltage/pre-emphasis configuration, PLL programming for supported DP link rates, and registration of link and pixel clock providers derived from the PHY state.

## Important APIs/Data Structures
- `struct qcom_edp` stores MMIO regions, clocks, regulators, generic PHY, cached DP options, and two `clk_hw` outputs.
- `struct qcom_edp_phy_cfg` selects AUX table, VCO divider table, swing/pre-emphasis tables, eDP/DP default, and version-specific operations.
- `struct phy_ver_ops` abstracts PLL, SSC, reset-state-machine, bias, clock-forward, and power-on register differences for v4, v6, and v8 hardware.
- `qcom_edp_ops` implements `.init`, `.configure`, `.power_on`, `.power_off`, `.set_mode`, and `.exit`.

## Control Flow
Probe maps four resources (`edp`, `tx0`, `tx1`, `pll`), obtains all clocks, gets two supplies, sets regulator loads, registers two clock outputs, creates the PHY, and registers a simple provider. Init enables supplies and clocks, applies AUX and power-down sequencing, and configures bias. Configure caches `phy_configure_opts_dp` and optionally writes voltage/pre-emphasis tables. Power-on runs the version-specific common power-on path, optionally configures SSC, programs the PLL for link rates 1620/2700/5400/8100 Mbps, configures TX lanes, sets VCO divider and pixel frequency, starts the reset state machine, enables lane drivers according to lane count, polls PHY ready status, and updates the exported link/pixel clock rates. Exit disables clocks and supplies.

## Dependencies
The driver depends on generic PHY, DP PHY option definitions, clk provider APIs, regulators, platform MMIO resources, polling/delay helpers, OF match data, and QMP register header files included from the same driver family.

## Integration Points
Display drivers consume the generic PHY and may also consume the two clock outputs through the OF clock provider. `phy_set_mode()` must use `PHY_MODE_DP`; the submode selects eDP behavior. Device-tree compatibles select SoC-specific tables for sc7280, sc8180x, sc8280xp, sa8775p, x1e80100, and glymur variants.

## Risks
Only four link rates are accepted; other rates fail PLL/VCO setup. Clock recalculation depends on cached `dp_opts`, so consumers must configure the PHY before relying on clock rates. Voltage/pre-emphasis table entries with `0xff` are invalid and return `-EINVAL`. Several init helper failures return without disabling supplies/clocks after they were enabled, which makes error-path review important.

## Test/Build Signals
Build signals include successful compilation against QMP register headers and `CONFIG_PHY_QCOM_EDP`. Runtime signals include regulator load setup, clock provider registration, successful AUX/PLL programming, `DP_PHY_STATUS` ready polling, and expected link/pixel clock rates for each supported link rate.
