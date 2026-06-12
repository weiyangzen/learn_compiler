# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-uniphy-pcie-28lp.c

## Purpose
This file implements a Qualcomm UNIPHY PCIe PHY driver for 28LP/IPQ-family hardware. It supports lane-wise register initialization, reset sequencing, clock management, and fixed-rate pipe clock provider registration for PCIe controllers.

## Important APIs/Data Structures
- `enum qcom_uniphy_pcie_type` names supported PCIe PHY generations.
- `struct qcom_uniphy_pcie_regs` stores register/value init pairs.
- `struct qcom_uniphy_pcie_data` stores lane offset, PHY type, init sequence, sequence length, and pipe clock rate.
- `struct qcom_uniphy_pcie` stores the PHY runtime state: device, match data, clocks, resets, MMIO base, and lane count.
- PHY ops are `qcom_uniphy_pcie_power_on` and `qcom_uniphy_pcie_power_off`.
- `phy_pipe_clk_register()` registers a fixed-rate `phy%d_pipe_clk_src`.

## Control Flow
Probe allocates state, reads match data and `num-lanes`, maps MMIO, obtains all clocks and reset controls, creates a generic PHY, registers the fixed pipe clock, and registers the PHY provider.

Power-on asserts resets, waits, deasserts resets, waits for pipe-clock stabilization, enables all clocks, waits again, then runs `qcom_uniphy_pcie_init()` over each lane. Power-off disables clocks and asserts resets. Initialization iterates the compatible-specific register table for each lane, advancing by `lane_offset`.

## Dependencies
- Linux platform, PHY, clock, fixed-rate clock provider, reset, MMIO, OF match, and units APIs.
- Compatible match data includes `qcom,ipq5018-uniphy-pcie-phy` and `qcom,ipq5332-uniphy-pcie-phy`.
- Device tree must provide `num-lanes`, MMIO resource, clocks, and reset controls.

## Integration Points
- PCIe host controllers consume the PHY through `of_phy_simple_xlate`.
- GCC consumes the PHY-generated fixed pipe clock source; rates are 125 MHz for IPQ5018 data and 250 MHz for IPQ5332 data.
- Lane programming supports multi-lane hardware by applying the same sequence at offset-strided lane bases.

## Risks
- The `phy_to_dw_phy` macro references `struct qca_uni_pcie_phy`, which is not defined in this file and appears unused; if used later it would be wrong.
- `phy_pipe_clk_register()` logs failure in probe but probe does not return the failure, so a missing pipe clock provider may be tolerated unintentionally.
- No explicit validation constrains `num-lanes`; invalid DT can walk beyond the mapped hardware register space.
- Reset and clock timing constants are fixed and may be sensitive across SoC revisions.

## Test/Build Signals
- Build signal: compile with the IPQ UNIPHY PCIe driver and clock-provider APIs.
- Probe signal: `num-lanes`, reset array, all clocks, PHY creation, and pipe clock registration should succeed.
- Runtime signal: power-on should complete reset/clock sequencing and write init tables for each lane.
- PCIe signal: endpoint link training should reach the expected generation after PHY power-on.
