# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/rep/bond.c

## Purpose
Handles eswitch representor bonding by assigning shared metadata to bonded representor slaves and updating egress ACL forwarding on active-slave changes.

## Important APIs/Data Structures
`struct mlx5e_rep_bond` stores the netdevice notifier and metadata list. `struct mlx5e_rep_bond_metadata` tracks a LAG device, eswitch, match metadata value, slave list, and slave count. `struct mlx5e_rep_bond_slave_entry` records each slave netdev. Public APIs are `mlx5e_rep_bond_enslave()`, `mlx5e_rep_bond_unslave()`, `mlx5e_rep_bond_init()`, and cleanup.

## Control Flow
On representor upper-link events, enslave creates or reuses bond metadata, allocates a slave entry, and programs ingress vport metadata. Unslave clears ingress metadata, unbonds egress ACLs, updates representor bond RX rules, removes the slave entry, and releases metadata when the last slave leaves. On lower-state changes, the active TX-enabled slave becomes the forwarding destination for peer vports, and RX rules are moved to the active representor.

## Dependencies
Depends on netdevice notifier APIs, `net/lag.h`, mlx5 eswitch ACL offload helpers, match metadata allocation, and representor private structures from `en_rep.h`.

## Integration Points
Initialized from representor uplink private setup when egress forward-to-vport ACL support exists. Interacts with `mlx5e_rep_bond_update()` for RX rule updates and eswitch ACL ingress/egress programming.

## Risks
Functions must run under RTNL for netdev topology stability. Metadata allocation failure disables a bond instance. Cleanup unregisters notifier and frees the bond object but assumes metadata/slave lists have already been drained by netdev events.

## Test/Build Signals
Runtime tests should enslave/unslave VF representors, switch active slaves, verify metadata allocation/free logs, and validate forwarding after failover. Build depends on eswitch ACL bonding support.
