# Research: sources/linux/drivers/net/ethernet/microchip/lan966x/lan966x_main.h

## Purpose
This header is the LAN966x driver's shared internal contract. It defines constants, core data structures, subsystem prototypes, and register access helpers used across the switch driver.

## Important APIs/Data Structures
Important constants cover port counts, CPU port, PGID ranges, IFH rewrite operations, PHC counts, queue counts, VCAP chain IDs, FDMA sizing, QoS map sizes, and buffer sizing. Core structures include `struct lan966x`, `struct lan966x_port`, `struct lan966x_rx`, `struct lan966x_tx`, `struct lan966x_tx_dcb_buf`, `struct lan966x_phc`, `struct lan966x_port_config`, `struct lan966x_port_tc`, and QoS mapping structs. Inline helpers `lan_addr`, `lan_rd`, `lan_wr`, and `lan_rmw` centralize MMIO access.

## Control Flow
The header itself has no runtime flow, but it defines how subsystems interact: main/probe initializes `struct lan966x`; port setup fills `struct lan966x_port`; FDMA uses RX/TX structs; PTP uses PHC state; FDB/MDB/MAC use list heads and locks; TC actions store per-port IDs/stats; optional DCB becomes a no-op when disabled.

## Dependencies
It includes Linux networking, PHYLINK, PTP, page-pool, packet classifier/scheduler, switchdev, XDP, FDMA, VCAP, generated register definitions, and IFH constants.

## Integration Points
Every LAN966x source file in this work item includes this header. It exposes prototypes for ethtool, phylink, MAC, VLAN, FDB, MDB, PTP, FDMA, LAG, TC, policing, mirroring, XDP, VCAP, flower, goto, and DCB integration.

## Risks
Because this is the shared contract, changes can affect many subsystems. Register helper arguments rely on generated macro expansion and are easy to misuse. Locking expectations are documented mostly through field comments and local call patterns, so cross-file changes need careful review.

## Test/Build Signals
Build validation is broad: all LAN966x composite objects must compile against these declarations. Runtime signals come indirectly from successful probe, datapath, switchdev, PTP, FDMA, TC, XDP, and stats operation.
