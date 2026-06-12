# Research: sources/linux/drivers/media/test-drivers/vicodec/vicodec-core.c

## Purpose

This file implements the virtual V4L2 memory-to-memory codec device. It registers stateful encoder, stateful decoder, and stateless decoder video nodes backed by the FWHT codec, handles V4L2 ioctl negotiation, vb2 queues, controls, requests, and media-controller integration.

## Important APIs/Data Structures

- `struct vicodec_q_data` stores per-queue format, dimensions, sizeimage, sequence, and vb2 size.
- `struct vicodec_dev_instance` groups one video node, m2m device, lock, and mutex.
- `struct vicodec_dev` owns the V4L2 device and the three instances.
- `struct vicodec_ctx` is per-open state: V4L2 file handle, m2m context, encode/stateless mode flags, queue data, `v4l2_fwht_state`, compressed stream parsing state, and controls.
- Key operation tables are `vicodec_ioctl_ops`, `vicodec_qops`, `vicodec_fops`, `vicodec_m2m_media_ops`, and `m2m_ops`.

## Control Flow

- Module init registers a platform device and platform driver; `vicodec_probe()` registers the V4L2 device and three video-device instances.
- `vicodec_open()` allocates a context, chooses encoder/stateful-decoder/stateless-decoder mode from the opened node, initializes controls and default formats, and creates the m2m context.
- Format ioctls enumerate/filter raw and FWHT formats, clamp dimensions, compute coded sizes, and propagate source/capture constraints.
- vb2 queue callbacks set buffer sizes, validate fields, queue buffers, detect initial stateful-decode source-change headers, allocate reference/compressed buffers at stream start, and return all buffers at stream stop.
- `device_run()` pulls source and destination buffers, calls `device_process()`, updates metadata and EOS/source-change state, and completes buffers through the mem2mem framework.
- Stateless decode validates media requests with a required FWHT params control, sets up controls from the request, and finds the referenced capture buffer for P-frames.

## Dependencies

- V4L2 mem2mem, V4L2 device/ioctl/control/event APIs, videobuf2 vmalloc backend, media requests, and optional media controller.
- FWHT adapter functions and state from `codec-v4l2-fwht.h`.
- Kernel platform device/driver, allocation, locking, and module infrastructure.

## Integration Points

- Userspace sees `/dev/video*` nodes named `stateful-encoder`, `stateful-decoder`, and `stateless-decoder`.
- Stateful paths use standard V4L2 mem2mem buffer queues and encoder/decoder command ioctls.
- Stateless decode integrates with media requests and `V4L2_CID_STATELESS_FWHT_PARAMS`.
- Media-controller registration exposes processing entities when enabled.

## Risks

- The file contains several intertwined state machines: compressed-header scanning, source-change events, EOS/draining, request validation, and buffer ownership.
- Reference-frame buffers are allocated and freed around stream state; leaks or stale pointers are possible if queue transitions change.
- Stateless P-frame decode depends on timestamp-based reference lookup and must handle errored or missing reference buffers.
- Format changes while streaming are constrained; incorrect propagation can desynchronize queue sizes from codec state.

## Test/Build Signals

- Build signal is successful `CONFIG_VIDEO_VICODEC` compilation with mem2mem, vb2-vmalloc, and media-controller symbols.
- Runtime load should register three video devices and print their `/dev/videoN` numbers.
- Useful tests include `v4l2-compliance`, stateful encode/decode streaming, decoder source-change handling, EOS command behavior, stateless decode requests with and without required controls, and format/selection ioctls across single-planar and multiplanar modes.
