# Research: sources/linux/drivers/media/platform/rockchip/rkvdec/rkvdec.c

## Purpose

This file is the core Rockchip RKVDEC V4L2 mem2mem stateless decoder driver. It owns device probing, variant selection, V4L2/media-device registration, format and control negotiation, vb2 queue setup, request validation, job dispatch, interrupt completion, watchdog handling, runtime PM, and SoC-specific variant tables.

## Important APIs/Data Structures

- `struct rkvdec_variant` and `struct rkvdec_variant_ops` select supported coded formats, RCB sizing, register count, interrupt handler, COLMV sizing, and matrix flattening.
- `struct rkvdec_coded_fmt_desc` binds a coded fourcc to controls, frame limits, decoded formats, and codec ops.
- `rkvdec_ioctl_ops`, `rkvdec_queue_ops`, `rkvdec_media_ops`, `rkvdec_m2m_ops`, and `rkvdec_fops` expose the V4L2/mem2mem API.
- Variant tables cover RK3288, RK3328, RK3399, VDPU381/RK3588, and VDPU383/RK3576.

## Control Flow

Probe matches an OF compatible, disables duplicate multicore instances, enables clocks, maps register resources, requests IRQ, discovers SRAM, enables runtime PM, registers V4L2/media devices, and prepares optional IOMMU recovery state. Open creates a per-file context, default formats, mem2mem queues, and all codec controls. Stream-on allocates RCB buffers and calls codec `start()`. Each mem2mem job resumes runtime PM and calls codec `run()`. IRQ or watchdog completion finishes the job, calls codec `done()` when present, and releases runtime PM.

## Dependencies

The driver depends on Linux platform/OF/clock/PM/IOMMU/genalloc/IRQ facilities, V4L2 controls and mem2mem, vb2 DMA-contig, media requests, Rockchip register headers, codec backend ops, and the RCB allocator.

## Integration Points

Userspace integrates through a stateless decoder video node using media requests and V4L2 stateless controls. Codec backends integrate through `struct rkvdec_coded_fmt_ops`. Device-tree compatibles select variants and resource layout, while optional SRAM and IOMMU support affect RCB and fault-recovery behavior.

## Risks

Format changes reset capture state and must reject busy queues correctly. Request validation only allows one buffer per request, so userspace assumptions matter. Multi-core support is intentionally suppressed by probing only the first compatible node. Interrupt handlers rely on current mem2mem context and watchdog cancellation to avoid double completion. IOMMU restore is hardware-sensitive.

## Test/Build Signals

Build signals include successful module compilation with all exported codec ops. Runtime signals include video and media device registration, `v4l2-compliance` for mem2mem/request ioctls, successful H.264/HEVC/VP9 decode per variant, clean stream-on/off RCB lifetimes, runtime PM suspend/resume, and no watchdog or IOMMU recovery noise on valid streams.
