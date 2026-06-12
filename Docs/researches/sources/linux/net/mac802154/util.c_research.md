# Research: sources/linux/net/mac802154/util.c

## Purpose
`util.c` provides shared mac802154 queue, transmit-completion, inter-frame-spacing, and stop-device utilities.

## Important APIs/Data Structures
- Queue APIs: `ieee802154_hold_queue()`, `ieee802154_release_queue()`, and `ieee802154_disable_queue()`.
- Completion APIs exported to drivers: `ieee802154_xmit_complete()`, `ieee802154_xmit_error()`, and `ieee802154_xmit_hw_error()`.
- Timer callback: `ieee802154_xmit_ifs_timer()`.
- `mac802154_wpan_phy_privid` identifies PHYs owned by mac802154.

## Control Flow
- Holding the queue increments `hold_txs` under `queue_lock`; the transition from zero stops all subinterface queues.
- Releasing decrements `hold_txs`; the transition to zero clears the stopped flag and wakes all queues.
- Successful TX completion records success, optionally starts SIFS/LIFS timer before releasing the queue, consumes the skb, decrements `ongoing_txs`, and wakes sync waiters.
- Error completion records the reason, releases the queue immediately, frees the skb, decrements `ongoing_txs`, and wakes sync waiters.

## Dependencies
- Uses internal state from `ieee802154_i.h`, driver ops, hrtimers, netif queue APIs, atomics, RCU list iteration, and PHY timing fields.
- Called by TX paths and by device shutdown logic.

## Integration Points
- `tx.c` uses queue hold/release/disable and waits on completion state.
- Drivers call exported completion/error helpers after async TX.
- `main.c` installs `ieee802154_xmit_ifs_timer()` during hardware registration.

## Risks
- Queue hold counts must remain balanced across TX, MLME, scan, and error paths.
- IFS handling depends on correct FCS length accounting when hardware omits checksum generation.
- Completion callbacks must be called exactly once per transmitted skb to avoid stuck waiters or refcount errors.

## Test/Build Signals
- Exported symbols validate driver-facing ABI at link time.
- Runtime symptoms of issues include stuck netif queues, sync TX wait hangs, or incorrect inter-frame spacing.
