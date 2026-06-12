# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7925/pci_mcu.c

## Purpose
This file supplies the PCIe MCU transport glue for MT7925. It defines how MCU skbs are formatted, routed to either normal WM command queue or firmware-download queue, and how MCU operations are installed during PCIe initialization.

## Important APIs/Data Structures
The primary APIs are `mt7925_mcu_send_message()` and `mt7925e_mcu_init()`. It installs a `struct mt76_mcu_ops` with TXD headroom, `mcu_skb_send_msg`, and `mcu_parse_response` callbacks.

## Control Flow
`mt7925_mcu_send_message()` calls `mt7925_mcu_fill_message()` to add firmware command metadata and sequence handling, sets a three-second MCU timeout, selects `MT_MCUQ_FWDL` for `MCU_CMD(FW_SCATTER)` and `MT_MCUQ_WM` otherwise, then queues the skb raw to the selected MCU ring. `mt7925e_mcu_init()` assigns the ops, gives ownership to firmware then takes driver ownership, disables PCIe L0s through `MT_PCIE_MAC_PM`, runs firmware, and cleans the firmware-download queue.

## Dependencies
It depends on MT7925 MCU helpers declared elsewhere, mt76 MCU queue APIs, shared PCIe ownership helpers (`mt792xe_mcu_fw_pmctrl()` and `__mt792xe_mcu_drv_pmctrl()`), and MT7925/MT792x register definitions.

## Integration Points
`mt7925e_mcu_init()` is wired into PCIe `mt792x_hif_ops`. The MCU send operation becomes the transport path for all subsequent `mt76_mcu_send_msg()` users in the MT7925 driver.

## Risks
Incorrect queue selection can send firmware scatter packets to the wrong ring. Ownership sequencing and L0s disabling are hardware-sensitive during firmware download. Cleanup of the firmware-download queue must not race with later MCU traffic.

## Test/Build Signals
Build validates the MCU ops signatures. Runtime signals include successful firmware scatter download, command/response parsing through `mt7925_mcu_parse_response()`, and no MCU timeout during device registration.
