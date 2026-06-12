# Research: sources/linux/drivers/net/wireless/ath/ath9k/beacon.c

## Purpose
`beacon.c` owns ath9k soft-MAC beacon transmission for AP, mesh, IBSS, and station modes. It allocates per-VIF beacon slots, generates mac80211 beacon SKBs, maps them for DMA, programs beacon descriptors, handles SWBA tasklet transmission, manages beacon-miss recovery, and caches beacon timer parameters from `struct ieee80211_bss_conf`.

## Important APIs/Data Structures
- Public entry points include `ath9k_beacon_assign_slot()`, `ath9k_beacon_remove_slot()`, `ath9k_beacon_ensure_primary_slot()`, `ath9k_beacon_tasklet()`, `ath9k_csa_is_finished()`, `ath9k_csa_update()`, `ath9k_beacon_config()`, and `ath9k_set_beacon()`.
- `struct ath_softc::beacon` stores the beacon queue, CAB queue, free beacon buffers, VIF slots, miss counters, slot-time update state, and cached TX completion flags.
- `struct ath_vif` contributes `av_bcbuf`, `av_bslot`, `tsf_adjust`, and channel context data.
- `struct ath_beacon_config` stores interval, DTIM, next-TBTT, enable, bmiss, and IBSS creator state.

## Control Flow
- Slot management removes a buffer from `sc->beacon.bbuf`, assigns the first free `bslot`, and returns buffers/DMA SKBs on removal.
- `ath9k_beacon_config()` either stops beacon interrupts or caches `bss_conf`, handles special IBSS joiner synchronization, sets `ATH_OP_BEACONS`, and calls `ath9k_set_beacon()`.
- `ath9k_set_beacon()` dispatches to AP/mesh, IBSS, or STA timer programming helpers.
- `ath9k_beacon_tasklet()` runs on SWBA, checks pending beacon queue depth for stuck beacons, invokes channel-context events, handles CSA completion, generates a beacon, commits delayed slot-time changes, and starts the hardware queue.
- `ath9k_beacon_generate()` calls `ieee80211_beacon_get()`, updates the timestamp with `tsf_adjust`, adds P2P NoA for MCC, DMA maps the SKB, drains stale CAB traffic when needed, and queues buffered broadcast/multicast CAB frames.

## Dependencies
- Depends on `ath9k.h`, DMA mapping APIs, mac80211 beacon/CAB helpers, ath9k TX descriptor/hardware queue APIs, common beacon timer helpers, channel-context/P2P helpers, and reset/NF calibration paths.
- Uses hardware APIs such as `ath9k_hw_beaconinit()`, `ath9k_hw_set_txdesc()`, `ath9k_hw_numtxpending()`, `ath9k_hw_txstart()`, and interrupt mask programming.

## Integration Points
- Integrates mac80211 VIF state with ath9k beacon DMA and hardware timers.
- Feeds channel-context scheduling through `ATH_CHANCTX_EVENT_BEACON_PREPARE` and `ATH_CHANCTX_EVENT_BEACON_SENT`.
- Triggers `ath9k_hw_bstuck_nfcal()` and `ath9k_queue_reset(... RESET_TYPE_BEACON_STUCK)` when repeated beacon misses suggest interference or hardware stall.
- CSA countdown completion is surfaced back to mac80211 with `ieee80211_csa_finish()`.

## Risks
- DMA mapping/unmapping and SKB replacement must stay paired; errors can leak buffers or transmit stale beacon data.
- Beacon slot reassignment changes TSF state and can shift timing for all VIFs.
- Stuck-beacon recovery thresholds depend on `nbcnvifs`; incorrect counts can reset too aggressively or miss real hangs.
- The tasklet touches shared beacon/channel state and relies on tasklet disabling or atomic iteration for safety.

## Test/Build Signals
- Build coverage depends on ath9k core compilation; no standalone tests are present in this file.
- Runtime signals include debug categories `BEACON`, `BSTUCK`, `CONFIG`, reset counter `RESET_TYPE_BEACON_STUCK`, SWBA/BMISS interrupt counters, and visible beacon/CAB behavior in AP, mesh, IBSS, STA, CSA, and MCC/P2P modes.
