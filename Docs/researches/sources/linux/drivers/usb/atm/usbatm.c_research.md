# Research: sources/linux/drivers/usb/atm/usbatm.c

## Purpose
This file is the shared USB ATM/xDSL core used by USB DSL modem mini-drivers. It owns USB URB pools, ATM device registration, AAL5 segmentation/reassembly, VCC tracking, transmit queues, receive processing, heavy initialization threading, and disconnect teardown.

## Important APIs and Data Structures
`struct usbatm_vcc_data` maps a VPI/VCI to an ATM VCC and receive SAR buffer. `struct usbatm_control` stores per-SKB ATM metadata, original length, and CRC in `skb->cb`. The exported APIs are `usbatm_usb_probe()` and `usbatm_usb_disconnect()`. `usbatm_atm_devops` provides ATM callbacks for open, close, ioctl, send, proc read, and device close. Module parameters set RX/TX URB counts and buffer sizes.

## Control Flow
`usbatm_usb_probe()` allocates an instance sized for RX and TX URBs, lets the mini-driver bind, initializes channels/tasklets/timers, selects bulk or isochronous RX, allocates URBs and buffers, then either starts heavy init in a kthread or immediately registers the ATM device. ATM init registers `atm_dev`, calls mini-driver `atm_start()`, stores `dev_data`, and submits RX URBs. RX completions queue URBs and schedule a tasklet that extracts ATM cells and reassembles AAL5 PDUs. TX path queues SKBs, writes ATM cells with AAL5 trailers and CRCs into URBs, and submits them. Disconnect stops heavy init, releases VCCs, kills URBs/timers/tasklets, calls mini-driver stop/unbind, frees buffers, deregisters ATM, and drops references.

## Dependencies
The file depends on USB core, ATM core, CRC32, SKB APIs, tasklets, timers, completions, kthreads, and mini-driver callbacks from `usbatm.h`.

## Integration Points
Mini-drivers call the exported probe/disconnect helpers and fill `struct usbatm_driver`. ATM userspace interacts through the registered ATM device, while USB transfer details stay inside this core.

## Risks
Concurrency spans URB completion, tasklets, timers, ATM callbacks, heavy-init thread, and disconnect. Userspace-visible VCC teardown must coordinate with queued SKBs and current transmit SKB. AAL5 parsing relies on correct cell padding/stride from mini-drivers. Buffer module parameters are validated only at module init.

## Test and Build Signals
Build coverage requires `USB_ATM`, ATM, USB, CRC32, and SKB support. Runtime tests should cover mini-driver bind failure cleanup, heavy-init success/failure, AAL5 CRC rejection, partial-cell buffering, VCC open/close races, URB submission throttling, and disconnect while traffic is active.
