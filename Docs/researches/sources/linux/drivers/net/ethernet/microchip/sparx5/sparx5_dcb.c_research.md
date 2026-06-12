# Research: sources/linux/drivers/net/ethernet/microchip/sparx5/sparx5_dcb.c

## Purpose
This file implements Sparx5 Data Center Bridging netlink operations. It validates DCB app entries, tracks per-port trust order for DSCP and PCP, synchronizes DCB app/rewrite mappings into Sparx5 QoS configuration, and registers `dcbnl_rtnl_ops` on each port netdev.

## Important APIs/Data Structures
- `enum sparx5_dcb_apptrust_values` and `sparx5_dcb_apptrust_policies[]` define supported trust configurations: empty, DSCP, PCP, and DSCP+PCP.
- `sparx5_port_apptrust[]` stores the active trust policy per port number.
- `sparx5_dcbnl_ops` provides `ieee_setapp`, `ieee_delapp`, apptrust get/set, and rewrite get/set hooks.
- `sparx5_dcb_app_update()` builds `struct sparx5_port_qos` from kernel DCB state and applies it with `sparx5_port_qos_set()`.

## Control Flow
Set/delete operations validate selectors, protocol ranges, and priorities. DSCP app and rewrite changes are replicated to every active port because DSCP mapping is global. After any app, apptrust, or rewrite change, `sparx5_dcb_app_update()` rereads default priority, DSCP map, PCP map, PCP rewrite map, and DSCP rewrite map from DCB core state, enables QoS/DP classification according to the active trust policy, enables rewrites only when mappings exist, and applies the resulting port QoS.

Initialization iterates all ports, installs `sparx5_dcbnl_ops`, sets default trust to DSCP+PCP, and enables DSCP rewrite mode for all DSCP values.

## Dependencies
- Kernel DCB netlink API from `<net/dcbnl.h>`.
- Sparx5 port/QoS definitions from `sparx5_port.h`.
- Common constants such as `SPX5_PORTS`, `SPX5_PRIOS`, `SPARX5_PORT_QOS_DSCP_COUNT`, and `SPARX5_PORT_QOS_PCP_DEI_COUNT`.
- QoS helper functions `sparx5_port_qos_set()` and `sparx5_port_qos_dscp_rewr_mode_set()`.

## Integration Points
- Userspace DCB tools configure the driver through netlink and the `dcbnl_rtnl_ops` table.
- Kernel DCB app tables are the source of truth; this file mirrors them into hardware QoS state.
- DSCP mappings are replicated across all active netdevs to match hardware-global behavior.

## Risks
- `sparx5_port_apptrust[]` is global static state keyed by port number, so multiple devices or unusual lifetimes need careful consideration.
- DSCP replication can partially update ports if an intermediate `setdel` call fails.
- Rewrite maps use `fls()`/`fls64()` and select one protocol from a mask; multiple-bit masks collapse to the highest set value.
- Apptrust validation is order-sensitive and only accepts listed policies.

## Test/Build Signals
- Build requires `CONFIG_SPARX5_DCB=y` and kernel `CONFIG_DCB`.
- Runtime tests should use DCB netlink tools to set DSCP, PCP, default priority, apptrust order, and rewrite maps.
- Verify hardware QoS classification and rewrite behavior with traffic carrying DSCP and VLAN PCP/DEI values.
- Test deletion paths and failure behavior with multiple active ports.
