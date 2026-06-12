# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/usb.c

## Purpose
This file implements the brcmfmac USB bus backend. It owns USB device probing, endpoint discovery, firmware download through the Broadcom bootloader protocol, runtime bulk/control transfers, suspend/resume handling, and registration of the Linux `usb_driver`.

## Important APIs/Data Structures
The central private state is `struct brcmf_usbdev_info`, whose first field is the public `struct brcmf_usbdev` from `usb.h`. It stores queues of `struct brcmf_usbreq`, USB pipes, URBs, firmware image metadata, boot control requests, wait queues, flow-control thresholds, and module settings. Firmware download uses little-endian `struct trx_header_le`, `struct rdl_state_le`, and `struct bootrom_id_le`. The exported module entry points are `brcmf_usb_register()` and `brcmf_usb_exit()`. Runtime bus callbacks are grouped in `brcmf_usb_bus_ops`: `preinit`, `stop`, `txdata`, `txctl`, `rxctl`, and `get_blob`.

## Control Flow
`brcmf_usb_probe()` validates the matching USB interface, finds bulk IN/OUT endpoints, initializes `devinfo`, and calls `brcmf_usb_probe_cb()`. Probe callback allocates bus queues and URBs, creates the shared `brcmf_bus`, asks whether firmware download is needed with `brcmf_usb_dlneeded()`, and either attaches directly or asynchronously requests firmware. `brcmf_usb_probe_phase2()` validates the TRX image, downloads it with `brcmf_usb_fw_download()`, then calls `brcmf_alloc()` and `brcmf_attach()`. Runtime TX dequeues a free request, submits a bulk URB, and uses completion to return the request and unblock BCDC flow control. Runtime RX pre-posts URBs, hands completed SKBs to `brcmf_rx_frame()`, and immediately refills. Control packets serialize on `ctl_op`, submit a control URB, and wait on `ioctl_resp_wait`.

## Dependencies
It depends on the Linux USB, firmware, completion, wait queue, and PM-autosuspend APIs. Driver-internal dependencies include `bus.h`, `firmware.h`, `core.h`, `common.h`, `bcdc.h`, Broadcom chip IDs, BCDC protocol callbacks, and brcmf debug/logging.

## Integration Points
The file registers device IDs for Broadcom, Linksys, Cypress, and LG USB products and maps chip IDs to firmware names. It connects USB transport to the common brcmfmac core through `struct brcmf_bus`, `brcmf_bus_change_state()`, `brcmf_attach()`, `brcmf_detach()`, and BCDC TX/RX/flow-control callbacks. PM hooks coordinate USB suspend, resume, and reset-resume with firmware reload.

## Risks
Probe and firmware loading are asynchronous, so disconnect races are mitigated with `dev_init_done`; changes must preserve that lifetime discipline. Queue counters and request lists are protected by spinlocks, but URB completion paths run in atomic context and cannot sleep. Bootloader commands have fixed timeouts and endian-sensitive structures. Flow-control thresholds depend on queue sizes. Reset-resume reuses firmware request paths and can fail if state assumptions diverge from normal probe.

## Test/Build Signals
Build coverage comes from `CONFIG_BRCMFMAC` with USB support and the USB ID table. Useful runtime signals are `brcmf_dbg(USB)` logs, firmware request success, attach completion, control timeout errors, URB submit failures, and suspend/resume behavior. Hardware validation needs USB dongles for firmware-needed and already-running paths, TX/RX traffic, control ioctls, disconnect during firmware load, and reset-resume.
