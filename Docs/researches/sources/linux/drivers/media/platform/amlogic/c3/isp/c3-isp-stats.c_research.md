# Research: sources/linux/drivers/media/platform/amlogic/c3/isp/c3-isp-stats.c

## Purpose

This file implements the C3 ISP metadata-capture video node for 3A statistics. It configures AF/AWB/AE DMA target addresses and sizes, manages a DMA-contiguous vb2 queue, completes one active stats buffer per frame, and exposes `V4L2_META_FMT_C3ISP_STATS` to userspace.

## Important APIs/Data Structures

- `struct c3_isp_stats` owns the video device, media pad, vb2 queue, pending list, active buffer pointer, lock, and format metadata.
- `struct c3_isp_stats_buffer` carries a vb2/v4l2 buffer plus the DMA address captured at buffer initialization.
- `c3_isp_stats_cfg_dmawr_addr()` lays out one queued buffer as AWB stats first, then AE stats, then AF stats.
- `c3_isp_stats_pre_cfg()` programs AF stat selection, AE luma mode, DMA sizes, and the first pending buffer before streaming.
- `c3_isp_stats_isr()` completes the current stats buffer on frame end and arms the next pending buffer.

## Control Flow

- Registration creates `c3-isp-stats` as a `V4L2_BUF_TYPE_META_CAPTURE` node with DMA-contiguous memory and `V4L2_CAP_META_CAPTURE | V4L2_CAP_STREAMING`.
- Queue setup enforces a single plane sized to `struct c3_isp_stats_info`.
- Buffer preparation verifies plane size and sets the payload to the metadata buffer size.
- Buffer initialization records the contiguous DMA address for later hardware programming.
- On frame end, the ISR completes any active buffer with sequence, timestamp, and field values, then selects and programs the next pending buffer.

## Dependencies

- Uses C3 ISP stats UAPI structures from `<linux/media/amlogic/c3-isp-config.h>`.
- Uses videobuf2 DMA-contiguous memory operations because hardware writes directly into queued buffers.
- Programs `VIU_DMAWR_*`, `ISP_AF_EN_CTRL`, and `ISP_AE_CTRL` registers from `c3-isp-regs.h`.
- Is called by the top-level IRQ handler in `c3-isp-dev.c` and preconfigured from `c3-isp-resizer.c`.

## Integration Points

- The stats video entity has a single sink pad linked from `C3_ISP_CORE_PAD_SOURCE_STATS`.
- Userspace queues metadata-capture buffers and receives completed AF/AWB/AE stats in `struct c3_isp_stats_info` layout.
- The ISP params path controls whether AE/AWB/AF statistic modules are enabled; the stats path only provides DMA storage and fixed low-level modes/sizes.
- DMA base programming uses the buffer's DMA address, so this node depends on an IOMMU/DMA configuration compatible with vb2 DMA-contig.

## Risks

- DMA layout depends on the exact sizes and ordering of AWB, AE, and AF stats structs; UAPI changes must remain synchronized with address arithmetic.
- `c3_isp_stats_cfg_buff()` removes buffers from the pending list before hardware writes complete, so stop-streaming must handle both active and pending buffers carefully.
- The code does not explicitly handle 3A DMA error interrupts even though the register header defines that status bit.
- Missing queued buffers at pre-config or ISR time mean stats DMA may not be armed for a frame.

## Test/Build Signals

- Build signal: C3 ISP stats UAPI structs must be available and sized consistently with the DMA size calculations.
- Queue signal: `VIDIOC_REQBUFS`, `QBUF`, `STREAMON`, and `DQBUF` should work for `V4L2_BUF_TYPE_META_CAPTURE`.
- Runtime signal: completed buffers should carry monotonic timestamps, frame sequence values, and payload size equal to `sizeof(struct c3_isp_stats_info)`.
- Hardware signal: valid nonzero AWB/AE/AF stats after enabling corresponding params blocks indicates DMA base and size programming are correct.
