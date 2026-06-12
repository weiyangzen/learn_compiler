# Research: sources/linux/drivers/usb/atm/usbatm.h

## Purpose
This header defines the public mini-driver contract and shared data structures for the USB ATM/xDSL core. It is included by `usbatm.c` and all USB DSL modem mini-drivers in this directory.

## Important APIs and Data Structures
`struct usbatm_driver` is the central mini-driver interface. It provides `bind`, `heavy_init`, `unbind`, `atm_start`, and `atm_stop` callbacks, endpoint numbers, and RX/TX padding. Flags such as `UDSL_SKIP_HEAVY_INIT`, `UDSL_USE_ISOC`, and `UDSL_IGNORE_EILSEQ` let mini-drivers alter core behavior. `struct usbatm_channel` describes a USB transfer channel with endpoint, stride, buffer size, packet size, spinlock, URB list, tasklet, and retry timer. `struct usbatm_data` contains public mini-driver fields plus private refcounting, serialization, ATM/VCC state, channels, queues, SAR buffers, and flexible URB storage.

## Control Flow
The callback order documented in the header is `bind`, optional `heavy_init`, `atm_start`, normal operation, `atm_stop`, and `unbind`. Mini-drivers call `usbatm_usb_probe()` from USB probe and use `usbatm_usb_disconnect()` from disconnect. `to_usbatm_driver_data()` safely retrieves mini-driver private data from a USB interface unless disconnect has already cleared it.

## Dependencies
The header depends on ATM, ATM device APIs, completions, device model, krefs, lists, USB core, mutexes, and ratelimit support. It also defines logging macros that bridge USB device logs and ATM device logs.

## Integration Points
Every mini-driver in this directory implements a `struct usbatm_driver` and stores private state in `usbatm_data.driver_data`. The core consumes the endpoint and padding fields to build USB pipes and ATM cell strides.

## Risks
The header marks many `struct usbatm_data` fields private, but C cannot enforce that boundary. Incorrect endpoint or padding values corrupt cell parsing. Callback order assumptions are central to safe resource ownership.

## Test and Build Signals
Header changes should be validated by building all USB ATM mini-drivers. Runtime signals include correct callback ordering, safe `to_usbatm_driver_data()` behavior after disconnect, and data-path correctness for both bulk and isochronous mini-drivers.
