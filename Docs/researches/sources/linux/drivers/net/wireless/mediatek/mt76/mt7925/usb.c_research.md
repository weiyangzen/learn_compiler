# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7925/usb.c

## Purpose
This file is the USB bus driver for MT7925U devices. It binds USB IDs, defines USB MCU transport, initializes USB DMA/queues, registers the wireless device, implements USB-specific reset, and handles USB suspend/resume.

## Important APIs/Data Structures
Key functions include `mt7925u_mcu_send_message()`, `mt7925u_mcu_init()`, `mt7925u_mac_reset()`, `mt7925u_probe()`, `mt7925u_suspend()`, and `mt7925u_resume()`. It defines `mt7925u_device_table`, MT76 USB bus ops using `mt792xu_rr/wr/rmw/copy`, MT7925 USB `mt76_driver_ops`, and USB `mt792x_hif_ops`.

## Control Flow
Probe clones mac80211 ops, overrides stop with `mt792xu_stop`, allocates `mt76_dev`, resets the USB device, initializes mt76 USB transport, reads chip revision, resets WFSYS if firmware is already ready, powers on MCU, allocates MCU/data queues, initializes USB DMA, sets TX fragmentation based on USB scatter-gather capability, and registers the device. MCU send formats the command, adds a USB/SDIO header, pads to 4-byte alignment plus tail, and sends via the selected endpoint. Reset stops RX/TX, resets WFSYS, resumes RX, powers on, initializes DMA, reloads firmware/eeprom/MAC, and restarts the PHY.

## Dependencies
It depends on Linux USB APIs, mt76 USB helpers, shared MT792x USB helpers, MT7925 MCU/MAC/device registration code, and firmware/ROM patch files.

## Integration Points
The USB driver registers through `module_usb_driver()`. It shares most MAC/MCU logic with PCIe but uses USB-specific TX prepare/complete/status functions and the `mt792xu_*` helper layer.

## Risks
USB reset/resume must coordinate firmware suspend events, RX/TX stopping, DMA reinit, and endpoint state. The MCU message path owns and frees skbs after bulk transfer. Resume has a polling path for firmware SER suspend flags that can force DMA reinit.

## Test/Build Signals
Build requires USB support and MT7925 shared symbols. Runtime signals include USB ID binding, successful firmware download over bulk endpoints, valid scatter-gather AMSDU behavior, suspend/resume without timeout, and RX/TX recovery after USB reset.
