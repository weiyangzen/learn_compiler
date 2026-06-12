# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mvm/time-sync.c

## Purpose
`time-sync.c` implements MVM support for firmware-assisted 802.11 timing measurement and FTM timestamp synchronization. It queues matching frames, matches firmware notifications back to the frame by peer/dialog token, converts firmware 10 ns timestamps through PTP adjustment, and reports timestamps to mac80211 RX/TX status paths.

## Important APIs/data structures
- `iwl_mvm_init_time_sync()` initializes the pending frame queue.
- `iwl_mvm_time_sync_msmt_event()` handles RX timing measurement notifications with T2/T3 timestamps.
- `iwl_mvm_time_sync_msmt_confirm_event()` handles TX confirmation notifications with T1/T4 timestamps.
- `iwl_mvm_time_sync_config()` configures the single firmware-supported time-sync peer and protocol bitmap.
- Static helpers include SKB matching by peer/dialog token, queue search/drop, and 64-bit timestamp reconstruction.
- State lives in `mvm->time_sync`, especially `active`, `peer_addr`, and `frame_list`.

## Control flow
- Initialization prepares `frame_list` for pending timing frames.
- The TX/RX path queues candidate timing measurement or FTM SKBs through the inline helper in `time-sync.h`.
- On firmware measurement notification, the code dequeues pending SKBs until it finds a matching peer/dialog token, drops obsolete nonmatches, writes adjusted T2 into `skb_hwtstamps()` and T3 into `IEEE80211_SKB_RXCB(skb)->ack_tx_hwtstamp`, then injects the frame through `ieee80211_rx_napi()`.
- On firmware confirm notification, it finds the matching SKB, writes adjusted T1 into hardware timestamps and T4 into `ieee80211_tx_status.ack_hwtstamp`, then completes TX status through `ieee80211_tx_status_ext()`.
- Configuration validates firmware capability, enforces one active peer unless reconfiguring the same peer, validates protocol bits, sends `WNM_80211V_TIMING_MEASUREMENT_CONFIG_CMD`, updates local active/peer state, and purges queued frames when disabling.

## Dependencies
- Depends on mac80211 SKB helpers for timing measurement/FTM frame identification, RX/TX status structures, and timestamp reporting.
- Depends on firmware capability `IWL_UCODE_TLV_CAPA_TIME_SYNC_BOTH_FTM_TM` and data-path timing measurement command/notification formats.
- Uses `iwl_mvm_ptp_get_adj_time()` to convert firmware time to adjusted PTP nanoseconds.
- Requires `mvm->mutex` for configuration, enforced by `lockdep_assert_held()`.

## Integration points
- Included with `time-sync.h` by TX/RX paths that call `iwl_mvm_time_sync_frame()` to capture relevant frames.
- Firmware notification dispatch calls the measurement and confirmation handlers.
- PTP integration supplies adjusted time used for hwtstamp fields consumed by mac80211/userspace.

## Risks
- Firmware supports only one peer; callers must handle `-ENOBUFS` for a different active peer.
- The pending frame queue is expected to contain at most one useful SKB; nonmatching queued frames are dropped as obsolete.
- Matching relies on dialog token and peer source/destination address. Malformed or unexpected frame types can prevent timestamp delivery.
- Queueing and notification timing must avoid leaking SKBs; unmatched notifications leave no frame to free because the queue search drops obsolete entries.

## Test/build signals
- Build coverage requires timing/FTM mac80211 helpers, firmware notification structs, and PTP helper availability.
- Runtime signals include debug logs for missing pending SKB, reported RX/TX timestamps, configuration rejection, and firmware command failures.
- Functional validation should exercise enable, disable, same-peer reconfiguration, invalid protocol masks, and both RX measurement and TX confirmation paths.
