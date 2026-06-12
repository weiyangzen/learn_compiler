# Research: sources/linux/drivers/media/usb/gspca/gspca.h

## Purpose
This header defines the public internal API between the gspca core and gspca USB camera subdrivers. It provides the common device state, subdriver callback table, camera mode metadata, frame-buffer helpers, debug macros, and exported core entry points.

## Important APIs/Data Structures
`struct cam` describes mode tables, transfer type, bulk sizing, isochronous packet count, and bandwidth behavior. `struct sd_desc` is the core subdriver ABI with mandatory callbacks such as `config`, `init`, `start`, and `pkt_scan`, plus optional controls for stream parameters, JPEG compression, debug registers, input events, and stop stages. `struct gspca_dev` owns V4L2/video device state, USB handles, URBs, vb2 queue state, control handlers, frame assembly fields, locks, and presence/streaming flags.

## Control Flow
Subdrivers call `gspca_dev_probe()` or `gspca_dev_probe2()` during USB probe, passing an `sd_desc` and private device size. During streaming, subdrivers receive packet callbacks and call `gspca_frame_add()` with packet type transitions. Disconnect, suspend, and resume flow back through exported gspca helpers.

## Dependencies
The header depends on Linux USB, V4L2, media controller control/device headers, videobuf2 vmalloc support, and mutex/list/spinlock primitives. Optional input support is compiled through `CONFIG_INPUT`.

## Integration Points
Every listed subdriver embeds `struct gspca_dev` as the first field of its private `struct sd`, then uses this header's callbacks and frame API. The core exports `gspca_debug`, `gspca_frame_add()`, probe/disconnect, PM helpers, and auto-gain helpers to subdrivers.

## Risks
The callback contract is strict: missing mandatory callbacks or incorrect packet type sequencing can stall vb2 buffers or corrupt frames. Several comments note fields protected by both USB and queue locks, so lock changes must preserve that contract. `USB_BUF_SZ` is small and subdrivers must not overrun `usb_buf`.

## Test/Build Signals
Build signals include successful compilation of all gspca subdrivers against this ABI. Runtime signals include valid V4L2 node registration, correct mode enumeration, streaming start/stop without leaked URBs, and frame delivery through vb2 with monotonic timestamps and sequence increments.
