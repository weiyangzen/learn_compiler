# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7615/usb.c

## Purpose
`usb.c` is the MT7663 USB bus driver. It matches USB devices, implements vendor-request register access, initializes mt76 USB queues, powers on firmware when needed, delegates common USB/SDIO device registration, and handles USB suspend/resume and disconnect cleanup.

## Important APIs/Data Structures
- `mt7615_device_table[]` matches MT7663 USB interfaces, including vendor/product ids `0x0e8d:0x7663` and `0x043e:0x310c`.
- `mt7663u_rr()`, `mt7663u_wr()`, `mt7663u_rmw()`, and `mt7663u_copy()` implement USB vendor register and memory writes under `usb_ctrl_mtx`.
- `mt7663u_stop()` overrides mac80211 stop for USB, canceling ROC/scan/MAC work and stopping TX.
- `mt7663u_init_work()` initializes USB MCU firmware and then common device work.
- `mt7663u_probe()` allocates device state, resets USB device, initializes USB bus/queues, powers on firmware if needed, and calls shared registration.
- `mt7663u_suspend()`/`mt7663u_resume()` stop/resume USB RX/TX and HIF suspend state.

## Control Flow
Probe copies MT7615 ops and overrides `.stop`, allocates `struct mt7615_dev`, takes a USB device reference, resets the device, stores interface data, sets the USB/SDIO register map, initializes the mt76 USB bus with local bus ops, reads the chip revision, checks firmware power state, optionally powers on through MCU vendor request, allocates MCU and data queues, and calls `mt7663_usb_sdio_register_device()`.

Register access wraps vendor requests with the USB control mutex. Bulk memory copy splits writes into `usb->data_len` batches. Suspend requests HIF suspend for firmware-offload devices and stops USB RX/TX. Resume sends a feature-set vendor request, resumes RX, and clears HIF suspend if needed.

## Dependencies
- Includes Linux USB APIs plus `mt7615.h`, `mac.h`, `mcu.h`, and `regs.h`.
- Uses mt76 USB helpers: `__mt76u_init`, `mt76u_alloc_mcu_queue`, `mt76u_alloc_queues`, `mt76u_bulk_msg`, `mt76u_stop_rx`, `mt76u_resume_rx`, and queue deinit.
- Uses shared USB/SDIO helpers from `usb_sdio.c` and USB MCU init/power from `usb_mcu.c`.

## Integration Points
- `mt7663u_mcu_init()` is queued from `mt7663u_init_work()` after registration.
- `mt7663_usb_sdio_register_device()` provides common MT7663 register/device initialization for both USB and SDIO.
- `mt7663_usb_sdio_tx_prepare_skb()` and related callbacks are installed in mt76 driver ops.
- PM integrates with `mt76_connac_mcu_set_hif_suspend()` and firmware-offload detection.

## Risks
- USB device reset during probe can disrupt composite devices or require careful refcount/interface-state handling.
- Vendor register access must hold `usb_ctrl_mtx` to avoid interleaved control transfers.
- Error paths must release queue resources, clear interface data, drop the USB reference, and free the mt76 device.
- Power-state polling uses firmware register bits; wrong interpretation can skip required power-on or restart.

## Test/Build Signals
- Build should produce a USB module driver with firmware declarations.
- Runtime probe should initialize USB queues, register mac80211, and load firmware through queued MCU work.
- Suspend/resume should stop and resume RX/TX without losing the interface, and disconnect should unregister/free exactly once.
