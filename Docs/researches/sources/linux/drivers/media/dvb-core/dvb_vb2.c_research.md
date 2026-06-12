# Research: sources/linux/drivers/media/dvb-core/dvb_vb2.c

## Purpose

This file adapts DVB demux buffering to the videobuf2 core. It provides mmap-based capture queues for demux buffers, wraps vb2 queue operations, copies incoming demux data into queued buffers, and exposes request/query/export/queue/dequeue/mmap/poll helpers for DVB demux users.

## Important APIs/data structures

- `struct dvb_vb2_ctx` owns the `vb2_queue`, queued DVB buffers list, current active buffer, buffer size/count, offset/remain counters, state flags, buffer flags, spinlock, name, and nonblocking mode.
- `struct dvb_buffer` embeds `struct vb2_buffer` and a list node for `ctx->dvb_q`.
- Queue ops are `_queue_setup()`, `_buffer_prepare()`, `_buffer_queue()`, `_start_streaming()`, and `_stop_streaming()`.
- Buffer translation ops are `_fill_dmx_buffer()` and `_fill_vb2_buffer()`.
- Public helpers include `dvb_vb2_init()`, `dvb_vb2_release()`, `dvb_vb2_stream_on()`, `dvb_vb2_stream_off()`, `dvb_vb2_is_streaming()`, `dvb_vb2_fill_buffer()`, `dvb_vb2_reqbufs()`, `dvb_vb2_querybuf()`, `dvb_vb2_expbuf()`, `dvb_vb2_qbuf()`, `dvb_vb2_dqbuf()`, `dvb_vb2_mmap()`, and `dvb_vb2_poll()`.

## Control flow

`dvb_vb2_init()` clears the context, configures a `DVB_BUF_TYPE_CAPTURE` queue with mmap-only I/O, vmalloc memory ops, one plane, custom buffer struct size, caller-provided mutex, and DVB vb2 ops, then initializes the core queue. `dvb_vb2_reqbufs()` caps requested buffer size at `DVB_V2_MAX_SIZE`, stores requested size/count, and calls `vb2_core_reqbufs()`.

When users queue buffers, `_buffer_queue()` places them on `ctx->dvb_q` under `ctx->slock`. `dvb_vb2_stream_on()` calls `vb2_core_streamon()` and sets state; streamoff clears state and lets vb2 invoke `_stop_streaming()`, which marks queued buffers as error and removes them.

`dvb_vb2_fill_buffer()` is called by demux code with incoming data. It accumulates demux buffer flags, takes the next queued buffer if none is active, copies as much as fits into the current plane, completes full buffers with `VB2_BUF_STATE_DONE`, and optionally flushes a partially filled active buffer. `dvb_vb2_dqbuf()` dequeues via vb2, attaches monotonically increasing count and accumulated flags, then clears context flags.

## Dependencies

This file depends on `media/dvb_vb2.h`, `media/dvbdev.h`, videobuf2 core and `vb2_vmalloc_memops`, Linux mm/module primitives, spinlocks, and the DVB demux buffer ioctl structures (`dmx_requestbuffers`, `dmx_buffer`, `dmx_exportbuffer`).

## Integration points

Demux character-device code can use these helpers to implement mmap streaming. Incoming demux data is delivered into vb2 buffers by calling `dvb_vb2_fill_buffer()` from TS/section callbacks. Userspace interacts through demux ioctls that map onto reqbuf/querybuf/expbuf/qbuf/dqbuf/streamon/streamoff/mmap/poll helper calls.

## Risks

The implementation is mmap-only; callers expecting read/write or userptr/dmabuf queue modes must not use it as-is. `dvb_vb2_fill_buffer()` drops data when no queued buffer exists and only reports copied length, so high-rate streams need enough queued buffers. The flush path sets payload to the last copied chunk length (`ll`) rather than total buffer offset, which is a detail callers should verify against expected partial-buffer semantics. State flags are maintained alongside vb2 state and can become misleading if error paths are not handled consistently.

## Test/build signals

Build signals include successful compilation with videobuf2 vmalloc support. Runtime signals include successful REQBUFS with capped sizes, QUERYBUF offsets/lengths, mmap of buffers, QBUF/DQBUF sequencing, STREAMON/OFF transitions, poll readiness, exported buffer fd creation, correct `bytesused` and flags on dequeue, and buffer error completion on streamoff. Data-path tests should cover full-buffer completion, partial flush completion, no-buffer overflow, nonblocking dequeue, and streamoff while a buffer is active.
