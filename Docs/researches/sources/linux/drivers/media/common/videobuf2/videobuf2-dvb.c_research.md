# Research: sources/linux/drivers/media/common/videobuf2/videobuf2-dvb.c

## Purpose
`videobuf2-dvb.c` is a helper library for simple DVB devices that DMA complete transport streams into vb2 buffers and rely on the software demux to sort packets. It registers DVB adapters/frontends, wires demux/feed callbacks, and starts/stops vb2 thread I/O as DVB feeds become active.

## Important APIs/Data Structures
- Exported APIs are `vb2_dvb_register_bus`, `vb2_dvb_unregister_bus`, `vb2_dvb_get_frontend`, `vb2_dvb_find_frontend`, `vb2_dvb_alloc_frontend`, and `vb2_dvb_dealloc_frontends`.
- It operates on `struct vb2_dvb`, `struct vb2_dvb_frontend`, and `struct vb2_dvb_frontends` from `<media/videobuf2-dvb.h>`.
- DVB-side structures include `struct dvb_adapter`, `struct dvb_frontend`, `struct dvb_demux`, `struct dmxdev`, `struct dmx_frontend`, and `struct dvb_net`.
- `dvb_fnc()` is the vb2 thread callback that calls `dvb_dmx_swfilter()` with the completed buffer payload.

## Control Flow
- `vb2_dvb_alloc_frontend()` allocates a frontend wrapper, initializes its lock, sets the id, and appends it to the frontend list under `f->lock`.
- `vb2_dvb_register_bus()` requires frontend id 1, registers one adapter using that frontend name, then iterates the frontend list registering each frontend and creating the media graph.
- `vb2_dvb_register_frontend()` registers the frontend, initializes a software demux with TS, section, and memory-based filtering capabilities, initializes `dmxdev`, adds hardware and memory frontends, connects the hardware frontend, and initializes DVB networking.
- Demux feeds call `vb2_dvb_start_feed()` and `vb2_dvb_stop_feed()`. The first active feed starts `vb2_thread_start()` on the vb2 queue; the last active feed stops it with `vb2_thread_stop()`.
- `dvb_fnc()` receives each dequeued vb2 buffer from core thread I/O, extracts plane 0 virtual address and payload size, and feeds the data to `dvb_dmx_swfilter()`.
- `vb2_dvb_dealloc_frontends()` walks all frontend wrappers, releases DVB network/demux/dmxdev resources when registered, unregisters and detaches frontends, removes list nodes, and frees wrappers. `vb2_dvb_unregister_bus()` deallocates frontends and unregisters the adapter.

## Dependencies
- Depends on module, init, device, and slab APIs plus `<media/videobuf2-dvb.h>`.
- Uses DVB core registration and demux APIs: `dvb_register_adapter`, `dvb_register_frontend`, `dvb_dmx_init`, `dvb_dmxdev_init`, demux frontend operations, `dvb_net_init`, and media graph creation.
- Uses vb2 core thread helpers indirectly through `dvb->dvbq`.

## Integration Points
- Device drivers populate `struct vb2_dvb_frontends` and per-frontend `struct vb2_dvb`, including the `dvbq` vb2 queue and frontend pointer, then call `vb2_dvb_register_bus()`.
- `videobuf2-core.c` provides the queue thread that repeatedly dequeues, calls `dvb_fnc`, and requeues buffers.
- `dmxdev.c` is initialized through `dvb_dmxdev_init()` so userspace gets demux and DVR character devices.
- DVB network support is registered through `dvb_net_init()` when frontend registration succeeds.

## Risks
- The helper assumes complete TS buffers in plane 0 with a valid kernel virtual address; queue memory backends without `vaddr` support are unsuitable.
- Feed reference counting is protected by `dvb->lock`; imbalance in start/stop feed callbacks can leave thread I/O running or stop it too early.
- Registration has many staged resources. Failure paths must unwind in the exact reverse order to avoid leaked frontends, demux feeds, or adapters.
- `vb2_dvb_unregister_bus()` deallocates all frontends before unregistering the adapter; callers must not reuse frontend list nodes after unregister.
- `dvb_create_media_graph()` is called per frontend after registration, so media-controller failures trigger full bus unregister.

## Test/Build Signals
- Build coverage requires `VIDEOBUF2_DVB` users and DVB core symbols.
- Runtime validation should exercise adapter registration with one and multiple frontends, frontend lookup by id and pointer, feed start/stop reference counting, software demux delivery from vb2 buffers, registration failure unwind, and bus unregister.
- Important signals include successful demux/dmxdev/network registration and absence of active vb2 thread I/O after the last feed stops.
