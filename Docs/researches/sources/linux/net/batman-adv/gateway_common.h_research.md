# Research: sources/linux/net/batman-adv/gateway_common.h

## Purpose
Defines gateway mode names, bandwidth units, and the shared gateway TVLV lifecycle API.

## Important APIs/data structures
`enum batadv_bandwidth_units` identifies kbit and mbit configuration units. `BATADV_GW_MODE_OFF_NAME`, `BATADV_GW_MODE_CLIENT_NAME`, and `BATADV_GW_MODE_SERVER_NAME` provide user-visible mode names. Declared functions are `batadv_gw_tvlv_container_update()`, `batadv_gw_init()`, and `batadv_gw_free()`.

## Control flow
The header has no runtime control flow, but its functions bracket gateway TVLV usage: initialize handler state, update advertised container whenever local gateway configuration changes, and unregister on teardown.

## Dependencies
Depends on `main.h` for `struct batadv_priv` and gateway-related core definitions. Implementation is in `gateway_common.c`.

## Integration points
Used by mesh initialization/teardown, gateway configuration handlers, and any code needing canonical gateway mode strings or bandwidth-unit identifiers.

## Risks
Mode-name constants must stay consistent with user-facing configuration parsing elsewhere. Unit enum changes can break bandwidth conversion users if not coordinated.

## Test/build signals
Build verifies gateway common implementation and callers share prototypes. Tests should confirm gateway configuration changes lead to correct TVLV registration/unregistration and that mode names match accepted user values.
