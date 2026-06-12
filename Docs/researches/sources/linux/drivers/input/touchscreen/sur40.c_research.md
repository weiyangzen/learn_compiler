# Research: sources/linux/drivers/input/touchscreen/sur40.c

## Purpose
`sur40.c` drives Microsoft/Samsung SUR40 PixelSense devices over USB. It combines a polled multitouch input device for blob/touch contacts with a V4L2 touch-video capture device for the raw sensor image stream and exposes controls for brightness, contrast, gain, and preprocessing/backlight behavior.

## Important APIs/Data Structures
`struct sur40_state` is the main state: USB device, input device, V4L2 device/video device, control handler, vb2 queue, queued-buffer list, locks, pixel format, bulk input buffer, endpoint address, and physical path. `struct sur40_header`, `struct sur40_blob`, and `struct sur40_image_header` model touch and image bulk packet formats. `struct sur40_buffer` wraps `vb2_v4l2_buffer`. The driver uses USB control and bulk APIs, input MT slots, input polling, V4L2 core, controls, and videobuf2 DMA-SG memory operations.

## Control Flow
USB probe verifies the vendor-specific interface shape and endpoint 0x86, allocates state/input, configures 64 MT slots, sets up input polling at 1 ms, allocates a bulk buffer, registers input, registers a V4L2 device, initializes vb2 queue and video device, creates controls, registers the video node, and stores interface data. `sur40_open()` runs a vendor initialization command sequence. `sur40_poll()` performs bulk reads from the touch endpoint until all blobs in a frame are received, reports SUR40_TOUCH blobs by tracking blob IDs, syncs input, and then calls `sur40_process_video()` if video streaming is active. Video processing reads an image header from endpoint 0x82, validates magic and size, fills a queued vb2 buffer using USB scatter-gather, timestamps and completes it. Disconnect unregisters V4L2/video/input resources and frees buffers.

## Dependencies
The driver depends on USB, input polling and MT, V4L2, V4L2 controls, videobuf2 DMA-SG, scatter-gather USB, and the SUR40 vendor protocol. Module parameters define initial brightness, contrast, and gain.

## Integration Points
It registers as USB driver `sur40` for Microsoft vendor ID `0x045e`, product `0x0775`. Input integration reports direct MT position, centroid, major/minor, and orientation. V4L2 integration exposes `V4L2_TCH_FMT_TU08` and `V4L2_PIX_FMT_GREY`, touch input type, streaming/read/mmap/dmabuf paths, 60 Hz frame interval, and four controls mapped to vendor poke commands.

## Risks
The driver relies on endpoint ordering and fixed packet formats; unexpected firmware/interface layouts return `-ENODEV` or log transfer errors. Comments warn that using the wrong USB control recipient can corrupt firmware EEPROM, so command wrappers must remain device-recipient only. Touch polling also drives video capture, so raw image frames are only fetched when input polling runs. `VB2_USERPTR` is disabled because DMA-SG segment sizes may violate host-controller requirements. Buffer shutdown uses sequence `-1` and error completion for queued buffers, which needs careful streaming-stop testing.

## Test/Build Signals
Build with USB, input, V4L2, and videobuf2 DMA-SG support. Runtime tests should verify USB probe endpoint checks, input polling and 64-slot contact tracking, V4L2 node registration, format enumeration and streaming with at least three buffers, control writes for brightness/contrast/gain/backlight, clean disconnect while streaming, and error handling for malformed touch or video packets.
