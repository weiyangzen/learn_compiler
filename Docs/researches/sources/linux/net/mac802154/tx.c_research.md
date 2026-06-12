# Research: sources/linux/net/mac802154/tx.c

## Purpose
`tx.c` implements mac802154 transmit paths for normal subinterfaces, monitor interfaces, synchronous fallback workers, MLME-management transmissions, and queue synchronization.

## Important APIs/Data Structures
- Public TX entry points: `ieee802154_monitor_start_xmit()` and `ieee802154_subif_start_xmit()`.
- MLME helpers: `ieee802154_mlme_op_pre()`, `ieee802154_mlme_tx_locked()`, `ieee802154_mlme_tx()`, `ieee802154_mlme_op_post()`, and `ieee802154_mlme_tx_one_locked()`.
- Internal `ieee802154_tx()` appends FCS when needed, holds queues, increments `ongoing_txs`, and calls async driver TX or schedules sync work.

## Control Flow
- Subinterface TX first applies LLSEC encryption, drops with warning on failure, sets `skb_iif`, then calls the hot TX path.
- Monitor TX skips LLSEC and goes straight to hot TX.
- Core TX appends CRC/FCS unless hardware handles it, stops all interface queues, and sends via `drv_xmit_async()` or queues `sync_tx_work` for `drv_xmit_sync()`.
- MLME TX synchronizes with ongoing transmissions, holds queues under RTNL, sends management frames, waits for completion, and releases queues afterward.

## Dependencies
- Uses CRC-CCITT, skb tailroom expansion, driver ops, queue helpers from `util.c`, and `mac802154_llsec_encrypt()`.
- Depends on `local->phy->ongoing_txs`, `sync_txq`, and `tx_result` for synchronization.

## Integration Points
- Netdevice `ndo_start_xmit` style paths call monitor/subinterface start functions.
- Scan, beacon, association, and disassociation code send management frames through the MLME helpers.
- Drivers report completion through exported utility functions in `util.c`.

## Risks
- Queue state spans all subinterfaces for a PHY; missing release on an error path can stall TX.
- Sync fallback stores the skb in `local->tx_skb`, so only one synchronous TX can be active.
- `ieee802154_hot_tx()` warns if called while the core believes queues are stopped.
- Encryption before TX has a TODO noting header/payload visibility mismatch for packet inspection.

## Test/Build Signals
- Runtime signals include TX stats and driver completion results.
- No local tests; driver integration and MLME operations exercise the code.
