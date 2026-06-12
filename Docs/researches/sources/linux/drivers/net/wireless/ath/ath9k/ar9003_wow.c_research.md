# Research: sources/linux/drivers/net/wireless/ath/ath9k/ar9003_wow.c

## Purpose
`ar9003_wow.c` implements AR9003 Wake-on-Wireless-LAN support. It programs user wake patterns and masks, builds keep-alive frames, configures beacon/keep-alive/magic-packet wake sources, enters WoW sleep power mode, reads and clears wake reasons, and handles PCIe power-management details needed for PME wake signaling.

## Important APIs/Data Structures
- Exported functions are `ath9k_hw_wow_apply_pattern`, `ath9k_hw_wow_wakeup`, and `ath9k_hw_wow_enable`.
- Static helpers are `ath9k_hw_set_sta_powersave`, `ath9k_hw_set_powermode_wow_sleep`, `ath9k_wow_create_keep_alive_pattern`, and `ath9k_hw_wow_set_arwr_reg`.
- State is stored in `ah->wow`, especially `max_patterns`, `wow_event_mask`, and `wow_event_mask2`.
- Pattern programming uses `AR_WOW_TB_PATTERN(pattern_count)`, `AR_WOW_TB_MASK(pattern_count)`, length registers `AR_WOW_LENGTH1` through `AR_WOW_LENGTH4`, and enable/status registers `AR_WOW_PATTERN` and `AR_MAC_PCU_WOW4`.
- Keep-alive programming uses descriptor words starting at `AR_WOW_KA_DESC_WORD2` and TX buffer data at `AR_WOW_TXBUF(...)`, with chip-specific descriptor sizing for AR9462 2.0 and AR9565.
- Wake status maps hardware events to `AH_WOW_MAGIC_PATTERN_EN`, `AH_WOW_USER_PATTERN_EN`, `AH_WOW_LINK_CHANGE`, and `AH_WOW_BEACON_MISS`.

## Control Flow
- `ath9k_hw_wow_apply_pattern` validates pattern capacity, enables the pattern slot in the legacy or extended register bank, writes fixed-size pattern and mask tables, records the corresponding event mask bit, and programs the pattern length into one of four length registers.
- `ath9k_hw_wow_enable` starts with the accumulated user-pattern mask, configures PCIe PME/power bits, random backoff, AIFS/slot/keep-alive count, beacon timeout, keep-alive timeout/delay, keep-alive frame contents, keep-alive failure policy, beacon-miss threshold, beacon-fail enable, magic packet enable, pattern matching for packets under 256 bytes, host power state, sequence-number behavior, PCIe PHY low-power bit, PCIe reset workarounds, MCI keep-awake behavior, hardware WoW mode, and finally enters WoW sleep through `ath9k_hw_set_powermode_wow_sleep`.
- `ath9k_wow_create_keep_alive_pattern` builds a small data/null-style frame from the station MAC and current BSSID, writes TX descriptor control words, selects CCK 1M in 2 GHz or OFDM 6M otherwise, and writes frame words into the WoW TX buffer.
- `ath9k_hw_set_powermode_wow_sleep` sets STA power-save when allowed by MCI power-save state, stops RX DMA with a wait on `AR_CR_RXE`, handles TSF2 direct-connect disable conditions, sets MCI keep-awake if needed, and configures RTC force wake on interrupt.
- `ath9k_hw_wow_wakeup` reads legacy and extended WoW status, masks spurious events with software-enabled masks, maps events to the return status, clears PME, clears hardware event bits, restores RSSI threshold, restores PCIe power-save wiring, restarts TSF2 when needed, clears software event masks, and returns the wake reason bitmap.

## Dependencies
- Includes `ath9k.h`, `reg.h`, `reg_wow.h`, and `hw-ops.h`, with exported symbols via `<linux/export.h>`.
- Uses MCI helpers `ath9k_hw_mci_is_enabled` and `ar9003_mci_state` to coordinate STA power-save and keep-awake behavior.
- Uses ath9k register helpers, chip revision predicates, current channel, station MAC, current BSSID, TX chainmask, PCIe state, and generic timer helper `ath9k_hw_gen_timer_start_tsf2`.
- Relies on WoW register constants, pattern limits, keep-alive constants, and event bit macros from `reg_wow.h`.

## Integration Points
- The mac80211/ath9k suspend path should call pattern programming first, then `ath9k_hw_wow_enable`; resume/wake handling calls `ath9k_hw_wow_wakeup`.
- WoW sleep integrates with RX DMA shutdown, STA power-save bit, RTC force wake, PCIe PME, PCIe reset wiring, and MCI coexistence state.
- User wake patterns are accumulated in `ah->wow.wow_event_mask`/`wow_event_mask2` before `ath9k_hw_wow_enable` uses them.
- Keep-alive and beacon-miss settings provide link-change and beacon-miss wake sources beyond magic/user packet matching.

## Risks
- Pattern and mask writes always copy `MAX_PATTERN_SIZE` and `MAX_PATTERN_MASK_SIZE` bytes from the provided pointers; callers must provide buffers large enough regardless of `pattern_len`.
- WoW status registers can contain spurious bits; software masks mitigate this, but incorrect mask bookkeeping can hide real wakes or report false ones.
- RX DMA stop failure logs an error and returns from sleep setup, leaving earlier WoW/PME programming already applied.
- PCIe power-state handling is chip- and platform-sensitive, especially AR9462's alternate D1/D3 programming and reset untie/tie workaround.
- MCI power-save interaction can prevent setting `AR_STA_ID1_PWR_SAV` depending on WLAN PS state; mismatched MCI state could affect sleep behavior.

## Test/Build Signals
- Build requires WoW register definitions and MCI declarations from ath9k headers.
- Runtime errors include an `ath_err` message when RX DMA does not stop within the wait timeout.
- Validation should cover magic packet, user pattern slots below and above 8, beacon miss, keep-alive failure, no-pattern keep-alive-never mode, PCIe and non-PCIe devices, AR9462/AR9485/AR9565 TSF2 behavior, MCI-enabled sleep, and wake status cleanup across repeated suspend/resume cycles.
