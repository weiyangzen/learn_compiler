# Research: sources/linux/include/linux/phy_port.h

## Purpose
`phy_port.h` defines a generic representation of physical PHY ports, covering MDI media-facing ports and MII/SerDes ports that connect PHYs to MACs or other components.

## Important APIs/Data Structures
- `enum phy_port_parent` currently identifies a PHY-backed port with `PHY_PORT_PHY`.
- `struct phy_port_ops` provides callbacks for out-of-band link up/down notifications and MII port configuration.
- `struct phy_port` stores list membership, parent identity, callback ops, pair count, medium bitmask, supported link modes, supported PHY interfaces, description/active flags, and MII/SFP classification.
- APIs include `phy_port_alloc()`, `phy_port_destroy()`, `phy_of_parse_port()`, `phy_port_update_supported()`, `phy_port_restrict_mediums()`, and `phy_port_get_type()`.
- Inline helpers include `port_phydev()`, `phy_port_is_copper()`, and `phy_port_is_fiber()`.

## Control Flow
PHY drivers allocate or parse port descriptions, attach them to `phy_device` port lists, and use ops callbacks to react to physical link or SerDes configuration changes. Supported link modes and media can be updated or restricted based on firmware and hardware constraints.

## Dependencies
The header depends on ethtool link mode and medium definitions, basic types, and `linux/phy.h` for `phy_interface_t` and PHY device linkage.

## Integration Points
It integrates PHY drivers with device tree port descriptions, ethtool medium reporting, SFP cages, and the `phy_driver` callbacks that attach MII and MDI ports.

## Risks
The port structure contains mutually meaningful fields depending on whether the port is MII or MDI. Incorrect medium/interface flags can expose unsupported link modes or configure an invalid SerDes interface. Firmware descriptions can supersede strapping, so drivers must merge data carefully.

## Test/Build Signals
Build signals include PHY drivers implementing port callbacks. Runtime signals include correct ethtool medium/type reporting, SFP port identification, and successful MII configuration during link setup.
