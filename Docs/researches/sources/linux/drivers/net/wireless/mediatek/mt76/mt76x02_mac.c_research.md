# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x02_mac.c

## Purpose
Shared MAC descriptor, key, rate, TX status, RX status, protection, channel survey, EDCCA, and periodic MAC maintenance implementation for mt76x02 devices.

## Important APIs/Data Structures
Important APIs include `mt76x02_mac_write_txwi`, `mt76x02_mac_process_rx`, `mt76x02_send_tx_status`, key/WCID setup helpers, protection/RTS setters, `mt76x02_update_channel`, `mt76x02_edcca_init`, and `mt76x02_mac_work`. Key data structures are TXWI/RXWI descriptors, `mt76x02_tx_status`, WCID key/address registers, rate-power state, and calibration counters.

## Control Flow
TX path converts mac80211 rates into hardware rate fields, writes TXWI flags, encryption IV/EIV, AMPDU BA window, power adjustment, and packet ID. TX completion loads FIFO status, reconstructs rate/retry status, coalesces aggregate reports, and updates airtime. RX path strips padding/PN, assigns WCID, fills RSSI/rate/band/AMPDU status, trims skb, and returns mac80211-compatible status. Periodic work updates survey/aggregation stats, checks MAC errors, and runs EDCCA logic.

## Dependencies
Depends on mac80211 TX/RX status APIs, mt76 status IDR/list helpers, register definitions, tracepoints, shared EEPROM/PHY power data, and Linux synchronization primitives.

## Integration Points
Called by USB and MMIO TX preparation/completion, RX queue handlers, mac80211 key/rate/interface operations, debugfs, watchdog reset, and survey collection.

## Risks
Descriptor and rate-field errors can break all data traffic. Key/PN handling is security-sensitive. Status aggregation must balance no-skb hardware reports with mac80211 accounting. EDCCA can intentionally block TX, so threshold logic affects availability.

## Test/Build Signals
Build requires trace definitions, mt76 core TX status helpers, and mac80211 rate/status APIs. Runtime signals include successful encrypted traffic, accurate rate control feedback, RSSI reporting, airtime accounting, EDCCA behavior, and no MAC error resets under normal traffic.
