# Research: sources/linux/include/uapi/linux/dvb/video.h

## Purpose
This header defines the deprecated DVB MPEG-TS video decoder ioctl API for old full-featured DVB hardware. It provides playback, still-picture, event, size, PTS, frame count, and decoder command controls.

## Important APIs/data structures
Enums describe aspect ratio, display format, stream source, and playback state. `struct video_command` is an extensible zero-initialized command wrapper for play, stop, freeze, and continue operations with command-specific flags and payload. `struct video_event` reports size changes, frame rate changes, decoder stop, and vsync events. `struct video_status`, `struct video_still_picture`, `video_size_t`, and `video_attributes_t` carry decoder state, still-frame data, dimensions, and MPEG attribute bits.

Ioctls include legacy play control, source select, blanking, status, event, display format, still picture, fast-forward, slow motion, capabilities, buffer clear, stream type, format, size, PTS, frame count, and `VIDEO_COMMAND`/`VIDEO_TRY_COMMAND`.

## Control flow
Applications select demux or memory source, configure display behavior, start playback, poll status or events, and use PTS/frame-count ioctls for synchronization. The newer command wrapper allows trying or issuing command structures after zero initialization.

## Dependencies
The header includes `linux/types.h` and `<time.h>` outside the kernel. It uses `__user` pointer annotations in structures, supplied through the included UAPI type environment.

## Integration points
It integrates with DVB demux, audio decoder, and OSD APIs on legacy full-featured adapters. It is not the modern media-controller or V4L2 decode API.

## Risks
The API is deprecated and not suitable for future drivers. `struct video_event` contains a `long timestamp` marked unused, making ABI behavior sensitive to word size if it were ever used. `struct video_still_picture` carries a userspace pointer and size, requiring strict validation.

## Test/build signals
Build tests should cover all legacy typedefs and ioctl constants. Runtime tests can query capabilities, set source and display format, issue `VIDEO_TRY_COMMAND`, play/stop through `VIDEO_COMMAND`, and validate size, PTS, and event reads where hardware supports them.
