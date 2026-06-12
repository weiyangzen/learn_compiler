# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-pcs-pcie-v6.h

## Purpose

This header provides QMP V6 PCIe PCS offsets that differ from V5. It focuses on equalization, RX evaluation, power-state settings, endpoint refclock drive, oscillator actions, and lane-1 insignia controls.

## Important APIs/Data Structures

Macros include `QPHY_PCIE_V6_PCS_PCIE_EQ_CONFIG1`, `RXEQEVAL_TIME`, `POWER_STATE_CONFIG2`, `POWER_STATE_CONFIG4`, `ENDPOINT_REFCLK_DRIVE`, `OSC_DTCT_ACTIONS`, and `QPHY_PCIE_V6_PCS_LANE1_INSIG_SW_CTRL2/MX_CTRL2`.

## Control Flow

There is no executable code. In `phy-qcom-qmp-pcie.c`, V6 PCIe PCS macros appear in SoC-specific init tables and are written through the QMP table configuration path.

## Dependencies

The header is self-contained but must be paired with the correct V6 PCS or PCS_LANE1 MMIO base. It is directly included by the listed PCIe driver.

## Integration Points

The integration point is V6 PCIe PHY configuration in the QMP PCIe driver, including RC and EP mode-specific tables for hardware that requires different register programming by mode.

## Risks

The macro prefix includes both `PCIE` and `PCS_PCIE`, and offsets overlap conceptually with V5 names. Table authors must verify generation and base selection carefully. Incorrect lane-1 base handling can affect only multi-lane cases, making failures configuration-dependent.

## Test/Build Signals

Build signal is successful resolution of V6 PCIe table macros. Runtime signals are PCS status clearing, expected refclock behavior, and stable PCIe link training for both root-complex and endpoint modes where supported.
