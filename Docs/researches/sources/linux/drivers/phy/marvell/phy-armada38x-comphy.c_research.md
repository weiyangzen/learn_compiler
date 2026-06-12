# Research: sources/linux/drivers/phy/marvell/phy-armada38x-comphy.c

## Purpose
This driver controls Armada 38x COMPHY lanes, primarily for Ethernet SGMII speed selection and lane muxing. It exposes COMPHY lanes through Generic PHY, programs selector bits, configures generation speed, and polls TX/RX PLL readiness.

## Important APIs/Data Structures
`struct a38x_comphy` stores device, base MMIO, selector base, and lane array. `struct a38x_comphy_lane` stores parent pointer, lane ID, port number, and PHY. `gbe_mux` maps COMPHY lanes to Ethernet port mux values. `a38x_comphy_ops` implements `.set_mode`. Helper functions update selector configuration, write masked COMPHY registers, set speed, and poll status.

## Control Flow
Probe maps the COMPHY register block, creates lane PHYs, and registers a custom xlate. Xlate validates the requested lane/port and stores the port mapping in the lane. `a38x_comphy_set_mode()` accepts supported Ethernet modes/submodes, disables previous configuration, selects muxing for the lane/port, programs SGMII generation speed fields for 1.25 or 3.125 Gbps, enables configuration, and polls both TX and RX PLL ready bits.

## Dependencies
The driver depends on Generic PHY Ethernet mode definitions, OF phandle parsing, MMIO accessors, polling helpers, and Armada 38x COMPHY register layout. It is selected by `PHY_MVEBU_A38X_COMPHY`.

## Integration Points
Ethernet controller nodes request a COMPHY lane and port via phandle arguments, then call `phy_set_mode()` for the desired SGMII/1000Base-X mode. The driver integrates with shared selector registers that route COMPHY lanes to GBE ports.

## Risks
The static `gbe_mux` table must match hardware lane/port routing. Only supported Ethernet modes are handled; unsupported SATA/USB/PCIe possibilities of COMPHY are outside this driver path. PLL polling failure prevents mode setup but prior register writes may already have changed mux or speed state.

## Test/Build Signals
Build coverage is via `CONFIG_PHY_MVEBU_A38X_COMPHY`. Runtime signals include successful xlate for intended lane/port pairs, PLL ready within timeout, and stable Ethernet links at requested SGMII speeds.
