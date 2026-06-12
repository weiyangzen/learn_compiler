# Research: sources/linux/drivers/net/ethernet/qualcomm/rmnet/rmnet_vnd.c

## Purpose

This file implements rmnet virtual network device behavior: raw-IP netdevice setup, transmit handoff to rmnet egress, per-CPU statistics, MTU validation, link creation/deletion, flow control, ethtool stats, and ethtool TX aggregation settings.

## Important APIs/Data Structures

- `rmnet_vnd_setup()` initializes a virtual rmnet netdevice as `ARPHRD_RAWIP` with no L2 header.
- `rmnet_vnd_newlink()` registers a new virtual rmnet link for a mux ID and binds it to a real device endpoint.
- `rmnet_vnd_dellink()` removes endpoint association for a mux ID.
- `rmnet_vnd_rx_fixup()`, `rmnet_vnd_tx_fixup_len()`, and `rmnet_vnd_tx_fixup()` update per-CPU packet and byte counters.
- `rmnet_vnd_do_flow_control()` maps MAP flow-control commands to `netif_stop_queue()` and `netif_wake_queue()`.
- `rmnet_vnd_validate_real_dev_mtu()` and `rmnet_vnd_update_dev_mtu()` enforce virtual MTUs against real-device MTU minus MAP headroom.

## Control Flow

- Virtual-device transmit enters `rmnet_vnd_start_xmit()`, which calls `rmnet_egress_handler()` when a real device is attached or drops the skb otherwise.
- Netdevice initialization allocates per-CPU stats and initializes GRO cells; uninit tears both down.
- Link creation checks that the mux ID is unused, enables checksum/scatter-gather features, stores the real device, validates MTU, registers the netdevice, and updates endpoint and port accounting.
- Stats reads iterate all possible CPUs with `u64_stats_fetch_begin/retry` and publish totals through `ndo_get_stats64`.
- Ettool coalescing get/set maps kernel coalescing fields to `port->egress_agg_params` and calls `rmnet_map_update_ul_agg_config()`.

## Dependencies

- Depends on rmnet configuration objects, link ops, endpoint hash tables, and bridge callbacks from `rmnet_config.h`.
- Calls data-path functions declared in `rmnet_handlers.h` and aggregation helpers declared in `rmnet_map.h`.
- Uses kernel netdevice, ethtool, raw-IP, GRO cells, per-CPU stats, and queue-control APIs.

## Integration Points

- The rtnetlink rmnet creation path uses `rmnet_vnd_setup()` and `rmnet_vnd_newlink()` to instantiate virtual interfaces.
- The data path calls RX/TX fixup helpers to maintain virtual-device counters.
- MAP command handling calls `rmnet_vnd_do_flow_control()` for modem-driven queue state.
- Ethtool exposes checksum stats and TX aggregation configuration to userspace.
- MTU update helpers are called when real-device MTU or rmnet data-format headroom changes.

## Risks

- `rmnet_vnd_change_mtu()` assumes `priv->real_dev` has an rmnet port and rejects MTUs larger than real MTU minus headroom.
- Link creation partially mutates `priv->real_dev` before registration; error paths must leave endpoint state untouched unless registration succeeds.
- Per-CPU stats require correct `u64_stats` synchronization on 32-bit systems.
- Flow control stops or wakes the whole virtual netdevice queue for a mux ID; command storms can affect visible TX behavior.
- Ettool aggregation bounds are enforced here, so bypassing this API could leave invalid aggregation parameters in `rmnet_port`.

## Test/Build Signals

- Build signal: the file must compile with netdevice ops, ethtool ops, rmnet link ops, and aggregation helpers available.
- Runtime link signal: creating a muxed rmnet device should register a raw-IP netdevice with checksum and SG features.
- Data-path signal: RX/TX counters should increase through `ip -s link` or equivalent stats queries.
- Ettool signal: `get_coalesce` and `set_coalesce` should round-trip TX aggregation bytes, frames, and time within accepted bounds.
- MTU signal: real-device MTU reductions should either validate all virtual devices or force oversized virtual MTUs down.
