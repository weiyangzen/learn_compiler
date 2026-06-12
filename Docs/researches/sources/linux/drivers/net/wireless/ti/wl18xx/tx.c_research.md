# Research: sources/linux/drivers/net/wireless/ti/wl18xx/tx.c

## Purpose
Handles wl18xx immediate TX completion processing and maps firmware TX status/rate information into mac80211 TX status reports.

## Important APIs and Data Structures
- `wl18xx_tx_immediate_complete` is the exported completion entry point called from wl18xx ops.
- `wl18xx_tx_complete_packet` completes one host TX descriptor ID from a firmware status byte.
- `wl18xx_get_last_tx_rate` converts wl18xx firmware rate indices into `struct ieee80211_tx_rate` fields, including legacy, MCS, short GI, and 40 MHz flags.
- Uses `struct wl18xx_fw_status_priv` ring fields `fw_release_idx` and `released_tx_desc`.

## Control Flow
On immediate completion, the code compares the last processed release index in `struct wl18xx_priv` with firmware's current release index. If changed, it updates per-link last rate from firmware counters, validates the release index, iterates the ring from old to new index, completes each released descriptor, increments `wl->tx_results_count`, and stores the new index.

Completing a packet validates the descriptor ID, ignores dummy packets after freeing the TX ID, sets ACK status on success unless no-ACK was requested, fills the first TX rate, pulls the private TX descriptor and optional TKIP extra space, queues the skb to `deferred_tx_queue`, schedules `netstack_work`, and frees the TX ID.

## Dependencies
- Depends on wlcore TX ID management, dummy packet detection, deferred netstack work, TX descriptor layout, and link state.
- Uses mac80211 skb control blocks, rate flags, key cipher data, and channel width state from `struct wl12xx_vif`.

## Integration Points
`main.c` wires this through `wl18xx_tx_immediate_completion` in `wl18xx_ops`. Firmware status conversion in `main.c` must set `fw_status->priv` to a valid `wl18xx_fw_status_priv` for this file to work.

## Risks
- Release ring index or descriptor ID corruption can lose completions; invalid values log warnings/errors and skip processing.
- Rate conversion assumes firmware rate index constants align with wlcore rate definitions.
- TKIP header-space restoration must match TX path header insertion.
- Completion queues work to return status asynchronously; ordering depends on wlcore workqueue behavior.

## Test/Build Signals
- Build validates rate constants, descriptor fields, and wlcore helper references.
- Runtime signals include TX completion counters, mac80211 ACK status accuracy, retry count changes, and absence of illegal descriptor ID warnings.
