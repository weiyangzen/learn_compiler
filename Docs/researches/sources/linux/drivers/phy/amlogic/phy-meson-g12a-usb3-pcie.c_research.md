# Research: sources/linux/drivers/phy/amlogic/phy-meson-g12a-usb3-pcie.c

## Purpose
This driver manages the Meson G12A combo PHY that can operate as USB3 or PCIe. It exposes a generic PHY with an OF xlate argument selecting `PHY_TYPE_USB3` or `PHY_TYPE_PCIE`.

## Important APIs/Data Structures
`struct phy_g12a_usb3_pcie_priv` stores base regmap, a synthetic CR-bus regmap, reference clock, reset array, exported PHY, and selected mode. `phy_g12a_usb3_pcie_cr_bus_read/write()` implement the internal 16-bit PHY CR bus through `PHY_R4/PHY_R5` handshakes. PHY ops include init/exit/power/reset.

## Control Flow
Probe maps MMIO, creates the base regmap and the CR-bus regmap, enables `ref_clk`, gets reset controls, creates the PHY, and registers a custom xlate. Xlate validates the first phandle argument and stores the mode. USB3 init resets the block, switches to USB3, applies several Synopsys CR-bus workarounds for SSPHY suspend, RX equalization, TX amplitude, MPLL loop control, VBOOST, and LOS tuning. PCIe mode skips USB3 init but uses power/reset ops to set PCIe power state and reset delays. USB3 power/reset paths are mostly no-ops except exit resets the block.

## Dependencies
The file depends on generic PHY, regmap MMIO/custom bus callbacks, reset arrays, a `ref_clk` clock, OF, and `dt-bindings/phy/phy.h`.

## Integration Points
The compatible is `amlogic,g12a-usb3-pcie-phy`. Device tree consumers must pass a PHY type argument, and USB3/PCIe controllers share one underlying PHY instance.

## Risks
The selected mode is stored globally in the private struct, so concurrent or multiple consumers with different modes would conflict. USB3 contains a TODO about bootloader PCIe state. CR-bus polling timeouts can break initialization if the internal handshake stalls.

## Test/Build Signals
Runtime checks include valid phandle mode selection, successful CR-bus read/write handshakes, SuperSpeed enumeration in USB3 mode, PCIe link training in PCIe mode, and no reset/clock probe failures.
