# Research: sources/linux/drivers/phy/lantiq/phy-lantiq-vrx200-pcie.c

## Purpose
This driver initializes Lantiq/Intel VRX200 and ARX300 PCIe PHYs. It programs PLL, TX, RX, and workaround registers for each PHY instance, handles 36 MHz reference mode setup, waits for PLL lock, and exposes each lane through Generic PHY.

## Important APIs/Data Structures
`struct ltq_vrx200_pcie_phy_priv` stores device, MMIO/regmap base, PHY array or instance data, and reference-clock mode. `ltq_vrx200_pcie_phy_ops` implements init, exit, power on, and power off. Register macros cover PLL control/status, TX/RX control blocks, analog controls, and load/force bits.

## Control Flow
Probe maps the PHY registers, creates PHY instances through a custom xlate path, and registers the provider. Init applies common setup, optional 36 MHz PLL programming, and documented workarounds. Power-on enables the PHY sequence, waits for PLL lock with timeout, and releases lane operation. Power-off disables or resets the PHY state. Exit reverses initialization where applicable.

## Dependencies
The driver depends on Generic PHY, regmap MMIO, OF phandle translation, MMIO accessors, bitfield helpers, and delay/polling APIs. It is selected by `PHY_LANTIQ_VRX200_PCIE`.

## Integration Points
VRX200/ARX300 PCIe controller nodes request PHY instances from this provider. Device tree selects the compatible and may provide reference-clock mode properties consumed during setup.

## Risks
The PHY programming sequence is highly register-specific and includes workaround writes; omissions or wrong reference-clock mode lead to PLL lock failures. Power-on depends on polling PLL status, but other analog readiness states may not be checked. Multi-instance xlate must match hardware lane numbering.

## Test/Build Signals
Build coverage is via `CONFIG_PHY_LANTIQ_VRX200_PCIE`. Runtime signals include no PLL timeout, successful PCIe link training, and correct behavior for both default and 36 MHz reference configurations.
