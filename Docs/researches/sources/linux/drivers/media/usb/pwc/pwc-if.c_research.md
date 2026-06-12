# Research: sources/linux/drivers/media/usb/pwc/pwc-if.c

## Purpose
This file is the USB and Video4Linux2 interface core for the PWC webcam driver. It handles device matching/probing, V4L2/vb2 registration, isochronous USB streaming, buffer lifecycle, snapshot-button reporting, disconnect, and module parameters.

## Important APIs/data structures
Important objects include `pwc_device_table`, `pwc_driver`, `pwc_fops`, `pwc_template`, and `pwc_vb_queue_ops`. Important functions include `usb_pwc_probe()`, `usb_pwc_disconnect()`, `pwc_isoc_init()`, `pwc_isoc_handler()`, `start_streaming()`, `stop_streaming()`, and vb2 buffer callbacks. State is carried in `struct pwc_device` and `struct pwc_frame_buf`.

## Control flow
USB probe filters to interface 0, maps vendor/product IDs to camera type/features/name, allocates and initializes `struct pwc_device`, initializes vb2 and V4L2 structures, allocates control buffers, sets a default mode, registers controls, powers down the camera, registers the V4L2 device/node, and optionally registers an input device. Streaming starts through vb2, powers the camera, sets LEDs, selects mode/alternate interface, allocates isochronous URBs and DMA buffers, and submits them. URB completion copies packet payloads into the current frame buffer, detects short-packet frame boundaries, completes buffers, and resubmits the URB.

## Dependencies
The file depends on USB core APIs, V4L2 device/video APIs, vb2 vmalloc queue support, optional input subsystem APIs, decoder/table headers, `pwc.h`, and trace events. It calls control/mode/decompression-adjacent functions implemented in other listed PWC files.

## Integration points
`pwc_ioctl_ops` from `pwc-v4l.c` is installed into the video template. `pwc_set_video_mode()`, `pwc_set_leds()`, and `pwc_camera_power()` from `pwc-ctrl.c` drive hardware state. `pwc_decompress()` is called indirectly by `buffer_finish()` when users dequeue completed buffers.

## Risks
Isochronous completion runs in interrupt context and must avoid sleeping while handling disconnect and buffer state races. Frame assembly depends on short packet detection and per-device header/trailer quirks. Probe has many product-specific type assignments, and incorrect type IDs select wrong mode tables and decoder paths. Disconnect must coordinate `v4l2_lock` and `vb_queue_lock` to avoid use-after-free while streaming.

## Test/build signals
Build signals include successful optional compilation under `CONFIG_USB_PWC_DEBUG` and `CONFIG_USB_PWC_INPUT_EVDEV`. Runtime signals include device probe, `/dev/video*` registration, successful vb2 streaming/read/mmap, clean URB teardown on stream stop and disconnect, snapshot button events when enabled, and no queued-buffer leaks on errors.
