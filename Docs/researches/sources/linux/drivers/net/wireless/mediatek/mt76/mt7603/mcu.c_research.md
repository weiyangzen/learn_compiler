# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7603/mcu.c

## Purpose
This file implements MT7603 firmware loading and MCU command formatting. It prepares command headers, parses responses, downloads firmware images, uploads selected EEPROM fields, and sends channel/TX power commands.

## Important APIs/Data Structures
- `struct mt7603_fw_trailer` describes firmware version/build metadata and download length at the image tail.
- `mt7603_mcu_skb_send_msg()` pushes MT7603 MCU headers, assigns sequence numbers, selects firmware or normal port queues, and submits to the raw MCU TX queue.
- `mt7603_mcu_parse_response()` validates response sequence and marks MCU hang on timeout.
- `mt7603_load_firmware()` chooses firmware by chip/revision, downloads it, starts it, and records `wiphy->fw_version`.
- `mt7603_mcu_set_eeprom()`, `mt7603_mcu_set_channel()`, and `mt7603_mcu_set_tx_power()` send runtime calibration and channel power commands.

## Control Flow
`mt7603_mcu_init()` installs `mt76_mcu_ops` and calls firmware loading. Firmware load requests the correct image, validates the trailer, switches scheduler bypass mode, waits for ROM readiness unless firmware is already running, initializes download target/length, streams firmware chunks, starts firmware, waits for initialization, and restores scheduler state. Channel switching builds a request from mac80211 channel definition, SAR limits, antenna mask, and EEPROM power limit, then sends a channel switch followed by a TX power command.

## Dependencies
The file depends on Linux firmware loading, common mt76 MCU helpers, MT7603 MCU header definitions, EEPROM offsets, queue transmission, chip revision helpers, register polling, and channel/SAR state from `mt76_phy`.

## Integration Points
`init.c` calls `mt7603_mcu_init()` and `mt7603_mcu_set_eeprom()` during hardware bring-up and `mt7603_mcu_exit()` during teardown. `main.c` calls `mt7603_mcu_set_channel()` through the channel-change path. `dma.c` routes MCU event SKBs into the common response queue.

## Risks
Firmware file selection depends on chip ID and revision. Header length changes after `dev->mcu_running` must match ROM versus firmware protocol expectations. Timeout handling increments the watchdog MCU hang counter. EEPROM upload uses a fixed field list, including unknown offsets, so layout drift can break firmware calibration.

## Test/Build Signals
Runtime signals include successful `request_firmware()`, logged firmware version/build time, no ROM or firmware initialization timeouts, successful MCU EEPROM upload, channel switch success, correct `txpower_cur`, and clean MCU restart/response queue purge on exit.
