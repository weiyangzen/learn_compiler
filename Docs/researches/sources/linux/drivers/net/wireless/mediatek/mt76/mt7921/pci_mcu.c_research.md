# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7921/pci_mcu.c

## Purpose
This file provides PCIe-specific MCU transport setup for MT7921: driver ownership acquisition, command queue selection, MCU message send callback, and firmware initialization entry point.

## Important APIs/data structures
`mt7921e_driver_own()` requests host driver ownership through `MT_TOP_LPCR_HOST_BAND0`. `mt7921e_mcu_init()` installs a static `struct mt76_mcu_ops` using `mt7921_mcu_send_message()` and `mt7921_mcu_parse_response()`. `mt7921_mcu_send_message()` fills connac2 MCU TX descriptors and chooses `MT_MCUQ_FWDL` for firmware scatter commands or `MT_MCUQ_WM` for normal commands.

## Control flow
MCU init assigns mt76 MCU ops, takes driver ownership, disables PCIe L0S through `MT_PCIE_MAC_PM`, runs firmware, and cleans the firmware-download queue. Each outgoing message is wrapped by `mt76_connac2_mcu_fill_message()`, sets a three-second timeout, selects the queue, and sends the skb raw through mt76 TX queue handling.

## Dependencies
The file depends on `mt7921.h`, `mcu.h`, `mt76_connac2_mcu_fill_message()`, mt76 raw queue transmit, PCIe PM registers, and common firmware/response parsing in `mcu.c`.

## Integration points
`pci.c` installs `mt7921e_mcu_init()` and `mt7921e_driver_own()` in PCIe HIF ops. Firmware download queue allocation is performed in `pci.c` DMA setup before MCU init uses it.

## Risks
Ownership polling timeout causes probe/init failure. Queue selection must route firmware scatter commands to the firmware-download queue; wrong routing would break firmware boot. Timeout changes affect all synchronous PCIe MCU commands. L0S disable is a PCIe power/performance tradeoff and should match hardware requirements.

## Test/build signals
Build with `CONFIG_MT7921E`. Runtime signals include successful driver-ownership transition, firmware download, command responses, and firmware-download queue cleanup. Probe logs should not show "Timeout for driver own".
