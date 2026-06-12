# Research: sources/linux/drivers/net/ethernet/intel/e1000e/hw.h

## Purpose
`hw.h` defines the e1000e hardware abstraction layer. It collects supported PCI device IDs, hardware-family enums, descriptor formats, statistics structures, management command formats, MAC/PHY/NVM operation tables, per-subsystem state structures, and the top-level `struct e1000_hw` used by all chip-specific and generic driver code.

## Important APIs/Data Structures
- Device ID macros enumerate supported 82571-family, 80003ES2LAN, ICH, PCH, and I219-generation devices.
- Enums model MAC type, media type, NVM type/override, PHY type, bus width, flow control mode, master/slave mode, SmartSpeed, and SerDes link state.
- DMA descriptor definitions include extended Rx descriptors, packet-split Rx descriptors, legacy Tx descriptors, context descriptors, and data descriptors.
- `struct e1000_hw_stats`, `struct e1000_phy_stats`, and management command/cookie structures define hardware-collected counters and firmware management interface layouts.
- Operation tables `struct e1000_mac_operations`, `struct e1000_phy_operations`, and `struct e1000_nvm_operations` are the virtual interface between common code and hardware-specific implementations.
- State containers `struct e1000_mac_info`, `struct e1000_phy_info`, `struct e1000_nvm_info`, `struct e1000_bus_info`, `struct e1000_fc_info`, and `struct e1000_hw` hold current hardware configuration and callbacks.

## Control Flow
This header has no executable algorithm, but it defines the driver's control-flow architecture. Probe selects an `e1000_info`, copies its operation tables into `struct e1000_hw`, and subsequent code invokes hardware behavior through function pointers. Link setup, reset, PHY register access, NVM access, LED control, VLAN table programming, and MAC address programming all dispatch through these structures.

## Dependencies
`hw.h` includes `regs.h` and `defines.h`, then later includes `mac.h`, `phy.h`, `nvm.h`, and `manage.h` for operation declarations and helper contracts. At the end it includes hardware-family headers `82571.h`, `80003es2lan.h`, and `ich8lan.h`. It assumes Linux fixed-width and endian types are already available through including contexts such as `e1000.h`.

## Integration Points
`e1000.h` includes `hw.h`, making this the hardware contract visible to `82571.c`, `ethtool.c`, netdev code, PTP code, and generic helper modules. Chip-specific files populate operation tables declared here; common code stores and calls them through `struct e1000_hw`. User-facing paths such as ethtool indirectly expose many fields, including PHY type, media type, flow-control mode, NVM word size, stats, and timestamp capabilities.

## Risks
The operation-table ABI is central: changing function pointer signatures or assumptions requires coordinated edits across all hardware families and helpers. Descriptor layout definitions must match hardware exactly or DMA Tx/Rx will fail. Device ID or enum ordering changes can break board matching and type comparisons. Management and NVM structures are hardware/firmware contracts, so layout mistakes can corrupt communication with firmware or persistent NVM data.

## Test/Build Signals
Compile coverage is broad because most driver files include this header. Runtime signals include successful device matching across supported PCI IDs, correct descriptor DMA operation, link setup across media types, valid statistics reads, successful NVM/PHY operations through function tables, and clean ethtool diagnostics. Hardware-family regressions often show up as null operation calls, wrong media selection, invalid PHY IDs, or DMA descriptor errors.
