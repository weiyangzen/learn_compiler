# Research: sources/linux/drivers/media/usb/dvb-usb-v2/dvb_usb_urb.c

## Purpose
This file provides generic bulk control read/write helpers for dvb-usb-v2 drivers whose firmware protocol uses a write packet followed by an optional response packet.

## Important APIs/data structures
The internal primitive is `dvb_usb_v2_generic_io()`. Exported wrappers are `dvb_usbv2_generic_rw()`, `dvb_usbv2_generic_write()`, `dvb_usbv2_generic_rw_locked()`, and `dvb_usbv2_generic_write_locked()`. They operate on `struct dvb_usb_device` and use endpoint fields from `dvb_usb_device_properties`.

## Control Flow
Unlocked wrappers take `d->usb_mutex`, call the internal helper, and release the mutex. Locked variants assume the caller already owns the lock. The helper validates write buffer and configured bulk endpoints, sends the write packet to `generic_bulk_ctrl_endpoint`, optionally sleeps for `generic_bulk_ctrl_delay`, then receives from `generic_bulk_ctrl_endpoint_response`.

## Dependencies
The file includes `dvb_usb_common.h`, using `dvb_usb.h` types and USB bulk APIs. It depends on concrete drivers setting generic bulk endpoint properties correctly.

## Integration Points
Drivers such as Anysee and DVBSky use these helpers to implement their bridge command protocols with private buffering and sequence handling. AF9035 also uses the locked variant inside its checksum-framed command helper.

## Risks
The helper returns `-EINVAL` when write buffers or endpoints are missing. It checks write `actual_length` but not read length equivalence, so callers must validate protocol status and payload shape. Locked variants can deadlock if called without clear mutex ownership conventions, while unlocked variants may be insufficient for drivers that need multi-step command sequences under one lock.

## Test/Build Signals
Build signals are symbol exports consumed by drivers. Runtime signals include debug dumps of outgoing and incoming bulk payloads, write-length mismatch errors, endpoint configuration failures, and successful control exchanges during device probe, I2C transfers, streaming control, and RC polling.
