# Research: sources/linux/drivers/media/platform/rockchip/rga/rga-buf.c

## Purpose
`rga-buf.c` implements vb2 queue operations for Rockchip RGA. It sizes queues, allocates per-buffer RGA MMU descriptor tables, maps scatter-gather pages into those descriptors, computes plane offsets, queues buffers into the V4L2 mem2mem framework, and handles runtime PM on streaming.

## Important APIs/Data Structures
The exported object is `rga_qops`. Key helpers are `fill_descriptors()`, `rga_queue_setup()`, `rga_buf_init()`, `get_plane_offset()`, `rga_buf_prepare()`, `rga_buf_queue()`, `rga_buf_cleanup()`, `rga_buf_return_buffers()`, `rga_buf_start_streaming()`, and `rga_buf_stop_streaming()`. It uses `struct rga_vb_buffer` for descriptor DMA memory and per-plane offsets, and `struct rga_frame` for format dimensions/size.

## Control Flow
Queue setup mirrors the active `rga_frame` multi-plane format. Buffer init allocates a coherent descriptor table sized by total frame bytes rounded to pages. Buffer prepare validates field type, sets payload sizes, fills descriptor entries from vb2 DMA-SG mappings for each memory plane, fills offsets for component planes that share a memory plane, and stores Y/U/V offsets. Start streaming resumes the device through runtime PM and resets per-direction sequence counters. Stop streaming returns queued buffers with error and drops the runtime PM reference.

## Dependencies
The file depends on vb2, V4L2 mem2mem, vb2 DMA-SG plane descriptors, runtime PM, and RGA frame/format definitions from `rga.h`.

## Integration Points
`rga.c` installs `rga_qops` in both output and capture queues. `rga-hw.c` consumes `rga_vb_buffer` descriptor physical addresses and plane offsets when emitting hardware commands.

## Risks
Descriptor bounds checking uses page counts; off-by-one behavior in `fill_descriptors()` would risk descriptor overflow. Plane offsets for packed versus planar formats depend on `v4l2_format_info()` and `rga_fmt` divisors. Runtime PM must be balanced across both queues.

## Test/Build Signals
Build with `VIDEOBUF2_DMA_SG` and `V4L2_MEM2MEM_DEV`. Runtime tests should queue MMAP/DMABUF buffers for single-plane and multi-plane YUV formats, stream on/off repeatedly, verify no DMA descriptor allocation leaks, and ensure failed runtime resume returns queued buffers.
