# Research: sources/linux/drivers/net/wireless/ath/ath9k/mci.c

## Purpose

`mci.c` implements MCI-based WLAN/Bluetooth coexistence handling for ath9k. It allocates MCI buffers, processes BT profile/status/calibration messages, adjusts coexistence duty cycle and aggregation limits, updates concurrent TX behavior and WLAN channel maps, and handles MCI interrupts.

## Important APIs and Data Structures

- `ath_mci_setup()` allocates coherent scheduler/GPM buffers and initializes AR9003 MCI hardware.
- `ath_mci_cleanup()` tears down AR9003 MCI state.
- `ath_mci_intr()` is the MCI interrupt/message dispatcher.
- `ath_mci_flush_profile()` clears tracked BT profile state.
- `ath_mci_update_scheme()` computes coexistence period, duty cycle, stomp type, aggregation limit, and BTCOEX timer state.
- `ath9k_mci_update_wlan_channels()` sends WLAN channel exclusion maps to BT.
- `ath9k_mci_set_txpower()` toggles concurrent TX state and reapplies TX power limits.
- `ath9k_mci_update_rssi()` changes concurrent TX based on RSSI history and audio profile needs.

## Control Flow

Setup allocates one coherent region split into scheduler and GPM buffers, fills it with the reserved pattern, passes physical and virtual GPM details to `ar9003_mci_setup()`, and initializes `mci_work`. Interrupt handling reads MCI interrupt state, handles wake/sleep remote messages, invalid-header recovery, schedule info offsets, and GPM messages. GPM calibration messages can queue `RESET_TYPE_MCI` or send WLAN calibration done. Coexistence agent messages update version state, respond to status queries by sending WLAN channels, add/remove BT profile records, update critical management status, and queue `mci_work` when the coexistence scheme must be recalculated.

Profile processing finds records by connection handle, updates counters for SCO, A2DP, HID, PAN, other ACL, and BDR profiles, limits max ACL/SCO profiles, assigns voice priority, and updates concurrent TX priorities. The scheme update disables BTCOEX while recalculating, skips coexistence on 5 GHz, adjusts 2 GHz HT/non-HT behavior, clamps duty cycle, computes no-stomp airtime, and resumes BTCOEX timers.

WLAN channel update builds a 79-channel BT map, clears channels overlapping the current 2.4 GHz WLAN channel plus HT40 sideband and guard range, sends it to BT, and triggers version query state. RSSI update increments or decrements a hysteresis counter before toggling concurrent TX and TX power recalculation.

## Dependencies

This file depends on Linux DMA and slab allocation, `ath9k.h`, `mci.h`, AR9003 MCI hardware helpers, BT coexistence timer/hardware functions, ath9k reset queueing, channel macros, hardware TX power limit updates, and mac80211 workqueue scheduling.

## Integration Points

- `init.c` initializes BT coexistence and MCI setup as part of softc bring-up.
- `main.c` enables MCI interrupts in `ath9k_start()` and dispatches BTCOEX interrupt handling from the tasklet.
- `mci.h` exposes setup, cleanup, interrupt, RSSI, channel, and TX power update APIs.
- AR9003 MCI state functions provide the actual hardware protocol implementation.
- RX/TX and rate paths indirectly influence MCI through RSSI and coexistence constraints.

## Risks

- GPM payload parsing uses fixed offsets and small copied profile structures; protocol layout mismatches can corrupt coexistence decisions.
- Profile counters must stay balanced across add, update, delete, flush, and unusual dual-profile disconnect behavior.
- MCI interrupt recovery can skip GPM processing while recycling entries; incorrect handling can lose BT state.
- Duty-cycle and aggregation tuning directly affect WLAN throughput and BT audio/input quality.
- Concurrent TX power toggling depends on current channel and calibration data; wrong decisions can violate coexistence assumptions.

## Test and Build Signals

Build coverage requires `CONFIG_ATH9K_BTCOEX_SUPPORT` and AR9003 MCI helper definitions. Runtime signals include successful MCI buffer allocation/setup, MCI interrupt handling, WLAN channel messages sent on 2 GHz channel changes, BT profile changes updating coexistence timers, stable audio/HID coexistence behavior, no invalid-header recovery loops, and TX power recalculation when concurrent TX state changes.
