# Research: sources/linux/include/linux/pxa168_eth.h

## Purpose
Defines platform data for the PXA168 Ethernet driver.

## Important APIs/Data Structures
`struct pxa168_eth_platform_data` contains port number, PHY address, optional fixed speed/duplex, PHY interface mode, RX/TX queue sizes, and a board-specific init callback.

## Control Flow
Platform code passes this structure to the Ethernet driver. If speed is zero, the driver should autonegotiate speed and duplex; nonzero queue sizes override defaults.

## Dependencies
Includes `linux/phy.h` for PHY modes and speed/duplex constants.

## Integration Points
Legacy PXA/MMP platform device setup and the PXA168 Ethernet MAC driver use this contract.

## Risks
Wrong PHY address, interface type, or forced speed/duplex can prevent link. Queue sizing must match hardware/resource constraints.

## Test/Build Signals
Driver probe builds and board-level link tests, including autonegotiated and forced link modes, validate the data.
