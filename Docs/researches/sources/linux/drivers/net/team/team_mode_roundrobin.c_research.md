# Research: sources/linux/drivers/net/team/team_mode_roundrobin.c

## Purpose
`team_mode_roundrobin.c` implements the team round-robin transmit mode. It keeps a packet counter in mode-private state and selects the next TX-enabled port for each outgoing skb.

## Important APIs/data structures
The private state is `struct rr_priv`, containing `sent_packets`. The main function is `rr_transmit()`. The mode is described by `rr_mode_ops` and `rr_mode`, with `.kind = "roundrobin"`, `.priv_size = sizeof(struct rr_priv)`, and `.lag_tx_type = NETDEV_LAG_TX_TYPE_ROUNDROBIN`.

It uses `team_num_to_port_index()`, `team_get_port_by_tx_index_rcu()`, `team_get_first_port_txable_rcu()`, `team_dev_queue_xmit()`, and generic core callbacks for port entry and MAC address changes.

## Control flow
Module init registers the mode. Each transmit increments `sent_packets`, maps the counter to a team port index, resolves that index under RCU, falls forward to the first TX-capable port if the chosen one is unavailable, and queues the skb. If no usable port exists, it frees the skb and reports failure.

Port lifecycle address handling is delegated to team core helpers so added ports use the team device address.

## Dependencies
This mode depends on team core TX port indexing, RCU lookup helpers, skb transmit/free helpers, netdevice LAG type constants, and module registration.

## Integration points
The module registers with the core as kind `roundrobin` and advertises `MODULE_ALIAS_TEAM_MODE("roundrobin")` for autoload. Userspace selects it through the team `mode` option.

## Risks
The packet counter is an unsigned integer and can wrap, which is acceptable only if `team_num_to_port_index()` handles arbitrary values. Concurrent transmit can race on `sent_packets`; the mode trades exact ordering for low overhead.

As with other simple modes, the transmit path depends on the core maintaining valid TX-enabled port indexes. No available TX port causes drops, so port disable/remove behavior should be tested under traffic.

## Test/build signals
Build signals are successful compilation of `team_mode_roundrobin` and exported helper resolution. Runtime tests should verify port rotation across multiple ports, fallback when a selected port becomes disabled, behavior with no TX-capable ports, counter wrap tolerance, MAC propagation on port entry, and autoload by the `roundrobin` mode alias.
