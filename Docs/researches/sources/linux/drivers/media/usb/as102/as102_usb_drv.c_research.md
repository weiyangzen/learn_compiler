# Research: sources/linux/drivers/media/usb/as102/as102_usb_drv.c

## Purpose
This file implements the AS102 USB transport. It probes supported USB IDs, registers a USB class device, allocates streaming URBs, implements AS10x command transport, and feeds received TS data into the DVB demux.

## Important APIs/data structures
Important objects include `as102_usb_driver`, `as102_usb_id_table`, the matching `as102_device_names` and `as102_elna_cfg` arrays, `as102_usb_class_driver`, and `as102_priv_ops`. Transport functions include `as102_usb_xfer_cmd()`, `as102_send_ep1()`, `as102_read_ep2()`, `as102_submit_urb_stream()`, and `as102_urb_stream_irq()`.

## Control flow
Probe allocates `struct as102_dev_t`, chooses name/eLNA configuration from the matched ID, initializes bus command pointers, registers the USB class device, allocates coherent streaming memory and URBs, then calls `as102_dvb_register()`. Stream start submits all URBs on endpoint 2. Completion pushes `urb->transfer_buffer` into `dvb_dmx_swfilter()` and resubmits while streaming is active. Disconnect unregisters DVB, frees buffers, deregisters the class device, and drops the kref.

## Dependencies
It depends on USB core, DVB demux state from `as102_drv.c`, firmware upload packet transport, and AS10x command structs.

## Integration points
The `as102_priv_ops` table is the low-level bus backend used by command and firmware code. The file also provides the externally referenced `as102_usb_driver`.

## Risks
The device-name and eLNA arrays must stay aligned with the USB ID table. URB completion resubmits based on `as102_dev->streaming`, so feed reference count corruption can leave URBs running or stopped incorrectly. Disconnect assumes DVB registration succeeded.

## Test/build signals
Runtime signals include USB ID match, class node registration under `aton2-%d`, allocated stream buffers, successful DVB registration, and demux input on active feeds. Short control/bulk transfers should be treated as failures.
