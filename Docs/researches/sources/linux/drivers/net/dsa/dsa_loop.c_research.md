# Research: sources/linux/drivers/net/dsa/dsa_loop.c

## Purpose
`dsa_loop.c` is a synthetic DSA loopback/mock switch driver. It creates a fixed-MDIO-backed switch device, registers a DSA switch with no tagging protocol, and implements simple DSA operations for exercising DSA core paths such as PHY access, bridge/VLAN callbacks, devlink resources, ethtool counters, MTU changes, and phylink capability reporting without real switch hardware.

## Important APIs and data structures
- `struct dsa_loop_vlan` stores in-memory VLAN member and untagged bitmaps.
- `struct dsa_loop_port` stores per-port MIB counters, PVID, and MTU.
- `struct dsa_loop_priv` stores the MDIO bus, VLAN table, optional conduit netdev, and per-port state.
- `struct dsa_loop_pdata` wraps legacy `dsa_chip_data` plus mock switch metadata.
- `dsa_loop_driver` is the DSA operations table.
- `dsa_loop_drv` is the MDIO driver; module init creates the synthetic MDIO device and fixed PHYs.

## Control flow
Module init first creates an MDIO device at address 31 on the `fixed-0` bus and attaches static platform data, then registers several fixed PHY devices, and finally registers the MDIO driver. Probe allocates the DSA switch and private state, resolves the configured conduit netdev name (`eth0`), wires the CPU port device into platform data, stores the MDIO bus, and calls `dsa_register_switch()`.

DSA setup copies the static MIB counter names into each port and registers a devlink `VTU` resource whose occupancy callback counts VLANs with nonzero membership. PHY reads/writes proxy to `mdiobus_*_nested()` and update success/error MIB counters. VLAN add/delete modify the in-memory VLAN table and PVID after intentionally doing a sleeping MDIO read to help lockdep exercise call contexts. Remove/unload unregisters the switch, releases the netdev, removes the MDIO device, and unregisters fixed PHYs.

## Dependencies
The file depends on DSA, fixed PHY, MDIO, ethtool, bridge/VLAN switchdev objects, netdevice lookup, module init/exit, and devlink resource helpers exposed through DSA.

## Integration points
- The MDIO bus is expected to be `fixed-0`.
- The mock conduit netdev is hard-coded as `eth0` in local platform data.
- The DSA core consumes `dsa_loop_driver`.
- Devlink resource occupancy is provided through `dsa_devlink_resource_occ_get_register()`.
- Fixed PHY devices model the user ports.

## Risks
- The hard-coded `eth0` conduit makes probe environment-sensitive and can defer forever if that device does not exist.
- Fixed PHY registration return values are not checked before later unregister paths beyond `IS_ERR()`.
- `dsa_loop_port_vlan_del()` indexes `ps->vlans[vlan->vid]` without the explicit range check used by add.
- The mock driver reports `DSA_TAG_PROTO_NONE`; it is useful for DSA control-plane testing but not a full dataplane tag simulation.
- Global `phydevs[]` and `switch_mdiodev` make this a singleton module.

## Test/build signals
Build requires DSA, fixed PHY, MDIO, ethtool, bridge, VLAN, and module support. Runtime signals include module load creating the synthetic MDIO switch, successful DSA registration, ethtool counters changing on PHY reads/writes, devlink `VTU` occupancy changing after VLAN operations, MTU setting via DSA callbacks, and clean module unload without leaked fixed PHYs or MDIO devices.
