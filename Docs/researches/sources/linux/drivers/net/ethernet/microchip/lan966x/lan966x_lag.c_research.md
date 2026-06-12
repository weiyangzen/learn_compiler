# Research: sources/linux/drivers/net/ethernet/microchip/lan966x/lan966x_lag.c

## Purpose
This file implements LAN966x link aggregation offload support, including LAG membership tracking, aggregation PGID programming, hash configuration, bridge offload handoff, and learned MAC migration across LAG members.

## Important APIs/Data Structures
It uses `port->bond`, `port->lag_tx_active`, and `port->hash_type` in `struct lan966x_port`. Exported functions handle port join/leave, netdev upper prechange/changeupper notifications, lower-state changes, first-port detection, and bond mask computation.

## Control Flow
Joining sets `port->bond`, recomputes port IDs and aggregation PGIDs, offloads the bridge port, applies STP state, and may migrate learned MAC entries from the old first member to the new first member. Leaving reverses membership and either migrates MAC entries to the next first port or removes them. Lower-state changes update active TX membership and rebuild aggregation PGIDs. Prechange validates hash mode and programs analyzer aggregation configuration.

## Dependencies
It depends on bridge helpers, netdev LAG notifier data, switchdev bridge offload, MAC LAG migration helpers, port STP/fwd-mask helpers, and ANA PGID/aggregation registers.

## Integration Points
Netdev notifier and switchdev code call these helpers when LAN966x ports join or leave bonds and bridges. FDB code uses `lan966x_lag_first_port` to avoid duplicate LAG programming.

## Risks
All offloaded LAGs are constrained to the same hash type. Only hash TX type is supported. Aggregation PGID programming must handle no active members without division by zero. First-port changes require MAC migration to keep hardware FDB entries consistent.

## Test/Build Signals
Runtime validation includes bond creation with supported hash policies, bridge over bond offload, link member active/inactive changes affecting distribution, FDB entries following first-port migration, and extack rejection of unsupported TX/hash modes.
