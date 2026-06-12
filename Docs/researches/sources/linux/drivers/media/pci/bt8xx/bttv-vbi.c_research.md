# Research: sources/linux/drivers/media/pci/bt8xx/bttv-vbi.c

## Purpose
Implements V4L2 raw VBI capture support for bttv devices, including VBI buffer queue operations, VBI format validation, and default VBI format setup per TV norm.

## Important APIs/Data Structures
`bttv_vbi_qops` provides videobuf2 operations for VBI queues. Public format handlers are `bttv_try_fmt_vbi_cap()`, `bttv_s_fmt_vbi_cap()`, `bttv_g_fmt_vbi_cap()`, and `bttv_vbi_fmt_reset()`. `struct bttv_vbi_fmt` tracks the current V4L2 VBI format, owning TV norm, and earliest compatible video start line. `VBI_BPL`, `VBI_DEFLINES`, and local `VBI_OFFSET` shape userspace-visible buffers.

## Control Flow
Queue setup sizes the single plane from field counts and samples per line. Buffer prepare verifies plane size, sets payload and field, then asks `bttv_buffer_risc_vbi()` to build RISC DMA programs. Queueing starts VBI DMA if the queue was idle and links buffers to `btv->vcapture`. Streamon claims `RESOURCE_VBI` and initializes IRQ state if video is not streaming; failure returns queued buffers. Streamoff waits for buffers, releases the VBI resource, and disables VSYNC counting when no video stream remains. Format setters clamp requested VBI starts/counts against TV norm and current crop start, then update `btv->vbi_fmt`.

## Dependencies
Depends on V4L2 ioctl types, videobuf2, bttv resource helpers in `bttv-driver.c`, RISC VBI generation in `bttv-risc.c`, and TV norm data from `bttv_tvnorms[]`.

## Integration Points
The main video device exposes VBI ioctls through `bttv_ioctl_ops`; the VBI video node uses `bttv_vbi_qops`. VBI and video resource arbitration share `btv->vbi_end` and `btv->crop_start` to prevent line overlap. The core IRQ path completes VBI buffers and writes a legacy sequence number into file-IO buffers.

## Risks
VBI/video overlap rules intentionally preserve old userspace behavior while relying on RISC abort behavior, making crop interactions easy to break. `VBI_OFFSET` is empirical and hardware-revision sensitive. Buffer sizing uses compatibility `VBI_BPL` rather than the real hardware samples, so changing it can break applications. Stream failure paths must return buffers with consistent sequence numbers.

## Test/Build Signals
Build requires V4L2 and videobuf2 support plus bttv private declarations. Runtime signals include successful `VIDIOC_G/TRY/S_FMT` for VBI, streamon failing with `-EBUSY` when video crop conflicts, captured VBI buffers with expected payload size, working concurrent video/VBI streaming when line regions permit it, and no VBI IRQ timeout errors.
