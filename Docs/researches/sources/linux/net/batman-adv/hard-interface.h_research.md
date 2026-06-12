# Research: sources/linux/net/batman-adv/hard-interface.h

## Purpose
Declares hard-interface states, broadcast suppression results, lifecycle APIs, lookup helpers, and reference helpers for lower interfaces used by batman-adv.

## Important APIs/data structures
`enum batadv_hard_if_state` models not-in-use, removing, inactive, active, and activating states. `enum batadv_hard_if_bcast` describes broadcast decisions: OK, no recipient, duplicate forwarder, or duplicate originator. The header declares lookup, real-netdev resolution, WiFi detection, enable/disable, MTU update, release, broadcast suppression, and the netdevice notifier. Inline helpers are `batadv_hardif_put()` and `batadv_primary_if_get_selected()`.

## Control flow
Callers acquire hard-interface references with lookup or primary selection helpers and release them through `batadv_hardif_put()`. Lifecycle functions move interfaces through the declared state machine. Broadcast callers use `batadv_hardif_no_broadcast()` result codes to decide whether to send or suppress OGMs/broadcasts.

## Dependencies
Depends on core batman-adv types, Linux netdevice/kref/RCU definitions, and the implementation in `hard-interface.c`.

## Integration points
Used by OGM send/receive, fragmentation, gateway, BLA, DAT, mesh setup, and netdevice notifier registration. The primary interface accessor is a common integration point for code needing the local originator address.

## Risks
State enum semantics must remain aligned with enable/disable logic. Inline reference helpers make it easy to leak or prematurely release hard interfaces if callers misunderstand ownership. Broadcast result values are part of behavior visible to OGM forwarding and should remain stable.

## Test/build signals
Build should catch signature drift across users. Tests should assert state transitions, selected-primary reference behavior, and correct broadcast enum responses for known hardif neighbor-list shapes.
