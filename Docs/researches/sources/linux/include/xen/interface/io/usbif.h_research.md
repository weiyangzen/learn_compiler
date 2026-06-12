# Research: sources/linux/include/xen/interface/io/usbif.h

## Purpose
This header defines the Xen pvUSB frontend/backend ABI. It models a virtual USB host connector with separate rings for USB request blocks and connection events, plus XenStore transport parameters and pipe bitfield helpers.

## Important APIs/Data Structures
Version values are `enum xenusb_spec_version`. Pipe masks/helpers encode port, unlink flag, direction, device address, endpoint, and pipe type. Request segmentation uses `struct xenusb_request_segment`. URB packets are `xenusb_urb_request` and `xenusb_urb_response`, with transfer-type union data for control, isochronous, interrupt, and unlink requests. Status values include `XENUSB_STATUS_*`. Connection packets are `xenusb_conn_request` and `xenusb_conn_response`, with speed values `XENUSB_SPEED_*`. `DEFINE_RING_TYPES` creates `xenusb_urb` and `xenusb_conn` rings and ring-size constants.

## Control Flow
Frontend publishes an event channel plus grant references for `urb-ring` and `conn-ring`. It posts dummy connection requests so backend can return plug/unplug events. It posts URB requests with pipe encoding, transfer flags, buffer length, type-specific fields, and grant-backed segments. Backend performs USB work and returns status, actual length, and ISO error information. Unlink requests cancel a prior request ID.

## Dependencies
It includes `ring.h` and `grant_table.h`. It also references the `protocol` XenStore node using `XEN_IO_PROTO_ABI_*` strings from `protocols.h`.

## Integration Points
It integrates with XenStore backend identification (`num-ports`, `usb-ver`, `port/N`), grant-table buffer sharing, event channels, and guest USB core abstractions.

## Risks
Pipe bitfields must be encoded exactly, especially request type and device/endpoint shifts. Maximum ports are 31 and maximum data segments are 16. The protocol supports USB 1.1/2.0, while USB 3.0 is enumerated as not supported yet. Unlink handling must match request IDs.

## Test/Build Signals
Build signals include ring size constants and helper macro compilation. Runtime tests should cover plug/unplug events, control/bulk/interrupt/ISO URBs, short-transfer flags, segmented buffers, unlink requests, and ABI protocol negotiation.
