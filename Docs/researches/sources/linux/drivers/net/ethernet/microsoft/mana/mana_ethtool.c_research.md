# Research: sources/linux/drivers/net/ethernet/microsoft/mana/mana_ethtool.c

## Purpose
`mana_ethtool.c` provides the MANA driver's ethtool interface. It exposes driver, hardware, PHY, RX queue, TX queue, RSS, channel, coalescing, ring, and link settings through `const struct ethtool_ops mana_ethtool_ops`.

## Important APIs/data structures
The file defines `struct mana_stats_desc` and three descriptor tables: `mana_eth_stats`, `mana_hc_stats`, and `mana_phy_stats`. These map ethtool statistic names to offsets in `struct mana_ethtool_stats`, `struct mana_ethtool_hc_stats`, and `struct mana_ethtool_phy_stats`.

Main callbacks include `mana_get_sset_count()`, `mana_get_strings()`, `mana_get_ethtool_stats()`, `mana_get_rxfh()`, `mana_set_rxfh()`, `mana_get_channels()`, `mana_set_channels()`, `mana_get_coalesce()`, `mana_set_coalesce()`, `mana_get_ringparam()`, `mana_set_ringparam()`, and `mana_get_link_ksettings()`.

## Control flow
Statistics flow starts with string count and string name generation. `mana_get_ethtool_stats()` returns early when the port is down, refreshes PHY stats through `mana_query_phy_stats()`, copies flat Ethernet/GDMA/PHY counters using descriptor offsets, then walks each Rx and Tx queue with `u64_stats_fetch_begin()` retry loops to export per-queue counters.

RSS get operations report Toeplitz hashing, the current indirection table, and the RSS key. RSS set validates the hash function and table entries, saves the old table/key, updates in-memory state, and calls `mana_config_rss()`. On firmware failure it restores the old state and attempts to reprogram RSS again.

Channel and ring changes pre-allocate RX buffers before destructive reconfiguration. The file calls `mana_detach()`, updates queue count or ring sizes, calls `mana_attach()`, and deallocates temporary pre-allocated buffers. Ring sizes are rounded to powers of two after enforcing minimum pending counts.

Coalescing supports only RX CQE frame counts of `1` or `MANA_RXCOMP_OOB_NUM_PPI`. The requested setting is recorded in `apc->cqe_coalescing_enable`; if the port is up, RSS/vPort steering is reprogrammed to apply the change.

## Dependencies
This file depends on `<net/mana/mana.h>` for MANA context, stats, RSS constants, queue stats, and helper declarations. It depends on ethtool core structures, netlink extack reporting, u64 stats synchronization, and netdev feature/link helpers.

It calls MANA core functions implemented in `mana_en.c`, including `mana_config_rss()`, `mana_detach()`, `mana_attach()`, `mana_pre_alloc_rxbufs()`, `mana_pre_dealloc_rxbufs()`, `mana_query_link_cfg()`, and `mana_query_phy_stats()`.

## Integration points
`mana_ethtool_ops` is assigned to each MANA netdev during port probe. User space reaches these paths through `ethtool -S`, RSS key/indirection operations, channel changes, coalescing changes, ring parameter changes, and link settings queries.

The file is tightly coupled to `mana_en.c` queue lifetime: it assumes RTNL-protected detach/attach can rebuild queues after changing `apc->num_queues`, `apc->tx_queue_size`, or `apc->rx_queue_size`.

## Risks
The stats string count, string emission order, and data fill order must remain exactly aligned. Adding, removing, or reordering counters in one place without the others will produce mislabeled ethtool output.

RSS updates mutate in-memory tables before firmware programming. The rollback path is important because a failed steering command otherwise leaves software and hardware disagreeing about queue selection. Channel and ring reconfiguration is also risky because it relies on successful pre-allocation before detaching the live datapath.

Coalescing is represented as a boolean in driver state but exposed through ethtool frame counts. Future firmware support for other values would need a wider representation and validation changes.

## Test/build signals
Build signals include callback signature compatibility with the current ethtool API, including `kernel_ethtool_coalesce`, `kernel_ethtool_ringparam`, and RSS parameter structures.

Runtime signals include correct `ethtool -S` names and values, RSS get/set with valid and invalid table entries, rollback after injected `mana_config_rss()` failure, channel count changes under traffic, ring size changes to non-power-of-two requested values, coalescing toggles while up and down, and link settings reporting `SPEED_UNKNOWN` when link config is unsupported.
