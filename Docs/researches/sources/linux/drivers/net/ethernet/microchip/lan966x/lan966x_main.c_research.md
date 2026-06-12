# Research: sources/linux/drivers/net/ethernet/microchip/lan966x/lan966x_main.c

## Purpose
This is the LAN966x switch driver's platform and netdev core. It maps hardware targets, resets and initializes the switch, probes ports, registers netdevs, implements manual CPU extraction/injection datapath, provides IFH pack/unpack helpers, handles netdev operations, and coordinates subsystem init/teardown.

## Important APIs/Data Structures
Key local structures are the OF match table and `lan966x_main_iomap`. Important netdev operations include open/stop, start_xmit, MTU change, RX mode, stats, MAC address set, TC, XDP, and hwtstamp. Exported helpers include `lan966x_netdevice_check`, `lan966x_hw_offload`, IFH setters/getters, and platform module init/exit.

## Control Flow
Probe allocates `struct lan966x`, obtains base MAC, maps IO targets, resets the switch, requests IRQs, discovers port nodes, initializes hardware defaults, stats, ports, MDB/FDB, PTP, FDMA, VCAP, and DCB. Each port allocates a netdev, creates PHYLINK, registers the netdev, installs VLAN defaults, and initializes port/XDP state. TX builds an IFH, requests PTP timestamping when needed, and sends through FDMA or manual injection. Manual RX IRQ extracts IFH and frame words, timestamps, marks bridge offload, and submits SKBs. Remove tears down taprio, VCAP, FDMA, ports, stats, MAC/MDB/FDB/PTP, and debugfs.

## Dependencies
It depends on platform/OF, reset, PHYLINK, PHY/SerDes, switchdev/bridge helpers, VLAN, PTP, FDMA, VCAP, XDP, TC, and generated LAN966x register macros. Many prototypes come from `lan966x_main.h`.

## Integration Points
This file is the central integration point for all LAN966x feature files in the composite driver. It wires ethtool ops, netdev ops, IRQ handlers, port setup, PTP hwtstamp operations, FDMA datapath, switchdev notifier registration, and subsystem init order.

## Risks
Probe has many staged resources; error paths must unwind in the correct order. FDMA and manual datapaths share IFH semantics but have different locking and interrupt behavior. Reset intentionally avoids reinitializing an already enabled core to prevent queue corruption. Hwtstamp setup can program traps before failing netdev timestamp configuration and must roll back.

## Test/Build Signals
Runtime signals include platform probe on `microchip,lan966x-switch`, registered per-port netdevs named by physical port, working PHYLINK link up/down, manual or FDMA packet RX/TX, MTU changes, bridge offload marking, hwtstamp ioctl behavior, and clean module unload without pending work/IRQ use.
