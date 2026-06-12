# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x2/mcu.c

## Purpose
MT76x2 common MCU command payload helpers for channel switching, CR loading, gain initialization, and TSSI compensation.

## Important APIs/Data Structures
Important APIs are `mt76x2_mcu_set_channel`, `mt76x2_mcu_load_cr`, `mt76x2_mcu_init_gain`, and `mt76x2_mcu_tssi_comp`. Payloads are packed/aligned command structs sent through `mt76_mcu_send_msg`.

## Control Flow
Channel set sends a first command without extension channel info, waits briefly, then sends a second command with extension-channel index. CR loading builds EEPROM-derived config bits. Gain init sends channel and gain value, optionally setting a force bit. TSSI compensation wraps `struct mt76x2_tssi_comp` in a calibration command.

## Dependencies
Depends on shared MCU command IDs, mt76 MCU transport installed by PCI/USB, EEPROM helpers, and mt76x2 MCU/calibration structures.

## Integration Points
Called by PHY channel setup/start/calibration code after firmware is running. It is bus-agnostic because transport is selected via `dev->mt76.mcu_ops`.

## Risks
Payload layout and command ordering are firmware ABI. Channel switch deliberately sends two commands; skipping the delay or extension update could misconfigure 40/80 MHz operation.

## Test/Build Signals
Build requires mt76x2 and MCU headers. Runtime signals include successful channel changes, CR reload after radio start, gain initialization, and TSSI compensation without MCU timeouts.
