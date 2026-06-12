# Research: sources/linux/drivers/media/usb/dvb-usb/usb-urb.c

## Purpose
`usb-urb.c` provides the DVB USB library's generic bulk and isochronous URB setup, submission, completion, and teardown logic for transport-stream data.

## Important APIs/Data Structures
The exported functions are `usb_urb_init()`, `usb_urb_submit()`, `usb_urb_kill()`, and `usb_urb_exit()`. Internal helpers allocate/free coherent buffers and initialize bulk or isochronous URBs. The central data structure is `struct usb_data_stream` from `dvb-usb.h`.

## Control Flow
`usb_urb_init()` copies stream properties, clears halt on the endpoint, validates a data callback, then dispatches to bulk or isochronous initialization. Completion checks URB status, forwards valid bulk payloads or individual isochronous frames to `stream->complete()`, resets isochronous frame metadata, and resubmits the URB atomically. Teardown kills submitted URBs, frees URBs, then frees coherent buffers.

## Dependencies
The file includes `dvb-usb-common.h`, which supplies framework logging/debug helpers, USB definitions, and `usb_data_stream` declarations.

## Integration Points
Device property tables specify `usb_data_stream_properties` for each frontend. DVB USB core code initializes these streams and supplies the `complete` callback that feeds demuxing.

## Risks
Completion unconditionally attempts resubmit after handled statuses; persistent endpoint errors can loop with logs. `usb_clear_halt()` uses `usb_rcvbulkpipe()` even before switching on transfer type, which is harmless for bulk but notable for isochronous properties. Allocation cleanup must handle partially initialized URB lists correctly.

## Test/Build Signals
Build validates exported library symbols for DVB USB core users. Runtime signals include successful buffer allocation, URB submission counts, repeated completion callbacks, and clean `usb_urb_exit()` without leaks or use-after-free during disconnect.
