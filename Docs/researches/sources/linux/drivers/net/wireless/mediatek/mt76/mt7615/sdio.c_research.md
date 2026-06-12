# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7615/sdio.c

## Purpose
`sdio.c` is the MT7663 SDIO bus driver. It matches SDIO devices, allocates and initializes mt76/MT7615 state, parses SDIO interrupt mailboxes, wires SDIO queues/workers to the shared USB/SDIO registration path, and implements SDIO suspend/resume ownership transitions.

## Important APIs/Data Structures
- `mt7663s_table[]` matches MediaTek SDIO device id `0x7603`.
- `mt7663s_txrx_worker()` wraps the generic `mt76s_txrx_worker()` with Connac PM reference handling.
- `mt7663s_init_work()` initializes the SDIO MCU path, then runs common `mt7615_init_work()`.
- `mt7663s_parse_intr()` reads `MCR_WHISR` into `struct mt7663s_intr` and copies fields into `struct mt76s_intr`.
- `mt7663s_probe()` allocates the device, initializes SDIO host/queues/workers, and calls `mt7663_usb_sdio_register_device()`.
- `mt7663s_suspend()` and `mt7663s_resume()` handle HIF suspend, host keep-power, firmware/driver ownership, and SDIO workers.

## Control Flow
Probe copies the shared MT7615 mac80211 ops, allocates private MT7615 device state with SDIO-specific mt76 driver ops, initializes `mcu_work`, selects `mt7663_usb_sdio_reg_map`, stores driver data, initializes the SDIO bus, initializes hardware mode, reads chip revision, installs interrupt parsing storage, allocates RX/TX resources, starts the SDIO TX/RX worker with FIFO scheduling, and enters the shared USB/SDIO registration flow.

The TX/RX worker checks PM state before doing SDIO I/O. If the device is asleep it queues wake work and exits. Otherwise it processes SDIO TX/RX and drops the PM reference afterward.

Suspend optionally requests firmware HIF suspend, sets MMC keep-power, transfers ownership to firmware, disables all SDIO workers, clears stats-reading state, and flushes TX status. Resume reenables workers, takes driver ownership, and clears HIF suspend if appropriate.

## Dependencies
- Includes Linux MMC/SDIO APIs, `../sdio.h`, `mt7615.h`, `mac.h`, and `mcu.h`.
- Uses shared USB/SDIO helpers from `usb_sdio.c` and SDIO MCU init from `sdio_mcu.c`.
- Relies on `struct mt7663s_intr` from `mt7615.h`.

## Integration Points
- `mt76s_init()`, `mt76s_hw_init()`, `mt76s_alloc_rx_queue()`, and `mt76s_alloc_tx()` provide the generic mt76 SDIO transport.
- `mt7663_usb_sdio_register_device()` handles common MT7663 USB/SDIO hardware registration.
- PM integrates with `mt7615_mcu_set_fw_ctrl()`, `mt7615_mcu_set_drv_ctrl()`, and `mt76_connac_mcu_set_hif_suspend()`.

## Risks
- SDIO host claiming around interrupt reads must be balanced; failures propagate directly to interrupt handling.
- Worker PM references can stall traffic if wake work does not clear `MT76_STATE_PM`.
- Suspend disables `stat_worker` but resume reenables `txrx_worker`, `status_worker`, and `net_worker`; stats worker behavior depends on broader mt76 lifecycle.
- Shared USB/SDIO TX callbacks must match SDIO headroom and padding expectations.

## Test/Build Signals
- Build requires SDIO/MMC support and should register a module SDIO driver.
- Runtime probe should allocate SDIO queues, run the `sdio-txrx` worker, and register mac80211.
- Suspend/resume testing should confirm MMC keep-power, firmware ownership transitions, worker restart, and post-resume RX/TX traffic.
