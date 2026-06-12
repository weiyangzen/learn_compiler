# Research: sources/linux/drivers/net/dsa/rzn1_a5psw.c

## Purpose
This file implements the Renesas RZ/N1 Advanced 5-port Switch DSA driver. It manages memory-mapped switch registers, DSA tag setup, port enable/disable, phylink/PCS integration, bridge offload, STP, FDB and VLAN tables, MDIO bus access, ethtool statistics, clocks, probe/remove/shutdown, and platform driver registration.

## Important APIs/Data Structures
The primary state is `struct a5psw` from `rzn1_a5psw.h`, containing the MMIO base, clocks, MDIO bus, per-user-port PCS handles, DSA switch, lookup-table lock, register RMW lock, bridged port mask, and single bridge device pointer. `struct a5psw_stats` maps statistic register offsets to ethtool names. The DSA surface is `a5psw_switch_ops`; phylink is handled by `a5psw_phylink_mac_ops`.

## Control Flow
Probe allocates `struct a5psw`, maps MMIO, gets PCS handles from `ethernet-ports` children, enables clocks, optionally registers an MDIO bus from the `mdio` child, fills the embedded `dsa_switch`, and registers it. DSA setup validates the CPU port, configures the management port and DSA tag field, clears the lookup table, resets learn count and VLAN resources, resets each port, enables only the CPU port initially, and places user ports in standalone mode. Runtime callbacks handle phylink link-up/down, bridge join/leave and flags, STP state transitions, FDB table operations, VLAN resource updates, and ethtool reads.

## Dependencies
The driver depends on platform devices, MMIO accessors, clocks, OF parsing, OF MDIO, DSA, phylink, Renesas MIIC PCS helpers (`miic_create()`/`miic_destroy()`), bridge flags, ethtool structured stats, and the A5PSW DSA tag protocol. Hardware definitions and private structures come from `rzn1_a5psw.h`.

## Integration Points
The DSA tag protocol is `DSA_TAG_PROTO_RZN1_A5PSW`, configured into the management tag register using `ETH_P_DSA_A5PSW`. Phylink selects a MIIC PCS for user ports and no PCS for the CPU port. The optional MDIO child exposes external PHYs through the switch's MDIO controller. Bridge offload is limited to a single bridge device and is represented by `bridged_ports` plus hardware flooding/learning settings. FDB and VLAN operations map switchdev requests to the lookup table and 32-entry VLAN resource table.

## Risks
FDB entries do not encode VID, so deleting one VID-specific FDB entry can remove another entry for the same MAC on a different VID. Only one bridge device is supported for forwarding offload. VLAN resources are limited to 32 entries and deletion removes only per-port membership/tag state, not necessarily reclaiming the VLAN ID entry. The stats high word is shared/latching, so stat reads must respect the documented order. `a5psw_probe()` does not visibly call `platform_set_drvdata()`, while remove/shutdown fetch driver data, so that path should be checked against surrounding platform conventions.

## Test/Build Signals
Build should resolve DSA tag support, PCS RZN1 MIIC APIs, OF MDIO, and platform driver registration. Runtime signals include successful DSA registration, CPU-port-only startup, user port link-up through phylink and PCS, MDIO reads/writes at a valid clock divisor, bridge join/leave behavior for a single bridge, STP blocking/forwarding changes, FDB add/delete/dump, VLAN add/filter/delete, ethtool stats, and clean remove/shutdown with PCS destruction.
