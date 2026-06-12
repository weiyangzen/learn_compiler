# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7921/mcu.h

## Purpose
This header defines MT7921-specific MCU event and command payloads used by `mcu.c`, testmode code, TX power debugfs, rfkill pin control, and firmware response parsing.

## Important APIs/data structures
Key structures include `struct mt7921_mcu_tx_done_event`, `struct mt7921_mcu_eeprom_info`, `struct mt7921_mcu_ant_id_config`, `struct mt7921_txpwr_req`, `struct mt7921_txpwr_event`, `struct mt7921_wf_rf_pin_ctrl_event`, `struct mt7921_rftest_cmd`, `struct mt7921_rftest_evt`, and `struct mt7921_clc_info_tlv`. It defines rate bitfields such as `MT_RA_RATE_NSS`, `MT_RA_RATE_MCS`, `MT_RA_RATE_TX_MODE`, `MT_RA_RATE_DCM_EN`, and `MT_RA_RATE_BW`, plus beamforming flags and testmode operation enums.

## Control flow
There is no executable flow. The packed structs define how `mcu.c` interprets firmware events and how command builders allocate payloads. Enums and field masks guide command encoding and event decoding.

## Dependencies
The header includes `../mt76_connac_mcu.h` and depends on `MT7921_EEPROM_BLOCK_SIZE` and `struct mt7921_txpwr` from `mt7921.h`, so include order is part of the local contract. It also relies on Linux endian and bitfield macros.

## Integration points
`mt7921_mcu_parse_response()` uses EEPROM, thermal, rfkill, and response structs. `mt7921_get_txpwr_info()` uses TX power request/event structures and debugfs prints the returned table. TX done events feed `mt7921_mac_add_txs()`. CLC info events update `dev->phy.clc_chan_conf`.

## Risks
All structures are firmware ABI definitions. Padding and `__packed` annotations must remain consistent with firmware. Rate masks and enum values are consumed by multiple code paths and can silently misreport rates or configure the wrong RF test mode if changed incorrectly.

## Test/build signals
Compile coverage comes from `mcu.c` and optional testmode/debugfs users. Runtime signals include successful EEPROM reads, TX power queries, rfkill pin polling, TX done handling, and CLC event parsing.
