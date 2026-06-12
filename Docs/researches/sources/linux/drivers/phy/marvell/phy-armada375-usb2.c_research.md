# Research: sources/linux/drivers/phy/marvell/phy-armada375-usb2.c

## Purpose
This driver controls the Armada 375 USB2 cluster PHY mux/enable state. The cluster has shared configuration controlling which USB port uses the PHY and whether the PHY is disabled.

## Important APIs/Data Structures
`struct armada375_cluster_phy` stores the device, MMIO base, currently selected port, and PHY instances. `armada375_usb_phy_ops` implements `.init`. A custom xlate function maps phandle arguments to cluster ports and enforces valid usage.

## Control Flow
Probe maps the cluster register, creates PHY instances, initializes private state, and registers a custom provider. Xlate validates the requested USB port and returns the associated PHY. Init updates the shared cluster register: it clears the disable bit and selects the requested port or disables conflicting access depending on current state.

## Dependencies
The driver depends on Generic PHY, OF phandle parsing, MMIO accessors, and Armada 375 platform configuration. It is selected by `ARMADA375_USBCLUSTER_PHY`.

## Integration Points
Armada 375 USB controller nodes consume the cluster PHY through phandles. Because the hardware register is shared, consumers integrate through the custom xlate and init path rather than independent PHY hardware blocks.

## Risks
The cluster is a shared resource; conflicting USB port selections can fail or leave only one active user. There is no power-off callback to release ownership explicitly. The driver relies on correct phandle arguments for port selection.

## Test/Build Signals
Build coverage is via `CONFIG_ARMADA375_USBCLUSTER_PHY`. Runtime signals include successful provider registration, correct port selection for each USB controller, and no conflicts when only supported port combinations are used.
