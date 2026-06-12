# Research: sources/linux/drivers/media/platform/rockchip/rkcif/rkcif-stream.c

## Purpose
This file implements the generic V4L2 video capture device and vb2 queue layer for CIF streams. It owns userspace buffer lifecycle, dummy drop buffers, ping-pong frame rotation, format ioctls, media-link validation, video-device registration, and output-format lookup.

## Important APIs/data structures
Exported APIs are `rkcif_stream_pingpong()`, `rkcif_stream_register()`, `rkcif_stream_unregister()`, and `rkcif_stream_find_output_fmt()`. Internally it uses `struct rkcif_stream`, `struct rkcif_buffer`, `struct rkcif_dummy_buffer`, vb2 ops, V4L2 ioctl ops, media entity ops, and hardware-specific callbacks stored in the stream.

## Control flow
Queued vb2 buffers are pushed onto `driver_queue`. Streaming start begins a media pipeline, powers the device, allocates a dummy buffer, pops up to two initial buffers, queues them to hardware through `queue_buffer`, calls hardware `start_streaming`, then enables streams on the interface subdev. Frame-end IRQs call `rkcif_stream_pingpong()`, which completes the current non-dummy buffer, obtains a replacement or uses the dummy buffer, asks hardware to queue the new address, and flips the ping-pong phase. Streaming stop disables upstream streams, waits for IRQ-assisted hardware stop, falls back to direct stop on timeout, releases PM, returns all buffers, and stops the media pipeline.

## Dependencies
This file depends on `rkcif-common.h` and `rkcif-stream.h`. It uses vb2 DMA-contig memory ops, V4L2 ioctl/file helpers, media pipeline helpers, runtime PM, and subdev stream enable/disable APIs.

## Integration points
DVP and MIPI capture files install hardware-specific callbacks and format tables before calling `rkcif_stream_register()`. `rkcif-interface.c` provides the upstream subdev whose source-pad stream format is checked in `rkcif_stream_link_validate()`.

## Risks
The local source contains a duplicated local `pix` declaration in `rkcif_stream_try_format()`, likely a compile blocker. Error paths after hardware start must return buffers and PM refs exactly once. Dummy buffer size assumes equal plane sizes derived from plane 0 for allocation, while addresses for additional planes are computed from stride and height.

## Test/build signals
Build should validate vb2/video/media API signatures. Runtime tests should cover mmap and dmabuf queues, single-plane fallback address derivation, no-buffer frame drops, start failure unwind, stop timeout, format enumeration, framesize enumeration, and link validation mismatch logging.
