# Research: sources/linux/drivers/media/platform/rockchip/rkcif/rkcif-stream.h

## Purpose
This header declares the generic CIF stream/video-node API used by DVP and MIPI capture modules.

## Important APIs/data structures
It exposes `rkcif_stream_pingpong()`, `rkcif_stream_register()`, `rkcif_stream_unregister()`, and `rkcif_stream_find_output_fmt()`. These APIs operate on `struct rkcif_stream`, `struct rkcif_device`, and `struct rkcif_output_fmt`.

## Control flow
There is no executable control flow in the header. The declarations establish a lifecycle: capture modules initialize a stream, register it as a video device, call ping-pong from IRQ context on frame completion, and unregister it during teardown.

## Dependencies
It includes `rkcif-common.h`, which defines stream, device, and format structures.

## Integration points
`rkcif-capture-dvp.c` and `rkcif-capture-mipi.c` call these functions. `rkcif-stream.c` provides the definitions and owns the vb2/media/video implementation.

## Risks
The ping-pong API is intended for IRQ-time use and depends on stream callbacks and buffer state being initialized by `rkcif_stream_register()` and streaming start. Calling it before initial buffers are programmed would corrupt buffer accounting.

## Test/build signals
Successful linking confirms the declarations match implementation. Runtime evidence is correct frame completion and buffer rotation in both DVP and MIPI capture paths.
