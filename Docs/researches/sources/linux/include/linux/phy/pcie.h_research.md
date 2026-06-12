# Research: sources/linux/include/linux/phy/pcie.h

## Purpose
`pcie.h` defines PCIe-specific generic PHY submode constants.

## Important APIs/Data Structures
- `PHY_MODE_PCIE_RC` selects PCIe root-complex mode.
- `PHY_MODE_PCIE_EP` selects PCIe endpoint mode.
- `PHY_MODE_PCIE_BIFURCATION` selects bifurcated PCIe lane mode.

## Control Flow
There is no runtime flow in the header. Consumers pass these constants as submodes to generic PHY mode-setting operations.

## Dependencies
The file has no includes beyond its guard and is intended to be paired with `linux/phy/phy.h` generic PHY APIs.

## Integration Points
It integrates PCIe controller drivers and PCIe-capable PHY drivers through shared mode identifiers, especially for SoCs that can switch a PHY between RC, EP, and bifurcated lane configurations.

## Risks
The constants use fixed integer values that must not collide with other mode namespaces expected by PHY implementations. Callers must ensure the provider actually supports the selected submode.

## Test/Build Signals
Build signals are PCIe PHY drivers accepting these constants. Runtime signals include successful PHY mode selection before PCIe controller initialization and link training in RC/EP/bifurcation configurations.
