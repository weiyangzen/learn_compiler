# Research: sources/linux/drivers/phy/starfive/phy-jh7110-pcie.c

## Purpose
This file implements the StarFive JH7110 PCIe 2.0 PHY provider, with optional USB3 mode switching through syscon registers. It programs KVCO fine tuning and exposes a `.set_mode` operation for PCIe or USB roles.

## Important APIs/Data Structures
`struct jh7110_pcie_phy` stores the PHY, STG and SYS syscon regmaps, MMIO base, syscon offsets, and current mode. `jh7110_pcie_phy_ops` exposes `.set_mode`. Helper functions configure USB3 mode, PCIe mode, and KVCO gain.

## Control Flow
Probe maps MMIO, creates the PHY, optionally looks up `starfive,sys-syscon` and `starfive,stg-syscon` phandles with offsets, writes KVCO tuning registers, sets PHY drvdata, and registers a simple provider. `set_mode` switches USB host/device/OTG requests to USB3 mode or `PHY_MODE_PCIE` to PCIe mode, avoiding repeated writes when the mode is unchanged.

## Dependencies
The driver depends on platform MMIO, syscon/regmap, generic PHY, OF, and bit helpers.

## Integration Points
The compatible is `starfive,jh7110-pcie-phy`. USB3-capable mode switching requires both SYS and STG syscon phandles; otherwise only default PCIe-style behavior is available. PCIe and USB controllers integrate through `phy_set_mode()`.

## Risks
USB3 mode fails if syscon phandles are absent, while PCIe mode silently accepts missing syscon because hardware defaults to PCIe. The file defines `PCIE_USB3_PHY_ENABLE` twice, which is harmless but noisy. Mode is not initialized to a specific default enum value beyond zeroed allocation.

## Test/Build Signals
Build is controlled by `CONFIG_PHY_STARFIVE_JH7110_PCIE`. Runtime signals include KVCO register writes at probe, successful syscon updates when switching to USB mode, and working PCIe or USB3 connectivity.
