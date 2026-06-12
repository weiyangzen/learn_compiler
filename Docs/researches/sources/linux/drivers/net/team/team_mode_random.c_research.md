# Research: sources/linux/drivers/net/team/team_mode_random.c

## Purpose
`team_mode_random.c` implements the team random transmit mode. For each packet it chooses a random enabled TX port index, resolves it to a port, falls forward to the first TX-capable port if needed, and transmits the skb through that port.

## Important APIs/data structures
The main function is `rnd_transmit()`. The mode is described by `rnd_mode_ops` and `rnd_mode`, with `.kind = "random"` and `.lag_tx_type = NETDEV_LAG_TX_TYPE_RANDOM`.

It uses `get_random_u32_below()`, `READ_ONCE(team->tx_en_port_count)`, `team_get_port_by_tx_index_rcu()`, `team_get_first_port_txable_rcu()`, and `team_dev_queue_xmit()`.

## Control flow
Module init registers the mode. On transmit, `rnd_transmit()` chooses a random index below the current TX-enabled port count, resolves the indexed port under RCU, then asks the core for the first TX-capable port at or after that candidate. If a port is found, the skb is queued to it; if not, the skb is freed and transmit reports failure.

Port enter and address-change handling use generic team mode operations that set ports to the team's device address.

## Dependencies
This mode depends on the team core's TX-enabled port indexing, RCU port lookup helpers, random number generation, skb freeing, netdevice transmit helper, module registration, and LAG type definitions.

## Integration points
The module integrates through `team_mode_register()` with kind `random` and `MODULE_ALIAS_TEAM_MODE("random")`. Userspace can select the mode through the team generic netlink `mode` option once the module is available.

## Risks
If `team->tx_en_port_count` is zero, random selection depends on `get_random_u32_below()` being called with a valid nonzero bound. The core must ensure the transmit path is not invoked with zero TX-enabled ports or this mode must handle it defensively.

The selected port can become unavailable between count sampling and lookup, so the fallback to first TX-capable port is essential. Distribution is best-effort and can be biased by concurrent port changes or fallback behavior.

## Test/build signals
Build signals include compilation of `team_mode_random` and helper symbol resolution. Runtime tests should exercise traffic distribution across several TX-enabled ports, behavior with ports disabled or removed, all-ports-disabled handling, MAC propagation on port entry, and mode autoload through the `random` alias.
