# Research: sources/linux/net/batman-adv/gateway_common.c

## Purpose
Provides gateway TVLV registration, advertisement, and receive handling shared by gateway server/client modes.

## Important APIs/data structures
Exports `batadv_gw_tvlv_container_update()`, `batadv_gw_init()`, and `batadv_gw_free()`. It uses `struct batadv_tvlv_gateway_data` with network-order down/up bandwidth fields, `bat_priv->gw.mode`, `bandwidth_down`, `bandwidth_up`, and routing algorithm gateway selection-class initialization.

## Control flow
When gateway settings change, `batadv_gw_tvlv_container_update()` unregisters the gateway TVLV in off/client mode and registers bandwidth data in server mode. `batadv_gw_init()` initializes selection class through the routing algorithm if available, otherwise defaults to 1, then registers the OGM TVLV handler. The handler treats missing/invalid gateway data as zero bandwidth, updates the gateway node list, and triggers election checks for usable gateways in client mode. Free unregisters the TVLV container and handler.

## Dependencies
Uses gateway client update/election helpers, TVLV container and handler registration APIs, atomic gateway configuration fields, byte-order helpers, and packet/uapi constants.

## Integration points
TVLV processing from OGM receive calls the registered handler. Sysfs/netlink or configuration changes should call the container update function. Gateway client state in `gateway_client.c` consumes the parsed bandwidth data.

## Risks
Gateway bandwidth zero is overloaded as removal/invalid data, so malformed TVLVs remove or disable gateways. Mode transitions must call update/free in the correct order to avoid stale advertisements. Election restart only happens for nonzero bandwidth while in client mode.

## Test/build signals
Build requires TVLV and gateway client symbols. Runtime signals include gateway node list changes after received TVLVs and local OGM advertisements containing or omitting the gateway container. Tests should cover mode off/client/server transitions, malformed or short TVLV values, zero bandwidth, and client election triggers.
