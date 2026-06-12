# Research: sources/linux/drivers/net/ethernet/wangxun/ngbe/ngbe_ethtool.c

## Purpose
`ngbe_ethtool.c` installs ethtool operations for the ngbe PF driver and provides the ngbe-specific ring resize operation.

## important APIs/data structures
The exported local API is `ngbe_set_ethtool_ops()`. `ngbe_ethtool_ops` delegates most operations to shared libwx ethtool helpers and overrides `.set_ringparam` with `ngbe_set_ringparam()`. Ring resizing uses `struct wx`, `struct wx_ring`, `struct ethtool_ringparam`, and `struct kernel_ethtool_ringparam`.

## control flow
`ngbe_set_ringparam()` clamps and aligns requested Tx/Rx descriptor counts, returns early if unchanged, then takes `reset_lock` and sets `WX_STATE_RESETTING`. If the interface is down it updates ring counts in place. If running, it allocates temporary ring storage, calls `ngbe_down()`, updates rings through `wx_set_ring()`, frees temporary storage, reconfigures hardware with `wx_configure()`, and calls `ngbe_up()`.

## Dependencies
This file depends on shared libwx ethtool, type, lib, and hardware helpers plus `ngbe_type.h` and `ngbe_ethtool.h`. It calls ngbe lifecycle functions declared in `ngbe_type.h`.

## integration points
`ngbe_main.c` calls `ngbe_set_ethtool_ops()` during probe. User space reaches this file through ethtool ring, coalesce, statistics, RSS, pause, timestamp, and link settings operations.

## Risks
Ring resize performs a live down/up cycle and must maintain reset state correctly. Error handling after `kvmalloc_objs()` failure leaves previous settings intact. Most operations are delegated, so compatibility depends on shared libwx ethtool semantics.

## test/build signals
Build signal is inclusion in `ngbe-objs`. Runtime signals include `ethtool -g/-G`, stats reads, RSS queries, coalesce changes, and successful traffic after resizing rings while the interface is up and down.
