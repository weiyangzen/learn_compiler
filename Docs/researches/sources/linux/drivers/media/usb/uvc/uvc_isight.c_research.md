# Research: sources/linux/drivers/media/usb/uvc/uvc_isight.c

## Purpose
This file handles Apple built-in iSight webcams that mostly follow UVC 1.0 but use a proprietary isochronous packet format. It decodes frame boundaries from iSight-specific headers and copies payload-only packets into UVC buffers.

## Important APIs/data structures
The primary exported function is `uvc_video_decode_isight()`. `isight_decode()` is the packet-level helper. It uses `struct uvc_urb`, `struct uvc_streaming`, `struct uvc_video_queue`, and `struct uvc_buffer`, along with UVC buffer states such as `UVC_BUF_STATE_ACTIVE`, `DONE`, and `ERROR`.

## Control flow
`uvc_video_decode_isight()` iterates all isochronous packet descriptors in an URB, logs packet loss, and repeatedly calls `isight_decode()` for each payload. `isight_decode()` detects proprietary header packets by matching fixed marker bytes at offset 2 or 3. It waits for a header before activating a buffer, treats a new header after data as the start of the next frame, copies non-header payloads into the current buffer, and marks the frame done on overflow or full buffer. When a buffer completes, `uvc_queue_next_buffer()` advances to the next queued buffer; `-EAGAIN` causes the same packet to be reprocessed as the first packet of the next frame.

## Dependencies
The file depends on Linux USB isochronous URB descriptors, memory copy helpers, and UVC queue/buffer definitions from `uvcvideo.h`. Queue advancement depends on `uvc_queue_next_buffer()` from `uvc_queue.c`.

## Integration points
The main UVC video streaming code selects this decoder for devices marked with the built-in iSight quirk in the USB ID table in `uvc_driver.c`. It feeds normal UVC vb2 buffer completion through the shared queue machinery despite the proprietary packet framing.

## Risks
Frame synchronization depends on fixed header markers and optional one-byte prefix handling. Out-of-sync packets are dropped until a header appears. Metadata buffers are accepted in the function signature but not populated here. Overflows complete the frame, so incorrect frame-size negotiation can truncate data.

## Test/build signals
Build signals include linking with UVC queue and video code. Runtime signals include Apple iSight devices streaming frames despite nonstandard payload headers, debug messages for found headers or lost isochronous frames, successful buffer completion, and recovery after packet loss by waiting for the next header.
