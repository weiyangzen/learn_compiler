# Research: sources/linux/include/media/dvb_vb2.h

## Purpose
This header defines DVB helpers for memory-mapped streaming I/O using the videobuf2 framework. It adapts VB2 buffer queues to Digital TV demux/DVR buffer ioctls and provides stubs when DVB mmap support is disabled.

## Important APIs/Data Structures
- `enum dvb_buf_type` currently defines capture buffers filled by the kernel.
- `enum dvb_vb2_states` tracks none, initialized, requested buffers, and streaming states.
- `struct dvb_buffer` embeds a `vb2_buffer` and list node.
- `struct dvb_vb2_ctx` stores the VB2 queue, spinlock, queued buffers, current buffer, fill offsets, state, buffer size/count, nonblocking mode, demux buffer flags, monotonic count, and a short name.
- APIs include init/release/is_streaming/fill/poll helpers under `CONFIG_DVB_MMAP`, plus stream on/off, reqbufs, querybuf, expbuf, qbuf, dqbuf, and mmap wrappers.

## Control Flow
A demux or DVR context initializes `dvb_vb2_ctx`, userspace requests and maps buffers through DMX buffer ioctls, queues buffers, starts streaming, and the kernel fills queued buffers with received TS data. Filled buffers are dequeued with flags and counters. Stream-off and release return buffers and reset state. If `CONFIG_DVB_MMAP` is disabled, early helpers are stubs and streaming is reported as unavailable.

## Dependencies
The header includes mutex, poll, DVB demux UAPI, `videobuf2-core.h`, `videobuf2-dma-contig.h`, and `videobuf2-vmalloc.h`.

## Integration Points
`dmxdev.h` embeds `dvb_vb2_ctx` for demux filters and DVR output. The functions wrap VB2 core operations using DVB UAPI structures such as `dmx_requestbuffers`, `dmx_buffer`, and `dmx_exportbuffer`.

## Risks
Callers are instructed not to manipulate `state` directly; doing so can desynchronize VB2. Buffer filling is protected by a spinlock and must handle partial fills, flushes, flags, and loss counters correctly. Disabled mmap builds provide stubs for some helpers but still declare ioctl wrappers, so compile-time configuration must match implementation availability.

## Test/Build Signals
Tests should cover enabled and disabled `CONFIG_DVB_MMAP`, reqbufs zero/nonzero, qbuf/dqbuf order, stream on/off transitions, mmap and exported buffers, nonblocking mode, partial fill plus flush, discontinuity flags, and buffer loss counter increments.
