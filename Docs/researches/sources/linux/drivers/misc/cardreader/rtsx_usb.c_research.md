# Research: sources/linux/drivers/misc/cardreader/rtsx_usb.c

## Purpose
This file implements the generic Realtek USB card-reader controller driver. It provides USB transport helpers, register command batching, PPBUF access, clock switching, chip reset/init, card-status polling, MFD child creation for SD/MS functions, and USB power/reset handling.

## Important APIs/data structures
Important exported APIs include `rtsx_usb_transfer_data()`, PPBUF read/write, EP0 register read/write, command queue helpers, response retrieval, card-status polling, register read/write, clock switching, and card-exclusive checks. The central controller object is `struct rtsx_ucr`, which holds USB device/interface pointers, command/response buffers, current SG state, mutex, version/package flags, and current clock.

Local integration data includes `rtsx_usb_cells` for SD and MemoryStick MFD children, `polling_pipe` for selecting control versus bulk status polling, and `rtsx_usb_usb_ids` for supported USB devices.

## Control flow
Probe allocates the controller object and command/response buffers, stores USB IDs, initializes the mutex and chip, sets up an SG timeout timer, registers hotplug MFD child devices, and enables autosuspend support under PM. Chip initialization clears FSM errors, powers SSC, reads hardware version/package/variation flags, and runs reset setup.

Command flow builds packets in `cmd_buf`, sends them on bulk OUT, and optionally reads responses on bulk IN. Data transfer uses either `usb_bulk_msg()` or USB SG helpers guarded by a timeout timer. Clock switching programs SD dividers, SSC depth, optional VPCLK phase reset, and waits for stability. Suspend rejects autosuspend if a card is present or an operation is in progress; reset hooks lock/unlock the device mutex.

## Dependencies
The file depends on Linux USB, MFD, platform-device, mutex, module, and slab APIs, plus `linux/rtsx_usb.h` for Realtek USB structures, packet layout, register definitions, and inline command helpers.

## Integration points
It registers a `usb_driver` and creates child devices named by `DRV_NAME_RTSX_USB_SDMMC` and `DRV_NAME_RTSX_USB_MS`. Child card drivers consume exported GPL symbols for register access, data transfer, clock switching, and status checks. USB core calls probe/disconnect/suspend/resume/reset hooks.

## Risks
The SG timeout path cancels USB SG transfers asynchronously, so timer deletion and status handling must stay consistent. Command buffers are shared controller state protected mostly by child-driver-level serialization, so misuse can corrupt packets. Autosuspend decisions depend on card status reads; failed polling can affect power behavior. Clock programming uses integer divider limits and returns `-EINVAL` for unsupported rates.

## Test/build signals
Build signals include `module_usb_driver(rtsx_usb_driver)`, the USB device table, and exported GPL symbols. Runtime signals include successful binding to USB IDs 0x0bda:0129/0139/0140, MFD child creation, register read/write success, card-status polling over both `polling_pipe` modes, stable clock switching, and clean suspend/resume/reset handling.
