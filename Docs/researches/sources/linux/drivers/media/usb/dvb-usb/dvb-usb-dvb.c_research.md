# Research: sources/linux/drivers/media/usb/dvb-usb/dvb-usb-dvb.c

## Purpose
This file implements DVB-core integration for dvb-usb adapters. It registers DVB adapters, demuxes, dmxdev, DVB network devices, media-controller objects, frontends, tuner callbacks, frontend power wrappers, and feed start/stop handling.

## Important APIs/Data Structures
- `dvb_usb_ctrl_feed` is the central feed-count, PID-filter, stream-control, and URB submit/kill path.
- `dvb_usb_adapter_dvb_init` and `dvb_usb_adapter_dvb_exit` register/unregister DVB adapter, demux, dmxdev, DVB net, and optional media controller resources.
- `dvb_usb_adapter_frontend_init` and `dvb_usb_adapter_frontend_exit` attach/register and unregister/detach frontends.
- `dvb_usb_fe_wakeup` and `dvb_usb_fe_sleep` wrap frontend `.init`/`.sleep` to coordinate device power and active frontend selection.
- Optional media-controller helpers are compiled under `CONFIG_MEDIA_CONTROLLER_DVB`.

## Control Flow
Adapter DVB initialization registers the adapter, initializes media-controller support, reads MAC address if provided, sizes the demux filter table from frontend feed limits, and registers demux/device/network layers. Frontend initialization loops over frontend slots, calls driver-provided frontend attach, wraps init/sleep callbacks, registers each frontend, attaches tuners, then creates and registers the media graph. Feed start/stop updates `adap->feedcount`, stops streaming when the last feed goes away, programs PID filters when enabled, starts streaming on the first feed, and submits or kills URBs.

## Dependencies
The file includes `dvb-usb-common.h` and `media-device.h`. It depends on Linux DVB core APIs (`dvb_register_adapter`, `dvb_dmx_init`, `dvb_register_frontend`, etc.), common dvb-usb power and URB helpers, and device property callbacks supplied by individual drivers.

## Integration Points
This is the bridge between USB device-specific property callbacks and the Linux DVB userspace-facing API. Device drivers influence behavior through `struct dvb_usb_adapter_properties` and per-frontend callbacks such as `streaming_ctrl`, `pid_filter`, `pid_filter_ctrl`, `frontend_attach`, and `tuner_attach`.

## Risks
Feed-count transitions must stay balanced; negative counts or missed URB kills can produce streaming leaks or stopped playback. The file returns success when nonzero frontend indices fail after earlier frontends registered, so callers must handle partial frontend availability. Frontend init/sleep wrappers replace driver ops and must preserve original callbacks correctly. A duplicated `if (adap->state & DVB_USB_ADAP_STATE_DVB)` appears in `dvb_usb_adapter_dvb_exit`, which is harmless but suspicious.

## Test/Build Signals
Build should succeed with and without media-controller support. Runtime validation includes DVB adapter creation, demux filter counts matching PID-filter capabilities, frontend registration, tuner attach, feed start/stop under multiple PIDs, URB submission/kill, media graph creation, power transitions on frontend init/sleep, and clean disconnect.
