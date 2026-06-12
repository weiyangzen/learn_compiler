# Research: sources/linux/drivers/net/wireless/realtek/rtw88/main.h

## Purpose

This header is the central internal contract for rtw88. It defines shared constants, enums, core data structures, chip operation tables, firmware/efuse/PHY/coexistence state, the top-level `struct rtw_dev`, inline helpers, and prototypes exported from the common core to HCI, PHY, MAC, firmware, coexistence, and chip-specific modules.

## Important APIs/Data Structures

- Bus and channel identity types include `enum rtw_hci_type`, `struct rtw_hci`, `enum rtw_supported_band`, `enum rtw_bandwidth`, `enum rtw_sc_offset`, and channel-band helper macros.
- Radio/rate/queue identifiers include `enum rtw_rf_type`, `enum rtw_rf_path`, `enum rtw_bb_path`, `enum rtw_rate_section`, `enum rtw_wireless_set`, `enum rtw_tx_queue_type`, `enum rtw_rx_queue_type`, `enum rtw_rate_index`, and `enum rtw_trx_desc_rate`.
- Runtime state objects include `struct rtw_tx_pkt_info`, `struct rtw_rx_pkt_stat`, `struct rtw_traffic_stats`, `struct rtw_lps_conf`, `struct rtw_sec_desc`, `struct rtw_sta_info`, `struct rtw_vif`, `struct rtw_hal`, `struct rtw_dm_info`, `struct rtw_efuse`, `struct rtw_fw_state`, and `struct rtw_dev`.
- Chip customization is centered on `struct rtw_chip_ops` and `struct rtw_chip_info`, which bind generic core code to chip-specific MAC, PHY, RF, power, coexistence, and LED implementations.
- Table-driven hardware configuration uses `struct rtw_table`, `struct rtw_phy_cond`, `struct rtw_phy_cond2`, `struct rtw_rfe_def`, power sequence structures, and RFE macros.
- Inline helpers include `rtw_is_assoc`, private-data container conversions, efuse grant wrappers, WLAN CPU checks, MAC ID bitmap allocation, firmware crash callback dispatch, and band conversion.

## Control Flow

- The header has no runtime flow by itself, but it defines the state carried through the driver lifecycle: bus probe allocates `struct rtw_dev` plus HCI-private data, core init fills work/firmware/state members, chip setup fills `hal` and `efuse`, registration exposes `hw`/`wiphy`, and runtime code updates station/VIF/PHY/PS fields.
- `struct rtw_dev` is organized as the shared anchor: mac80211 pointers, HCI ops, chip info, HAL/firmware/efuse/security/regulatory/beamforming/PHY/coex state, locks/work items/queues, power-save state, debugfs, hardware-port and MAC-ID bitmaps, WoWLAN state, and bus-private trailing storage.
- `struct rtw_chip_info` is the chip descriptor consumed by common code. It carries firmware names, descriptor sizes, efuse sizes, FIFO layout, hardware features, table pointers, RFE definitions, PHY register descriptors, firmware crash segments, power-save capabilities, WoWLAN limits, and coexistence parameters.
- Table declarations and parser function pointers allow chip data arrays to be compiled elsewhere while common PHY code applies them through consistent parser/config callbacks.

## Dependencies

- Direct Linux dependencies include mac80211, firmware loading, EWMA helpers, bit operations, bitfields, I/O polling, interrupt handling, workqueues, vmalloc, timers, SKBs, completions, and device/LED types.
- Internal dependency on `util.h` appears early, and `hci.h` is included after `struct rtw_dev` is defined so HCI helpers can depend on core types.
- Many structs reference types implemented in other rtw88 headers or compilation units: firmware headers, debugfs, coexistence tables, SAR arguments, HCI ops, LED class devices, and chip-specific table declarations.

## Integration Points

- Bus implementations embed private state after `struct rtw_dev::priv` and set `rtwdev->hci.ops` to their `struct rtw_hci_ops`.
- Chip modules publish `struct rtw_chip_info` instances matching this header; the core invokes `struct rtw_chip_ops` callbacks throughout start, channel change, PHY dynamic mechanisms, efuse access, and coexistence.
- mac80211 integration relies on `hw->priv` containing `struct rtw_dev`, while VIF/STA/TXQ private areas use `struct rtw_vif`, `struct rtw_sta_info`, and `struct rtw_txq`.
- PHY and regulatory code share the power arrays in `struct rtw_hal`, SAR state in `struct rtw_sar`, RFE tables, and rate-section mappings.
- Firmware and recovery paths share `struct rtw_fw_state`, firmware crash dump descriptors, H2C sequence state, and C2H queues declared here.

## Risks

- This is a high-blast-radius header. Layout or enum changes can silently alter ABI-like contracts between common code, bus code, chip tables, and mac80211 private data.
- Several packed bitfield structs depend on endianness guards. Incorrect assumptions about bit layout would corrupt efuse power or PHY condition interpretation.
- `struct rtw_dev::priv` must remain last and aligned because bus code casts it to HCI-specific state.
- Queue enum ordering is significant: AC queues must stay first and PCI queue mapping depends on numeric values.
- Many array dimensions derive from constants such as `RTW_RF_PATH_MAX`, `DESC_RATE_MAX`, and channel counts; off-by-one changes can affect large HAL power tables.
- Inline MAC ID allocation has no locking of its own, so callers must preserve the surrounding synchronization contract.

## Test/Build Signals

- Build signal: almost every rtw88 translation unit includes this header; duplicate enum values, missing forward declarations, or changed prototypes surface as broad compile failures.
- Static layout signal: `BUILD_BUG_ON` users in bus code depend on private status data sizes and can catch structure growth in sensitive areas.
- Runtime signal: successful probe, firmware load, table parsing, station/VIF private-data access, and HCI operations indicate the shared contracts are consistent.
- Failure signal: unsupported RFE errors, invalid RF path warnings, queue/rate array warnings, and mac80211 crashes around private data often point back to contract mismatches in this header.
