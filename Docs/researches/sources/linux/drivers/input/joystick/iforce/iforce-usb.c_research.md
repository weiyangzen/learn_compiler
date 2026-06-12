# Research: sources/linux/drivers/input/joystick/iforce/iforce-usb.c

## Purpose
This file implements the USB transport for I-Force joysticks and wheels. It probes supported USB IDs, sets up interrupt IN/OUT URBs, performs control-message ID queries, and bridges packets to the shared I-Force core.

## Important APIs/data structures
`struct iforce_usb` embeds `struct iforce` and stores the USB device/interface, interrupt URBs, and cacheline-aligned input/output buffers. `iforce_usb_xport_ops` implements the common transport callbacks. `iforce_usb_ids[]` lists supported USB vendor/product pairs.

## Control flow
`iforce_usb_probe()` validates one interrupt IN and one interrupt OUT endpoint, allocates state/URBs, fills URBs, calls `iforce_init_device()`, and stores interface data. `iforce_usb_start_io()` submits the interrupt IN URB. `iforce_usb_irq()` decodes inbound packets and resubmits the IN URB. `iforce_usb_xmit()` and completion `iforce_usb_out()` drain the common transmit circular buffer through interrupt OUT URBs.

## Dependencies
The file depends on the USB core, shared iforce common module, interrupt endpoints, control transfers, URB lifetime rules, and input registration through `iforce_init_device()`.

## Integration points
It registers a USB driver named `iforce`. The transport provides `BUS_USB` devices to the common initializer and receives FF/input packet handling from common code. USB device IDs integrate with modalias/module autoload.

## Risks
Probe assumes endpoint 0 is interrupt IN and endpoint 1 is interrupt OUT after checking descriptors, rather than searching arbitrary order. Disconnect unregisters input and frees URBs; active open/close paths rely on input unregister and URB kill behavior from common close/USB stop. Control query response validation only checks first byte equals requested ID.

## Test/build signals
Build under `CONFIG_JOYSTICK_IFORCE_USB` with USB support. Runtime tests should verify probe endpoint validation, ID query control messages, URB resubmission after inbound packets, transmit queue wrap/drain, and clean disconnect while opened.
