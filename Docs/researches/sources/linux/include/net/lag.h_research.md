# Research: sources/linux/include/net/lag.h

## Purpose
This header provides a small common helper for link aggregation transmit eligibility. It abstracts the difference between team ports and bonding slaves when checking whether a port can transmit.

## Important APIs and Data Structures
The sole API is `net_lag_port_dev_txable(const struct net_device *port_dev)`. It calls `team_port_dev_txable()` when the device is a team port and otherwise calls `bond_is_active_slave_dev()`.

## Control Flow
Callers pass a lower/port netdevice. The helper first tests `netif_is_team_port()`. Team devices use the team driver's txable predicate; all other callers are treated as potential bonding slaves and checked for active-slave status.

## Dependencies
The header depends on netdevice helpers, team driver helpers from `linux/if_team.h`, and bonding helpers from `net/bonding.h`.

## Integration Points
Network drivers or upper-layer code that need a generic LAG-port transmitability test include this header instead of branching on team versus bonding themselves.

## Risks
The fallback assumes non-team LAG usage maps to bonding. Passing an unrelated netdevice will return the bonding active-slave result, which should be false but depends on bonding helper correctness. The helper reports transmit eligibility, not full carrier, policy, or hashing state.

## Test and Build Signals
Signals include builds with bonding and team support, active/inactive bond slave checks, team port txability changes, and callers verifying that non-LAG devices are not treated as transmitable ports.
