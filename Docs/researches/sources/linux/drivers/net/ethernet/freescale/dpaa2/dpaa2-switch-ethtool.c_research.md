# Research: sources/linux/drivers/net/ethernet/freescale/dpaa2/dpaa2-switch-ethtool.c

## Purpose

`dpaa2-switch-ethtool.c` implements ethtool support for DPAA2 Ethernet switch ports. It reports switch driver/firmware identity, link settings, DPSW per-port counters, and optional DPMAC MAC/RMON/control statistics for ports that have a MAC endpoint.

## Important APIs and Data Structures

- `const struct ethtool_ops dpaa2_switch_port_ethtool_ops` is the exported operations table for switch port netdevices.
- `dpaa2_switch_ethtool_counters` maps DPSW counter IDs to ethtool stat names for ingress/egress frames, bytes, filters, discards, broadcast/multicast, and no-buffer discards.
- `struct ethsw_port_priv` and `struct ethsw_core` are consumed through `netdev_priv()` and provide MC I/O handles, DPSW handle, port index, MAC lock, and optional MAC object.
- Link callbacks either delegate to phylink for PHY-backed ports or query/program DPSW link state/configuration directly.

## Control Flow

Driver info fills `driver`, DPSW API version as firmware version when available, and parent bus name. Link get/set first checks whether the switch port is MAC/PHY-backed under `mac_lock`. If it is, operations delegate to phylink. Otherwise, get reads `dpsw_if_get_link_state()`, and set temporarily disables a running DPSW interface, applies speed/autoneg/duplex via `dpsw_if_set_link_cfg()`, and re-enables the interface.

Stats output iterates the static DPSW counter table and calls `dpsw_if_get_counter()` for the current port. It then appends DPMAC stats under `mac_lock` when `dpaa2_switch_port_has_mac()` is true. Standardized RMON, control, and MAC stats similarly delegate to `dpaa2_mac_get_*()` helpers when a MAC is attached.

## Dependencies

The file depends on Linux ethtool APIs, local `dpaa2-switch.h`, DPSW MC command helpers reachable through switch state, phylink for PHY-backed ports, and shared DPMAC stat helpers from `dpaa2-mac.c`.

## Integration Points

- The switch port driver assigns `dpaa2_switch_port_ethtool_ops` to port netdevices.
- DPMAC support is shared with the Ethernet driver through `dpaa2_mac_*()` functions.
- Link-setting behavior depends on switch-port helpers `dpaa2_switch_port_is_type_phy()`, `dpaa2_switch_port_has_mac()`, and switch state objects declared outside this file.

## Risks

- Link setting for non-phylink ports requires interface disable/enable; failures during re-enable are reported and can leave a port down.
- Counter names must remain aligned with DPSW counter IDs and firmware behavior.
- MAC stat access depends on runtime endpoint state and must remain protected by `mac_lock`.
- The file exposes no pause-specific ethtool operation for switch ports, unlike the Ethernet driver.

## Test and Build Signals

- Build signals include availability of switch core declarations, DPSW counter APIs, and DPMAC stat helpers.
- Runtime validation should cover `ethtool -i`, `ethtool -S`, link get/set on PHY-backed and non-PHY switch ports, interface disable/re-enable during link configuration, and optional MAC stat appending when DPMAC endpoints are connected.
