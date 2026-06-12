# Research: sources/linux/drivers/net/wireless/ath/ath5k/pcu.c

## Purpose

`pcu.c` controls the ath5k Protocol Control Unit, which handles MAC-layer frame processing around baseband and DMA. It computes frame durations and timing defaults, updates MIB statistics, programs ACK/CTS timeouts, station/BSSID/multicast/RX filters, reads and writes TSF, configures beacon timers, sets coverage class, starts/stops PCU RX, sets operating mode, and initializes PCU state after reset.

## Important APIs/Data Structures

- Timing helpers: `ath5k_hw_get_frame_duration()`, `ath5k_hw_get_default_slottime()`, `ath5k_hw_get_default_sifs()`, `ath5k_hw_set_coverage_class()`, and internal ACK/CTS timeout setters.
- Statistics: `ath5k_hw_update_mib_counters()` reads clear-on-read MIB registers into `ah->stats`.
- Address/filter APIs: `ath5k_hw_set_lladdr()`, `ath5k_hw_set_bssid()`, `ath5k_hw_set_bssid_mask()`, `ath5k_hw_set_mcast_filter()`, `ath5k_hw_get_rx_filter()`, and `ath5k_hw_set_rx_filter()`.
- TSF/beacon APIs: `ath5k_hw_get_tsf64()`, `ath5k_hw_set_tsf64()`, `ath5k_hw_reset_tsf()`, `ath5k_hw_init_beacon_timers()`, and `ath5k_hw_check_beacon_timers()`.
- Runtime PCU control: `ath5k_hw_start_rx_pcu()`, `ath5k_hw_stop_rx_pcu()`, `ath5k_hw_set_opmode()`, and `ath5k_hw_pcu_init()`.
- `ack_rates_high[]` maps data rates to higher ACK rates for AR5212+ ACK duration programming.

## Control Flow

Frame-duration calculation uses mac80211's generic duration when no special bandwidth mode is active, otherwise computes OFDM timing for turbo, half-rate, and quarter-rate modes. Default SIFS and slot time similarly branch on bandwidth mode and 2 GHz/5 GHz or 11b channel properties.

PCU filter setup writes station ID registers from little-endian MAC bytes, BSSID and AID registers from `ath_common`, optional AR5212 BSSID masks, multicast hash registers, and RX filter/PHY error filter registers. AR5210 treats radar error filtering as promiscuous mode; AR5212 can enable PHY error filters and zero-length DMA for error reporting.

TSF reading disables local IRQs and reads upper/lower/upper TSF registers until the upper half is stable. Reset toggles `AR5K_BEACON_RESET_TSF` with the double-write sequence required by hardware. Beacon timer initialization branches by opmode: STA/monitor timers act as wake/CFP timers, while AP/adhoc/mesh use DMA and software beacon alert timers, ATIM timer, optional TSF reset, and BMISS interrupt flushing.

Opmode programming preserves unrelated `AR5K_STA_ID1` bits, selects ADHOC/AP/STATION/MONITOR behavior, handles AR5210-specific power-save/PS-Poll bits and beacon control register, and writes station ID registers. `ath5k_hw_pcu_init()` restores BSSID/opmode, writes the rate duration table on AR5212 when interfaces exist, sets RSSI/BMISS thresholds, programs MIC QoS and QoS NOACK registers where supported, restores coverage class timing, and sets ACK bitrate policy.

## Dependencies

- Includes `<linux/unaligned.h>`, `ath5k.h`, `reg.h`, and `debug.h`.
- Uses mac80211 rate/channel types and generic duration helper.
- Depends on `struct ath5k_hw`, `struct ath_common`, `struct ath5k_statistics`, supported band/rate tables, current channel, opmode, coverage class, and ACK bitrate policy.
- Uses register helpers and many PCU register macros from `reg.h`.
- Calls common ath helper `ath_hw_setbssidmask()` and power-save helpers such as `ath5k_hw_enable_pspoll()`/`ath5k_hw_disable_pspoll()`.

## Integration Points

- `mac80211-ops.c` calls PCU APIs for local address, BSSID, filters, TSF, coverage class, and association-related timing.
- Reset code calls `ath5k_hw_pcu_init()` after initvals and before normal operation resumes.
- Base RX start/stop paths coordinate PCU RX enable/disable with DMA RX enable/disable.
- Interrupt/statistics paths call `ath5k_hw_update_mib_counters()` after MIB events or stats requests.
- Beacon management uses timer initialization and timer consistency checks for AP/IBSS behavior.

## Risks

- Timing math is hardware-sensitive; wrong SIFS/slot/ACK duration values can break ACK reception, coverage behavior, or nonstandard bandwidth modes.
- TSF reads are race-prone by nature; the stability loop warns after ten attempts but still returns the last read.
- Beacon timer windows can drift after IBSS TSF merges; the file includes a specific workaround checker for this condition.
- RX filter changes interact with ANI/radar/PHY error reporting and can alter DMA behavior through zero-length DMA.
- Opmode programming has AR5210-specific behavior that differs from newer chips.

## Test/Build Signals

- Compile coverage should catch mac80211 API and register macro changes.
- Runtime tests should cover STA/AP/IBSS/mesh/monitor opmodes, TSF get/set/reset, beacon timers, RX filter combinations, and PHY error reporting.
- MIB counter tests should verify read-and-clear behavior and accumulation into `ah->stats`.
- Timing validation should include default, turbo/40 MHz, half-rate, and quarter-rate bandwidth modes plus coverage class changes.
