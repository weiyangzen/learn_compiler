# Research: sources/linux/drivers/net/wireless/zydas/zd1211rw/zd_usb.c

## Purpose
`zd_usb.c` is the USB bus driver and transport layer for ZD1211RW devices. It owns USB ID matching, firmware upload, installer-media eject, USB probe/disconnect/reset/resume, interrupt/RX/TX URB management, register read/write protocol, RF write protocol, workqueue creation, and module registration.

## Important APIs and Data Structures
Public APIs include `zd_usb_init()`, `zd_usb_clear()`, `zd_usb_init_hw()`, `zd_usb_enable_int()`, `zd_usb_disable_int()`, `zd_usb_enable_rx()`, `zd_usb_disable_rx()`, `zd_usb_enable_tx()`, `zd_usb_disable_tx()`, `zd_usb_tx()`, `zd_usb_ioread16v()`, `zd_usb_iowrite16v[_async*]()`, `zd_usb_rfwrite()`, `zd_usb_read_fw()`, and `zd_usb_scnprint_id()`. Static state includes `usb_ids`, `struct usb_driver driver`, and global `zd_workqueue`.

## Control Flow
Probe resets the USB device, allocates mac80211 hardware, marks ZD1211B type from `driver_info`, reads the MAC address through the pre-firmware path, and registers with mac80211. `zd_usb_init_hw()` uploads firmware (`ub`, optional `ur`, then `uphr`), resets configuration, and calls MAC/chip initialization. Interrupt URBs dispatch register-read completions, retry-failure status, and hardware interrupt work. RX keeps five bulk URBs active, reconstructs split USB packets, handles multi-frame length trailers, and calls `zd_mac_rx()`. TX submits bulk URBs, tracks queue pressure, reports transfer completion to MAC, and has a watchdog reset path. Register reads use an EP_REGS_OUT request plus interrupt completion; writes are batched through anchored async URBs.

## Dependencies
It depends on Linux USB, firmware loader, workqueue, sk_buff, and mac80211 APIs. Local dependencies are `zd_usb.h` for protocol structures, `zd_mac.h` for callbacks and RX/TX formats, and `zd_def.h` for debug helpers.

## Integration Points
`zd_chip.c` uses the register/RF/firmware-read transport. `zd_mac.c` receives RX packets, retry-failure interrupts, and TX completion notifications from this file. Module init creates the shared single-thread workqueue used by MAC and USB watchdog/idle work.

## Risks
Firmware upload and version mismatch handling are device-sensitive. Read-register completion can be overridden by other interrupts and has retry logic, so timing changes may break register I/O. RX fragmentation logic depends on USB packet-size residue rules. TX queue accounting must stay synchronized with anchored URBs and submitted SKBs. The current snapshot has a clear build issue in `upload_firmware()`: `u16 fw_bcdDevice;` is declared twice in the same scope.

## Test/Build Signals
Build signals include USB/module compilation and firmware declaration checks. Runtime signals include probe with known ZD1211/ZD1211B IDs, successful firmware load, `ieee80211_register_hw()` success, stable register reads/writes, RX/TX under load without watchdog resets, suspend/reset recovery, and installer-device eject behavior for `DEVICE_INSTALLER` IDs.
