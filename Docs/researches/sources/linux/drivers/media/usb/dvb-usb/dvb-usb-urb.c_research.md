# Research: sources/linux/drivers/media/usb/dvb-usb/dvb-usb-urb.c

## Purpose
This file provides generic USB bulk control helpers and adapter transport-stream URB setup for the dvb-usb library. It bridges USB data stream completions into DVB software demux filtering.

## Important APIs/Data Structures
- `dvb_usb_generic_rw` sends a control buffer over the configured generic bulk endpoint and optionally reads a response.
- `dvb_usb_generic_write` is a write-only wrapper around `dvb_usb_generic_rw`.
- Completion handlers `dvb_usb_data_complete`, `dvb_usb_data_complete_204`, and `dvb_usb_data_complete_raw` feed data into `dvb_dmx_swfilter`, `dvb_dmx_swfilter_204`, or `dvb_dmx_swfilter_raw`.
- `dvb_usb_adapter_stream_init` configures each frontend's `usb_data_stream` and selects a completion handler from frontend caps.
- `dvb_usb_adapter_stream_exit` releases stream resources.

## Control Flow
Device-specific control code calls `dvb_usb_generic_rw` or `dvb_usb_generic_write`; the helper validates arguments, locks `d->usb_mutex`, sends a bulk message, optionally sleeps, receives a response from either the response endpoint or the same endpoint, logs buffers when debug is enabled, and unlocks. Adapter stream initialization runs during common adapter setup, assigns USB device, completion callback, user private pointer, and calls `usb_urb_init`. Feed start later submits the initialized stream; URB completions call the selected handler and push data into the demux only when feeds are active and DVB state is registered.

## Dependencies
The file includes `dvb-usb-common.h` and depends on Linux USB bulk APIs, the lower-level `usb_data_stream` helper implementation, DVB demux software filter APIs, and frontend capability flags.

## Integration Points
Most device drivers in this subset use the generic read/write helper for firmware control protocols. `dvb-usb-init.c` calls stream init/exit, while `dvb-usb-dvb.c` submits and kills streams around feed activity.

## Risks
The generic control endpoint must be nonzero in device properties or calls fail. `dvb_usb_generic_rw` returns `-1` for short writes rather than a standard errno. URB completion filtering is gated by `feedcount` and adapter state; incorrect feed accounting drops data. Completion type must match stream packet format, especially 188-byte TS, 204-byte TS, or raw payload devices.

## Test/Build Signals
Build should export generic read/write helpers. Runtime validation includes successful control transfers, serialized USB access, stream URB initialization for all frontends, correct demux data under normal/204/raw modes, no data after feed stop, and clean URB teardown on disconnect.
