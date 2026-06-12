# Research: sources/linux/include/dt-bindings/phy/phy-imx8-pcie.h

## Purpose
Defines i.MX8 PCIe reference-clock pad mode constants.

## Important APIs/Data Structures
The API consists of `IMX8_PCIE_REFCLK_PAD_UNUSED`, `IMX8_PCIE_REFCLK_PAD_INPUT`, and `IMX8_PCIE_REFCLK_PAD_OUTPUT`.

## Control Flow
DTS selects how the PCIe reference-clock pad is used; the i.MX8 PCIe PHY/controller setup code configures pad direction or disables it accordingly.

## Dependencies
Self-contained; values map to i.MX8 PCIe refclk pad modes.

## Integration Points
Integrated by i.MX8 PCIe PHY/controller device-tree nodes and board clock topology descriptions.

## Risks
The pad mode must match board wiring. Driving an input-only topology or leaving a required output unused can break PCIe link training.

## Test/Build Signals
Signals include PCIe PHY probe, reference-clock availability, and successful endpoint/root-complex link training.
