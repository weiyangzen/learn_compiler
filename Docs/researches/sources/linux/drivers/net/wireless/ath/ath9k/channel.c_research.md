# Research: sources/linux/drivers/net/wireless/ath/ath9k/channel.c

## Purpose
`channel.c` handles ath9k channel switching, optional multi-channel context scheduling, offchannel scan/remain-on-channel operation, P2P Notice of Absence generation, queue stop/wake for contexts, and P2P power-save timer handling.

## Important APIs/Data Structures
- Always-built APIs include `ath_chanctx_init()` and `ath_chanctx_set_channel()`.
- Under `CONFIG_ATH9K_CHANNEL_CONTEXT`, important APIs include `ath_is_go_chanctx_present()`, `ath_chanctx_check_active()`, `ath_chanctx_event()`, `ath_offchannel_next()`, `ath_roc_complete()`, `ath_scan_complete()`, `ath_chanctx_set_next()`, `ath9k_offchannel_init()`, `ath9k_init_channel_context()`, `ath9k_deinit_channel_context()`, `ath9k_is_chanctx_enabled()`, queue stop/wake helpers, NoA helpers, and P2P init/deinit.
- Core state is in `struct ath_chanctx`, `sc->cur_chan`, `sc->next_chan`, `sc->offchannel`, and `sc->sched`.
- State machines use `enum ath_chanctx_event`, `enum ath_chanctx_state`, and `enum ath_offchannel_state`.

## Control Flow
- `ath_set_channel()` updates survey stats, translates chandef to internal ath9k channel, calls `ath_reset()`, updates old-channel noise, and enables DFS radar or spectral channel-scan filtering.
- Channel-context events react to beacon preparation/sent/received, TSF timers, assignment changes, authorization, and multi-channel enablement.
- Context switching can defer until a beacon, flush queues, send station PS null frames, snapshot TSF, reset hardware if channel definition changed, and then resume offchannel or MCC scheduling.
- Scan and ROC flows move through offchannel states, start probe TX where allowed, arm timers, notify mac80211 completion/ready/expiry, and restore PS.
- P2P NoA generation appends a vendor-specific P2P NoA attribute to beacons when offchannel or periodic absence is scheduled.

## Dependencies
- Depends on `ath9k.h`, mac80211/cfg80211 scan and remain-on-channel APIs, timers/workqueues/completions, ath9k TX, reset, PS, survey, spectral, DFS, and beacon code.
- Uses generic hardware timers through `ath_gen_timer_alloc()` and `ath9k_hw_gen_timer_start/stop()`.

## Integration Points
- `beacon.c` calls NoA and channel-context event helpers around beacon generation.
- `ath_set_channel()` integrates DFS radar filtering and spectral scan trigger behavior after reset.
- Offchannel scan/ROC APIs notify mac80211 via `ieee80211_scan_completed()`, `ieee80211_ready_on_channel()`, and `ieee80211_remain_on_channel_expired()`.
- P2P PS updates interact with station aggregation sleep/wakeup.

## Risks
- TSF arithmetic is 32-bit in several timer paths and must guard wraparound.
- Channel-context locking mixes spin locks, mutex-protected work, timers, and RCU station lookups.
- Missed beacon handling affects NoA schedules and can reduce discoverability or cause bad MCC dwell timing.
- Offchannel deferral while multi-channel is active can leave scan/ROC pending if state transitions regress.

## Test/Build Signals
- Build coverage differs substantially with `CONFIG_ATH9K_CHANNEL_CONTEXT`.
- Runtime signals include successful channel changes, survey/noise updates, DFS/spectral enablement, scan completion, ROC notifications, P2P GO NoA attributes, and debug category `CHAN_CTX`.
