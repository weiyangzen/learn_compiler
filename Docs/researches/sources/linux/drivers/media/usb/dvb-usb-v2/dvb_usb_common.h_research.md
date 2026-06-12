# Research: sources/linux/drivers/media/usb/dvb-usb-v2/dvb_usb_common.h

## Purpose
This header declares common dvb-usb-v2 URB stream helper APIs used by the core and bridge drivers. It is the narrow interface between `dvb_usb_core.c` stream lifecycle code and the lower-level URB implementation.

## Important APIs/data structures
The exported declarations are `usb_urb_initv2()`, `usb_urb_exitv2()`, `usb_urb_submitv2()`, and `usb_urb_killv2()`. All operate on `struct usb_data_stream` and, where needed, `struct usb_data_stream_properties` from `dvb_usb.h`.

## Control Flow
The dvb-usb-v2 core initializes a stream for each adapter, submits URBs when the first demux feed starts, kills URBs when the last feed stops, and exits the stream during adapter teardown. Drivers normally contribute only stream properties through `DVB_USB_STREAM_BULK()` or `DVB_USB_STREAM_ISOC()`.

## Dependencies
It includes only `dvb_usb.h`, so it inherits the USB stream type definitions and endpoint property layout.

## Integration Points
`dvb_usb_core.c` calls these functions from adapter stream init/exit, start-feed, stop-feed, suspend, resume, and reset-resume paths. Concrete drivers integrate indirectly by filling `dvb_usb_adapter_properties.stream`.

## Risks
The header exposes no ownership semantics beyond function names; callers must follow the core ordering of init before submit, kill before exit, and avoid using stream buffers after teardown. Stream reconfiguration is possible through submit-time properties in the core, so buffer sizing must be compatible with any driver's `get_stream_config()` adjustment.

## Test/Build Signals
Compilation validates that stream helper prototypes match core call sites. Runtime validation is visible when adapter initialization allocates stream resources, feed start submits URBs, feed stop kills them, and suspend/resume restarts streaming without transport loss.
