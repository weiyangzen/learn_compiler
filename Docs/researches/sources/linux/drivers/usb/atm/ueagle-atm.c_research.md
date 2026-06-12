# Research: sources/linux/drivers/usb/atm/ueagle-atm.c

## Purpose
This file implements the ADI 930 and Eagle USB ADSL modem driver on top of `usbatm`. It handles pre-firmware devices, post-firmware ATM operation, DSP page loading, CMV configuration, line monitoring, sysfs statistics, and many vendor/product variants.

## Important APIs and Data Structures
`struct uea_softc` is the central state object: it stores USB and `usbatm` pointers, modem index, chip/annex metadata, boot/reset flags, a wait queue, management thread, CMV acknowledgement state, DSP firmware, interrupt URB, generation-specific function pointers, and PHY statistics. Packed structures describe CMV formats, interrupt packets, DSP page/block formats, and firmware CMV files. Module parameters control debug, altsetting, synchronization waiting, CMV file override, and annex selection.

## Control Flow
USB probe resets the device and distinguishes pre-firmware from post-firmware IDs. Pre-firmware devices start asynchronous firmware upload and return. Post-firmware devices enter `usbatm_usb_probe()`. Bind claims upstream and downstream interfaces, chooses annex and optional isochronous mode, initializes `uea_softc`, and calls `uea_boot()`. Boot chooses Eagle I/ADI or Eagle IV handlers, creates the interrupt URB and management thread, and defers thread start until `usbatm` initialization completes. The thread repeatedly resets/boots the modem, loads DSP pages on interrupt requests, sends CMVs, polls statistics, and updates ATM signal/rate. Disconnect only performs full `usbatm` teardown from interface 0.

## Dependencies
The driver depends on USB core, firmware loader, CRC32, kthreads, freezer-aware waits, workqueues, `usbatm`, ATM, sysfs groups, and generation-specific firmware files under `ueagle-atm/`.

## Integration Points
`uea_usbatm_driver` supplies endpoints and callbacks to `usbatm`. The USB driver `ueagle-atm` exposes many `stat_*` sysfs files, calls `atm_dev_signal_change()`, and uses `MODULE_FIRMWARE()` to declare required USB, DSP, FPGA, and CMV firmware.

## Risks
The state machine is complex: interrupt callbacks, work item DSP loading, and the kthread share CMV acknowledgement and reset state. `wake_up_cmv_ack()` uses `BUG_ON(sc->cmv_ack)`, so duplicate acknowledgements are fatal. Firmware format validation reduces but does not remove risk from malformed files. Multi-interface claim/release and `modem_index` parameter indexing require careful disconnect behavior.

## Test and Build Signals
Build coverage requires `USB_UEAGLEATM`, `USB_ATM`, firmware loader, CRC32, and ATM. Runtime signals include successful pre-firmware re-enumeration, post-firmware bind, DSP/CMV loading for both Eagle I-style and Eagle IV-style devices, sysfs stat updates, optional sync-wait behavior, line signal changes, and disconnect during active boot or polling.
