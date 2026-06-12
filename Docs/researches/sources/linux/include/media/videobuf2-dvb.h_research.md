# Research: sources/linux/include/media/videobuf2-dvb.h

## Purpose
This header bridges videobuf2 queueing with DVB adapter, frontend, demux, dmxdev, and DVB network registration. It gives hybrid media drivers a shared structure and helper API for registering one or more DVB frontends backed by a vb2 queue.

## Important APIs and Data Structures
`struct vb2_dvb` contains driver-filled DVB frontend identity plus the `struct vb2_queue` used for streaming, lock/feed counters, demux objects, hardware and memory frontends, and DVB network state. `struct vb2_dvb_frontend` wraps a DVB instance with an id and list node. `struct vb2_dvb_frontends` manages a frontend list, adapter, active frontend id, and gate state. Public helpers allocate/deallocate frontends, register/unregister the bus, look up frontends by id, and find a frontend by `struct dvb_frontend *`.

## Control Flow
A driver builds a `vb2_dvb_frontends` collection, allocates frontend entries, fills each embedded `vb2_dvb` with queue/frontend details, and calls `vb2_dvb_register_bus()`. Feed start/stop and DVB demux operation then use the vb2 queue. On removal, the driver unregisters the bus and deallocates frontends.

## Dependencies
The header depends on DVB core headers (`dvbdev`, `dmxdev`, `dvb_demux`, `dvb_net`, `dvb_frontend`) and `videobuf2-v4l2.h`. It forward-declares `struct media_device` rather than including the media-device header.

## Integration Points
It integrates V4L2/vb2 buffering with DVB demuxing in drivers that expose tuner/demodulator functionality. The register helper connects module ownership, adapter private data, device/media-device identity, adapter numbering, and multi-frontend sharing.

## Risks
The header notes that vb2 thread support is tied to videobuf2-v4l2 rather than pure core, so layering is imperfect. Multi-frontend active/gate state and `nfeeds` locking must be correct to avoid competing frontend use. Queue initialization remains the driver's responsibility.

## Test and Build Signals
Build signals require DVB core and videobuf2 support. Runtime signals include adapter registration, demux device creation, frontend lookup by id, feed count transitions under lock, correct unregister cleanup, and streaming transport data through the vb2 queue without queue leaks.
