# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x2/usb.c

## Purpose
This file is the USB driver entry point for MT76x2U devices. It declares the USB ID table, binds/unbinds USB interfaces to `mt76x02_dev`, wires the device into mt76/mac80211 operations, handles suspend/resume, and registers module metadata and firmware requirements.

## Important APIs/data structures
- `mt76x2u_device_table[]` lists supported vendor/product IDs.
- `mt76x2u_probe()` allocates the mt76 device, initializes USB transport, verifies ASIC identity, and calls `mt76x2u_register_device()`.
- `mt76x2u_disconnect()` unregisters mac80211 hardware and releases USB/device resources.
- `mt76x2u_suspend()` stops USB RX; `mt76x2u_resume()` resumes RX and reinitializes hardware.
- `mt76x2u_driver` is the `struct usb_driver` registered by `module_usb_driver()`.
- The local `mt76_driver_ops` passed to `mt76_alloc_device()` maps mt76 core callbacks to MT76x02 USB/common handlers.

## Control flow
Probe allocates `struct mt76_dev` with `mt76x2u_ops`, obtains a USB device reference, resets the USB device, stores interface data, initializes MCU/USB transport, reads `MT_ASIC_VERSION`, rejects non-MT76x2 ASICs, then registers the full wireless device. Error flow tears down queues, frees the device, clears interface data, and drops the USB reference. Disconnect marks the PHY removed, unregisters mac80211, calls MT76x2U cleanup, frees the mt76 device, and releases the USB reference. Resume restarts USB RX before reinitializing hardware; failures go through cleanup.

## Dependencies
It includes Linux USB/module headers indirectly via `linux/kernel.h` and `linux/module.h`, plus `../mt76x02_usb.h` and `mt76x2u.h`. It depends on mt76 allocation and USB helpers (`mt76_alloc_device`, `mt76u_init`, `mt76u_resume_rx`, `mt76u_stop_rx`), MT76x02 callbacks, ASIC detection (`is_mt76x2`), and firmware names `MT7662_FIRMWARE` and `MT7662_ROM_PATCH`.

## Integration points
The `usb_driver` object is the kernel USB bus integration point. The `mt76_driver_ops` table connects RX/TX, station, survey, channel, and power-save behavior to mt76/mac80211. `mt76x2u_ops` from `usb_main.c` supplies the mac80211-facing operations used during allocation.

## Risks
USB reset in probe can disrupt unusual devices or hubs, but the driver expects a clean state. Probe failure must keep USB references balanced; missing cleanup would leak references or queues. Resume reinitializes hardware after RX resumes, so failed firmware or MAC init must leave the device stopped cleanly. Unsupported ASIC revisions are rejected only after USB transport is initialized.

## Test/build signals
Build signals are successful compilation of the `mt76x2u` USB module and correct symbol resolution for `mt76x2u_ops` and registration helpers. Runtime signals include matching listed USB IDs, `ASIC revision` logs, firmware declarations visible to modinfo, successful suspend/resume, and clean disconnect without use-after-free or lingering queues.
