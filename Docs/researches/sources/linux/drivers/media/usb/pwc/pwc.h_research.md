# Research: sources/linux/drivers/media/usb/pwc/pwc.h

## Purpose
Shared internal header for the Philips/Logitech PWC USB webcam driver. It centralizes device limits, debug helpers, USB control request identifiers, frame sizing constants, codec-family predicates, and the common state structures used by the PWC capture, control, decompression, and input paths.

## Important APIs/Data Structures
- `struct pwc_raw_frame` describes the compressed camera payload header and flexible raw frame storage passed to decompression.
- `struct pwc_frame_buf` wraps a `vb2_v4l2_buffer`, list linkage, data pointer, and fill count for queued capture buffers.
- `struct pwc_device` is the driver nexus: `video_device`, `v4l2_device`, `vb2_queue`, queued buffer list, USB device pointer, isochronous URBs, current format, decompressor-private union, input-button state, and many V4L2 controls.
- Exported internal APIs include `pwc_construct`, `pwc_set_video_mode`, `pwc_get_fps`, USB u8/s8/u16 control helpers, `pwc_init_controls`, and `pwc_decompress`.

## Control Flow
The header has no executable flow, but it defines the state machine used by source files that probe a USB camera, configure video mode, queue vb2 buffers, receive isochronous packets into `fill_buf`, optionally decompress codec1/2/3 frames, and expose controls through V4L2.

## Dependencies
Depends on Linux USB, locking, input, V4L2 core, V4L2 controls/events, videobuf2 V4L2/vmalloc, and local decompressor headers `pwc-dec1.h` and `pwc-dec23.h`. Optional input-device members depend on `CONFIG_USB_PWC_INPUT_EVDEV`.

## Integration Points
The structures are consumed across the PWC driver implementation: USB probe/URB code uses endpoint and URB fields, V4L2 file/ioctl code uses `vdev`, `v4l2_dev`, and `vb_queue`, control code uses cached control members, and decompression code uses the codec-family fields and private union.

## Risks
The lock ordering comment around `vb_queue_lock` and `v4l2_lock` is critical; reversing it can deadlock capture and ioctl paths. Buffer and frame constants bound isochronous parsing, so changing them can corrupt frame assembly. Control cache fields use jiffies and validity flags, making stale reads possible if reset paths miss invalidation.

## Test/Build Signals
Build coverage comes from compiling the PWC driver with V4L2, vb2, and optional input support. Runtime signals include successful `/dev/video*` registration, V4L2 control enumeration, streaming with both compressed and uncompressed formats, and absence of isochronous error storms or vb2 queue warnings.
