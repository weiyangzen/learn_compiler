# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x02_usb.h

## Purpose
Shared USB helper declarations for mt76x02 devices. It exposes USB MAC start, TX preparation/completion, beacon timer setup/teardown, MCU initialization, firmware reset/data upload, and DMA header formatting.

## Important APIs/Data Structures
Important APIs are `mt76x02u_mac_start`, `mt76x02u_tx_prepare_skb`, `mt76x02u_tx_complete_skb`, `mt76x02u_init_beacon_config`, `mt76x02u_exit_beacon_config`, `mt76x02u_init_mcu`, `mt76x02u_mcu_fw_reset`, `mt76x02u_mcu_fw_send_data`, and `mt76x02u_skb_dma_info`.

## Control Flow
No implementation flow. The header defines the shared interface used by MT76x0U and MT76x2U USB code to reuse descriptor framing, USB MCU transport, and USB-specific beacon handling.

## Dependencies
Depends on `mt76x02.h`, USB mt76 core types, skb types, and DMA message port definitions from the included common headers.

## Integration Points
Included by mt76x0 USB probe/MCU files and shared USB core/MCU implementations. It is the USB bus contract corresponding to MMIO helpers in `mt76x02_mmio.c`.

## Risks
Prototype changes affect multiple USB chip variants. Callers must provide enough skb headroom for TXWI and DMA headers, as assumed by USB beacon/TX paths.

## Test/Build Signals
Build coverage comes from MT76x0U and MT76x2U modules. Runtime evidence is successful USB MAC start, TX completion, beacon updates, and firmware upload.
