# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7921/usb.c

## Purpose
This file is the USB bus driver for MT7921U devices. It declares supported USB IDs, configures mt76 USB bus operations, initializes firmware and DMA, registers the MT7921 mac80211 device, and handles USB suspend/resume and reset recovery.

## Important APIs and Data Structures
- `mt7921u_device_table` maps USB VID/PID/interface matches to firmware identity.
- `mt7921u_mcu_send_message()` formats MCU messages for USB bulk transport and selects either in-band command or firmware-download endpoint.
- `mt7921u_mcu_init()` installs USB MCU ops, enables firmware-download queue selection, runs firmware, and marks MCU running.
- `mt7921u_mac_reset()` stops USB RX/TX, resets wfsys, reinitializes MCU power/DMA/firmware/EEPROM/MAC, and restarts the phy.
- `mt7921u_probe()` allocates the mt76 device, initializes USB bus ops and queues, powers the MCU, initializes DMA, and calls `mt7921_register_device`.
- `mt7921u_suspend()` and `mt7921u_resume()` coordinate HIF suspend, USB queue stop/resume, possible DMA reinit, and reset on failure.

## Control Flow
Probe obtains mac80211 ops based on firmware feature bits, allocates `struct mt792x_dev`, resets the USB device, initializes mt76 USB transport, reads chip revision, resets wfsys if firmware is already ready, powers the MCU, allocates queues, initializes DMA, adjusts `hw->max_tx_fragments`, and registers with the common MT7921 core.

MCU sends are synchronous USB bulk messages. Firmware scatter commands go over the AC_BE endpoint, while normal commands go over the in-band command endpoint. The skb is freed after bulk submission.

Reset and resume paths replay transport bring-up before firmware and MAC startup, with `MT76_RESET` and `MT76_MCU_RESET` bracketing the critical region.

## Dependencies
The file depends on Linux USB driver APIs, mt76 USB helpers (`__mt76u_init`, queue allocation, bulk messages), mt792x USB utility functions, MT7921 core MAC/MCU functions, and shared connac2 TX/RX support.

## Integration Points
The static `usb_driver` binds probe/disconnect/PM callbacks to the kernel USB subsystem. The `drv_ops` table connects USB transport to common MT7921 TX/RX/status/station/channel operations. `hif_ops` supplies USB-specific MCU init and reset behavior to common mt792x code.

## Risks
- Firmware-download endpoint selection and padding are transport-specific; incorrect framing breaks firmware load.
- Probe error paths must release USB references, queue resources, and mt76 device memory in the right order.
- Resume must decide whether DMA reinit is needed based on MCU suspend event bits and `mt792x_dma_need_reinit`.
- `usb_reset_device()` during probe can disturb devices on shared hubs if called in unexpected contexts.

## Test and Build Signals
Build signals include `CONFIG_MT7921U`, USB support, and module firmware declarations for `MT7921_FIRMWARE_WM` and `MT7921_ROM_PATCH`. Runtime signals include successful device enumeration for listed IDs, firmware download, traffic over USB TX/RX queues, suspend/resume without reset loops, and recovery after forced USB DMA reinit.
