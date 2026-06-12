# Research: sources/linux/drivers/net/ethernet/microchip/lan966x/lan966x_dcb.c

## Purpose
This file implements optional Data Center Bridging support for LAN966x, translating DCB APP and rewrite configuration into per-port QoS classification and rewrite maps.

## Important APIs/Data Structures
`lan966x_dcbnl_ops` provides DCBNL callbacks for IEEE app set/delete, apptrust get/set, and rewrite set/delete. `lan966x_dcb_apptrust_policies` defines supported trust orders: empty, DSCP, PCP, and DSCP+PCP. `lan966x_port_apptrust` stores the current policy per physical port. `struct lan966x_port_qos` is populated from DCB APP/REWR tables and passed to port QoS programming.

## Control Flow
Set/delete app operations validate selector, protocol, and priority, replicate DSCP mappings to all LAN966x ports because DSCP mapping is global, update the kernel DCB app table, then recompute hardware QoS state. Apptrust changes validate the exact selector order and trigger the same update. Rewrite operations replace existing mappings before installing new ones. `lan966x_dcb_init` attaches DCBNL ops to each port, sets default DSCP+PCP trust, and enables DSCP rewrite mode for all DSCP values.

## Dependencies
It depends on DCB core helpers, DCB selector constants, LAN966x QoS structures/prototypes in `lan966x_main.h`, and port-level helpers `lan966x_port_qos_set` and `lan966x_port_qos_dscp_rewr_mode_set`.

## Integration Points
The file is compiled only when `CONFIG_LAN966X_DCB` is enabled. It integrates with netdev DCBNL operations and the LAN966x port QoS hardware configuration path.

## Risks
DSCP configuration is replicated globally, so partial failures across ports can leave asymmetric DCB tables. Apptrust order must match one of the hard-coded policies exactly. Priority zero is ambiguous in `dcb_getapp` because zero also represents "no mapping" in some paths.

## Test/Build Signals
Build requires `CONFIG_LAN966X_DCB` and DCB headers. Runtime signals include `dcb app` and rewrite commands changing hardware QoS maps, invalid selectors being rejected, and DCBNL ops being present on registered LAN966x netdevs.
