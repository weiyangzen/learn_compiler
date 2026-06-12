# Research: sources/linux/drivers/media/platform/rockchip/rga/rga.c

## Purpose
`rga.c` is the main Rockchip RGA V4L2 memory-to-memory driver. It registers the platform driver and video device, handles open/release, V4L2 ioctls, mem2mem scheduling, interrupt completion, controls, formats, device-tree/reset/clock setup, runtime PM, and command-buffer allocation.

## Important APIs/Data Structures
Key static components are `rga_m2m_ops`, `rga_fops`, `rga_ioctl_ops`, `rga_videodev`, `rga_pm`, `rockchip_rga_match`, and `rga_pdrv`. Format metadata lives in `formats[]` as `struct rga_fmt`. Public-to-other-RGA-file API `rga_get_frame()` returns the input or output `struct rga_frame`. Controls include HFLIP, VFLIP, ROTATE, and BG_COLOR stored in `struct rga_ctx`.

## Control Flow
On probe, the driver parses DT reset/clock resources, enables runtime PM, maps registers, requests IRQ, sets a 32-bit DMA mask, registers V4L2 and mem2mem devices, reads hardware version, allocates a write-combined command buffer, initializes default frame geometry, and registers the video node. Open allocates a per-file context, initializes default frames, creates the mem2mem context, installs controls, and attaches the V4L2 file handle. `device_run()` selects queued buffers, records the current context, and calls `rga_hw_start()`. The ISR acknowledges interrupts, removes completed source/destination buffers, copies metadata, sets sequence, marks both done, and finishes the mem2mem job. Remove unwinds DMA, mem2mem, video, V4L2, and PM resources.

## Dependencies
The file depends on platform devices, DT, reset/clock APIs, runtime PM, IRQs, DMA mask/allocation, V4L2 device/ioctl/event/control APIs, V4L2 mem2mem, vb2 DMA-SG queues from `rga-buf.c`, and hardware command start from `rga-hw.c`.

## Integration Points
The RGA Kconfig/Makefile build this file with `rga-buf.o` and `rga-hw.o`. Userspace interacts through one mem2mem video node with output and capture multi-plane queues. Device tree matches `rockchip,rk3288-rga` and `rockchip,rk3399-rga`.

## Risks
The interrupt path assumes `rga->curr` and both queued buffers are valid. Queue format changes are blocked only when vb2 queues are busy. Runtime PM clock enablement must bracket hardware access. The code logs `queue bust`, likely meant as busy, but behavior is unaffected. Failure unwinding must keep V4L2, mem2mem, DMA, and PM resources balanced.

## Test/Build Signals
Build with `CONFIG_VIDEO_ROCKCHIP_RGA`. Runtime signals include `/dev/video*` registration, hardware version log, successful format enum/set, crop/compose, controls, mem2mem blits, IRQ completion, sequence increments, runtime suspend/resume, and clean remove.
