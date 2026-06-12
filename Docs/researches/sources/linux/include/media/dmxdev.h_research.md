# Research: sources/linux/include/media/dmxdev.h

## Purpose
This header defines the DVB demux character-device layer. It adapts the low-level `dmx_demux` API into demux and DVR device nodes, maintaining userspace filter state, ring buffers, optional VB2 mmap buffers, and registration helpers.

## Important APIs/Data Structures
- `enum dmxdev_type` distinguishes unset, section, and PES filters.
- `enum dmxdev_state` tracks filter lifecycle from free through allocated, set, running, one-shot done, or timed out.
- `struct dmxdev_feed` maps a PID to a TS feed in a list.
- `struct dmxdev_filter` stores section/PES parameters, underlying feed/filter pointers, state, buffers, VB2 context, mutex, timer, and section-header scratch state.
- `struct dmxdev` stores demux/DVR `dvb_device` nodes, filter array, low-level demux pointer, capabilities, mmap capability, DVR buffer/VB2 context, and locks.
- `dvb_dmxdev_init()` and `dvb_dmxdev_release()` register and unregister demux/DVR devices.

## Control Flow
A DVB driver initializes a low-level demux, then calls `dvb_dmxdev_init()` to create userspace-facing devices. Userspace ioctls allocate a `dmxdev_filter`, set section or PES parameters, start the corresponding low-level feed, and receive data through ringbuffer reads or VB2 mmap dequeue. Release or timeout transitions stop feeds and free filter state.

## Dependencies
The header includes kernel synchronization, timer, fs, memory, and string headers; DVB UAPI demux definitions; and media headers `dvbdev.h`, `demux.h`, `dvb_ringbuffer.h`, and `dvb_vb2.h`.

## Integration Points
It sits between `struct dmx_demux` providers and `/dev/dvb/adapterX/demuxY` plus DVR device nodes registered by `dvbdev.h`. It also integrates optional memory-mapped streaming through `dvb_vb2_ctx`.

## Risks
Filter state transitions must be serialized by per-filter mutexes and the dmxdev lock. Ringbuffer and VB2 paths must remain consistent when `may_do_mmap` is enabled. Timers are section-filter-only, so code must not apply them to PES filters accidentally. Exit/removal races with userspace file operations are a key lifecycle risk.

## Test/Build Signals
Build tests should cover configurations with and without DVB mmap. Functional tests should open demux/DVR nodes, set section and PES filters, exercise one-shot and timeout behavior, read via ringbuffer, stream via VB2 ioctls when enabled, and release while filters are active.
