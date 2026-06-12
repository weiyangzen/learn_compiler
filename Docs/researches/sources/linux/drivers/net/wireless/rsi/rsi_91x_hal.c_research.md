# Research: sources/linux/drivers/net/wireless/rsi/rsi_91x_hal.c

## Purpose
This file implements RSI HAL packet formatting, bus submission helpers, Bluetooth packet formatting, beacon preparation, bootloader command handling, and firmware loading for 9113 and 9116 devices.

## Important APIs/Data Structures
Public APIs include `rsi_send_pkt_to_bus()`, `rsi_prepare_mgmt_desc()`, `rsi_prepare_data_desc()`, `rsi_send_data_pkt()`, `rsi_send_mgmt_pkt()`, `rsi_send_bt_pkt()`, `rsi_prepare_beacon()`, and `rsi_hal_device_init()`. Firmware metadata uses `struct ta_metadata metadata_flash_content[]` and `metadata[]`. Descriptor paths use RSI management/data/BT descriptors, extended descriptors, `struct skb_info`, and bootloader structures such as `struct bl_header` and `struct bootload_ds`.

## Control Flow
TX preparation pushes RSI frame descriptors into SKB headroom, aligns descriptors, fills queue IDs, rates, flags, sequence numbers, security flags, retry/confirmation metadata, station IDs, and VAP IDs. Send functions write packets through `adapter->host_intf_ops->write_pkt()` and report TX status or free SKBs. Beacon preparation asks mac80211 for a TIM beacon and wraps it in a data descriptor. Firmware loading starts with `rsi_hal_prepare_fwload()`, then branches by device model: 9113 reads flash capacity, requests the selected RPS file, checks CRC, optionally burns firmware via ping-pong flash chunks, and starts hosted firmware; 9116 requests TA firmware, writes chunks to RAM or bootload entries, then resets/jumps the target.

## Dependencies
The file depends on Linux firmware loading, mac80211 frame/duration/config helpers, Bluetooth SKB control, RSI host interface ops, SDIO/USB distinctions, management/core common definitions, timers, and bootloader register constants.

## Integration Points
Core TX calls descriptor preparation and send functions. Coexistence uses `rsi_send_bt_pkt()` and bus serialization through `rsi_send_pkt_to_bus()`. Device bring-up calls `rsi_hal_device_init()` before the MAC initialization FSM proceeds. Debugfs version output uses firmware version fields populated here.

## Risks
Descriptor preparation mutates SKB data/headroom and must match later status handling. Alignment checks are strict; insufficient headroom drops packets. EAPOL/probe confirmation paths block management queues until firmware confirmation. Firmware loading relies on exact bootloader register protocol, firmware file names selected by coexistence mode, flash boundaries, CRC response, and host interface write semantics.

## Test/Build Signals
Build signals include firmware, mac80211, Bluetooth, SDIO, and RSI host op references resolving. Runtime signals include successful firmware request/version print, bootloader command responses, `FSM_CARD_NOT_READY` after device init, TX descriptor sends returning zero, EAPOL/probe confirmations, and valid beacon frames in AP/GO mode.
