# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-pcs-pcie-v4.h

## Purpose

This header is the QMP V4 PCIe PCS register map. It names PCIe-specific status, power-state, endpoint reference-clock, receiver detection, oscillator detection, equalization, preset, and RX equalization-evaluation registers.

## Important APIs/Data Structures

The exported `QPHY_V4_PCS_PCIE_*` macros cover a dense offset range from `INT_AUX_CLK_STATUS` at `0x00` through `RXEQEVAL_TIME` at `0xf0`. The groups include power-state configuration, endpoint reference-clock drive/control, L1.1/L1.2 wake delays, oscillator-detection mode registers, equalization config, and preset pre/post-cursor tables.

## Control Flow

The header has no executable logic. In the listed PCIe driver, these macros are embedded in V4-generation PCS_MISC init tables and are programmed by `qmp_pcie_init_registers()` after the relevant MMIO base is selected.

## Dependencies

The file is self-contained, but direct use depends on `phy-qcom-qmp-pcie.c` or a similar driver providing a PCS/PCS_MISC base and table-driven write helpers.

## Integration Points

It is directly included by `phy-qcom-qmp-pcie.c` and supports IPQ, SC, SDM, SM, and related V4-style PCIe PHY configurations. The macros are used with `QMP_PHY_INIT_CFG()` table entries that tune PCIe link training, reference-clock behavior, and low-power wake timing.

## Risks

The register list is broad and generation-specific. Confusing V4 with V4.20, V5, or V6 layouts can shift equalization or wake-timing writes to the wrong offsets. Preset registers are especially sensitive because poor values can produce marginal high-speed PCIe links while still allowing the driver to probe.

## Test/Build Signals

Compile-time signal is successful resolution of V4 PCIe PCS table macros. Runtime signals are PCS status clearing, successful PCIe link training, stable L1 substates, and no timeout from the PCIe PHY driver's initialization poll.
