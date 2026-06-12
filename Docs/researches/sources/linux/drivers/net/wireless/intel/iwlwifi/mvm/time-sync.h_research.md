# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mvm/time-sync.h

## Purpose
`time-sync.h` declares the MVM time-sync interface and provides the inline frame-capture helper used by packet paths. It connects timing measurement/FTM frames to the notification handling implemented in `time-sync.c`.

## Important APIs/data structures
- Declares `iwl_mvm_init_time_sync()`, `iwl_mvm_time_sync_msmt_event()`, `iwl_mvm_time_sync_msmt_confirm_event()`, and `iwl_mvm_time_sync_config()`.
- Inline `iwl_mvm_time_sync_frame()` checks a frame against the configured peer address and supported timing frame types, queues matching SKBs on `mvm->time_sync.frame_list`, and returns whether the frame was consumed.
- Uses `struct iwl_time_sync_data` through the MVM state and `struct sk_buff` for queued frames.

## Control flow
- Callers pass an SKB and peer address into `iwl_mvm_time_sync_frame()`.
- If the address equals `mvm->time_sync.peer_addr` and the SKB is a timing measurement or FTM frame, the SKB is appended to the pending queue and ownership transfers to time-sync notification handling.
- Nonmatching frames return false so the normal TX/RX path can continue handling them.

## Dependencies
- Includes `mvm.h` and `<linux/ieee80211.h>`.
- Depends on `ether_addr_equal()`, `ieee80211_is_timing_measurement()`, `ieee80211_is_ftm()`, and SKB queue primitives.
- Depends on `time-sync.c` notification handlers to eventually consume queued frames.

## Integration points
- Packet paths use the inline helper to intercept frames before firmware timestamp notifications arrive.
- Firmware notification dispatch uses the declared handlers to match queued frames and report timestamps.
- Configuration callers use `iwl_mvm_time_sync_config()` to enable or disable peer/protocol tracking.

## Risks
- The inline helper queues SKBs without checking `active`; it relies on peer address matching and configuration discipline.
- Once queued, the SKB must not be processed by the normal caller path. Callers must honor the boolean return value.
- The helper does not bound queue length; implementation comments in `time-sync.c` expect only one useful pending SKB and drop obsolete entries on notification.

## Test/build signals
- Build coverage comes from users of the inline helper and the implementation file.
- Runtime validation requires paired frame capture and firmware notification delivery for timing measurement and FTM traffic.
