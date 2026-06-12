# Research: sources/linux/net/mac80211/agg-tx.c

## Purpose
`agg-tx.c` implements transmit-side A-MPDU Block Ack session management for mac80211. It starts and stops TX aggregation per station/TID, coordinates the ADDBA handshake with peers, serializes TXQ and pending-SKB transitions, notifies drivers through `ampdu_action`, sends BAR/ADDBA/DELBA management frames, and exposes driver callbacks for asynchronous aggregation setup and teardown completion.

## Important APIs/Data Structures
- `ieee80211_start_tx_ba_session()` starts a TX BA session and queues station aggregation work.
- `__ieee80211_stop_tx_ba_session()` and `ieee80211_stop_tx_ba_session()` request teardown.
- `ieee80211_start_tx_ba_cb_irqsafe()` and `ieee80211_stop_tx_ba_cb_irqsafe()` are exported driver callbacks that queue safe completion work.
- `ieee80211_process_addba_resp()` parses peer ADDBA responses and makes sessions operational or stops declined sessions.
- `ieee80211_send_bar()` sends a Block Ack Request control frame.
- `struct tid_ampdu_tx` stores pending SKBs, timers, dialog token, SSN, timeout, negotiated buffer size, AMSDU support, NDP state, and `HT_AGG_STATE_*` bits.
- The local aggregation queue stop refcount prevents premature hardware queue wakeups while multiple sessions transition.

## Control Flow
Session start validates station capabilities, hardware flags, interface type, TID range, retry throttling, MFP authorization, and existing TID state. It allocates a `tid_ampdu_tx`, initializes pending queue and timers, assigns a dialog token, places the object in the start array, and queues station aggregation work. The work path moves setup forward, stops the TXQ, synchronizes with active TX, asks the driver for `TX_START`, records the starting sequence number, and sends ADDBA immediately or after driver readiness depending on the callback result.

When the driver indicates start readiness and the peer sends a successful ADDBA response, `ieee80211_agg_tx_operational()` notifies the driver with `TX_OPERATIONAL`, splices pending SKBs back to the local queue, sets `HT_AGG_STATE_OPERATIONAL`, and wakes the TXQ in AMPDU mode. Stop flow sets WANT_STOP/STOPPING, stops the TXQ, cancels timers, clears OPERATIONAL, waits for in-flight TX paths unless reconfiguring, calls the driver with the appropriate stop action, and later removes the TID state when the driver stop callback arrives. Declines, ADDBA response timeouts, session inactivity, peer requests, and station destruction all converge on this teardown path.

## Dependencies
- Core 802.11/mac80211 definitions and station state from `<net/mac80211.h>` and `ieee80211_i.h`.
- Driver callback wrappers from `driver-ops.h`.
- WME/TID-to-AC mapping from `wme.h`.
- Timers, RCU, SKB queues, spinlocks, atomic queue-stop counters, and network synchronization.
- Peer management frame processing provides ADDBA responses and DELBA requests.

## Integration Points
- Called by rate-control and TX paths that decide aggregation should start.
- Coordinates with TXQ scheduling through `IEEE80211_TXQ_STOP`, `IEEE80211_TXQ_AMPDU`, and pending queue splicing.
- Shares station aggregation work with RX aggregation state in `sta_info`.
- Calls driver `ampdu_action` for `TX_START`, `TX_OPERATIONAL`, `TX_STOP_CONT`, `TX_STOP_FLUSH`, and related actions.
- Exports driver APIs for BAR sending and aggregation callbacks.

## Risks
- State transitions are highly concurrent across TX path, timers, peer frames, driver callbacks, and station teardown; incorrect bit ordering can strand packets or double-free TID state.
- Queue-stop refcounting must remain balanced or hardware queues can stay stopped or wake too early.
- `synchronize_net()` is required before driver stop notifications so in-flight aggregated TX is drained; removing it can race drivers.
- ADDBA retry throttling protects peers and connection progress; changing thresholds can cause stalls or excessive management traffic.
- Handling of MFP authorization, S1G NDP BlockAck, HE/EHT buffer sizes, and A-MSDU negotiation must stay aligned with peer capabilities.

## Test/Build Signals
- Build signals include exported symbol resolution and compatibility with driver `ampdu_action` definitions.
- Runtime tests should cover accepted and declined ADDBA responses, response timeout, inactivity timeout, local stop, peer stop, station destruction, and BAR transmission.
- Stress tests should run concurrent aggregation setup/teardown on multiple stations/TIDs to catch queue-stop imbalance and pending SKB leaks.
- Driver-offload tests should verify callback ordering for immediate, delayed, and failed `TX_START` paths.
