# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7615/mcu.h

## Purpose
`mcu.h` defines the MT7615/MT7663 firmware command and event payload layouts used by the driver MCU paths. It is a protocol contract header: transmit descriptors, receive descriptors, radar reports, remain-on-channel requests, test-mode command identifiers, firmware state constants, and DBDC command categories are described here for use by MCU transport implementations.

## Important APIs/Data Structures
- `struct mt7615_mcu_txd` is the legacy MCU command descriptor with hardware TXD words, length, queue id, command id, packet type, sequence, extended command id, source/destination index, and reserved firmware fields.
- `struct mt7615_uni_txd` is the firmware v3/unified command descriptor. Its documentation records command routing and option bits for ACK, unified command mode, and set/query semantics.
- `enum MT_SKU_*` indexes power-limit/SKU groups across CCK, OFDM, HT, and VHT widths and stream counts.
- `struct mt7615_mcu_rxd` is the common MCU event header. Specialized payloads such as `mt7615_mcu_csa_notify` and `mt7615_mcu_rdd_report` embed it.
- `struct mt7615_mcu_rdd_report` carries DFS/radar detector outputs including long, periodic, and hardware pulse arrays.
- `struct mt7615_roc_tlv` carries remain-on-channel request state such as BSS index, token, channel, bandwidth, request type, DBDC band, and interval.
- `FW_STATE_PWR_ON` and `FW_STATE_N9_RDY` define firmware power/readiness states used by USB/SDIO and init logic.

## Control Flow
The file has no executable control flow. Runtime code fills `mt7615_mcu_txd` or `mt7615_uni_txd`, sends it through transport-specific MCU send functions, and receives buffers beginning with `mt7615_mcu_rxd`. DFS, CSA, ROC, and test-mode handlers cast event payloads to the corresponding packed structures after the common receive header.

## Dependencies
- Includes `../mt76_connac_mcu.h`, so MCU command ids, packet types, and shared Connac MCU constants come from the common layer.
- Depends on Linux integer/endian types such as `__le16`, `__le32`, and packed/aligned annotations.
- Consumed by the listed `sdio_mcu.c`, `usb_mcu.c`, `usb_sdio.c`, `testmode.c`, and transport probe files through command construction and firmware state checks.

## Integration Points
- `mt7615_mcu_fill_msg()` declared in `mt7615.h` is expected to populate these TX descriptors.
- `mt7615_mcu_parse_response()` consumes receive descriptors matching `mt7615_mcu_rxd`.
- `testmode.c` uses `MCU_ATE_SET_FREQ_OFFSET` and `MCU_ATE_SET_TX_POWER_CONTROL`.
- USB and SDIO MCU init code checks `FW_STATE_PWR_ON`/`FW_STATE_N9_RDY` against registers before loading or restarting firmware.

## Risks
- Packed firmware ABI structures are sensitive to field order, alignment, and endian annotations; small layout changes can break command parsing.
- The unified command option bits encode ACK/set/query behavior. Mis-setting them can lead to missing responses or wrong event ids.
- Radar report arrays are large and fixed-size; handlers must validate event length before casting external firmware data.
- SKU enum ordering is an implicit firmware/eeprom contract, not an arbitrary software enum.

## Test/Build Signals
- Build failures would appear where fields are referenced by MCU, DFS, or test-mode code.
- Runtime signals include firmware command timeouts, bad MCU response parsing, failed firmware readiness polling, CSA/ROC failures, and missing radar events.
- Sparse/endian checking is useful because all firmware-facing scalar fields should preserve little-endian annotations.
