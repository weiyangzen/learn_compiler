# Research: sources/linux/drivers/media/platform/ti/vpe/vpe.c

## Purpose

`vpe.c` implements the TI DRA7 Video Processing Engine memory-to-memory V4L2 driver. It exposes a V4L2 mem2mem video node that can scale, colorspace-convert, chroma upsample/downsample, and deinterlace frames by programming VPE subblocks and submitting VPDMA descriptor lists.

## Important APIs/Data Structures

- `vpe_formats[]` maps supported output/capture fourcc formats to coplanar layout and VPDMA per-plane data formats.
- `struct vpe_q_data` stores one queue's active V4L2 multiplanar format, flags, crop/compose rectangle, and `struct vpe_fmt`.
- `struct vpe_dev` holds driver-wide state: V4L2 device/video node, mem2mem scheduler, IRQ/base/resource, VPDMA data, scaler handle, CSC handle, loaded-MMR cache, and locks.
- `struct vpe_ctx` is per-filehandle state: V4L2 fh/control handler, mem2mem context, source/destination queue data, active vb2 buffers, motion-vector buffers, MMR/scaler descriptor buffers, descriptor list, deinterlacing state, sequence/field counters, and batching control.
- `struct vpe_mmr_adb`, `struct vpe_dei_regs`, `struct vpe_us_coeffs`, and `port_data[]` provide shadow register payload and VPDMA channel/plane mappings.
- Public V4L2 integration is in `vpe_ioctl_ops`, `vpe_fops`, `vpe_qops`, `m2m_ops`, and custom control `V4L2_CID_VPE_BUFS_PER_JOB`.

## Control Flow

- `vpe_probe()` coerces a 32-bit DMA mask, registers the V4L2 device, maps the `vpe_top` resource, requests the IRQ, initializes the V4L2 mem2mem device, enables runtime PM and clocks, resets VPE/VPDMA, creates scaler and CSC helpers, and calls `vpdma_create()`.
- VPDMA firmware completion calls `vpe_fw_cb()`, which registers the mem2mem video node only after firmware is ready.
- Opening the node allocates a `vpe_ctx`, descriptor list, MMR ADB, scaler coefficient buffers, V4L2 fh/control state, default 1920x1080 YUYV source/destination formats, shadow registers, and mem2mem queues.
- Format ioctls route through `vpe_try_fmt()` and `vpe_s_fmt()`. They enforce supported fourcc types, VPDMA stride alignment, plane counts, field modes, colorspace defaults, crop/compose rectangles, and then recalculate source/destination hardware state with `set_srcdst_params()`.
- Selection ioctls validate crop/compose rectangles against source/destination dimensions and scaling constraints.
- `device_run()` is the mem2mem execution callback. It removes or peeks source buffers depending on deinterlacing/sequence mode, removes a destination buffer, optionally stages MMR/scaler coefficient config descriptors, adds output descriptors, input descriptors, sync CTDs, enables IRQs, maps the descriptor list, and submits it on VPDMA list 0.
- `vpe_irq()` handles list-complete and error interrupts, unmaps descriptor payloads, resets the descriptor list, updates motion-vector buffer roles, copies timestamps/flags/timecode, marks source and destination buffers done, advances sequence/field state, optionally runs another transaction in the same batch, and finishes the mem2mem job.
- Stop/release paths return queued and in-flight buffers, free motion-vector buffers, unmap/free descriptor buffers, release controls/fh/mem2mem context, unregister the device, and disable clocks/runtime PM.

## Dependencies

- V4L2 mem2mem framework, V4L2 controls, videobuf2 DMA-contig queues, media pixel-format helpers, and V4L2 selection/format ioctls.
- TI local helpers `vpdma.h`, `vpdma_priv.h`, `vpe_regs.h`, `sc.h`, and `csc.h`.
- Firmware `vpdma-1b8.bin`, platform resources named `vpe_top`, `vpdma`, `sc`, and `csc`, one platform IRQ, runtime PM, and MMIO access.
- DMA-coherent memory for deinterlacer motion-vector buffers.

## Integration Points

- Userspace integrates through a V4L2 mem2mem multiplanar video node supporting output/capture formats, selection, buffer queueing, stream on/off, and the custom buffers-per-job control.
- The V4L2 mem2mem scheduler calls `device_run()`, `job_ready()`, and `job_abort()` to manage hardware transactions.
- Scaler and CSC modules are programmed through local helper APIs and VPDMA configuration descriptors.
- VPDMA handles all memory/client transfers and synchronization; VPE only prepares descriptors and handles completion IRQs.

## Risks

- Deinterlacing keeps up to three source fields and two motion-vector buffers in rotation. Buffer lifetime mistakes can double-complete buffers or reuse a field too early.
- Descriptor list size must cover the largest deinterlacing path, including config descriptors, MV in/out, luma/chroma in/out, and sync CTDs.
- Source/destination size validation is split across format, selection, and stream-on paths; unsupported scaling may only fail at `STREAMON`.
- `device_run()` reports DMA-address acquisition failures but continues returning from the helper rather than aborting the whole list construction, so malformed descriptor lists are a risk if a buffer address is missing.
- Hardware state is cached by DMA address in `loaded_mmrs` and scaler coefficient addresses. Reusing buffers with changed contents requires `load_mmrs` or scaler load flags to be set correctly.
- Firmware callback registration means `/dev/video*` appears only after asynchronous VPDMA firmware loading succeeds.

## Test/Build Signals

- Build signal: the file must compile with V4L2 mem2mem, vb2 DMA-contig, VPDMA, scaler, CSC, and `vpe_regs.h` definitions enabled.
- Probe signal: successful logs include VPE resource mapping, IRQ request, VPDMA firmware load, and video device registration.
- Runtime signal: mem2mem jobs should complete list 0 IRQs, return source/destination buffers with copied timestamps/flags, and produce expected scaling/colorspace output.
- Coverage signal: tests should include packed YUV, coplanar NV12/NV16/NV21, RGB capture formats, crop/compose scaling, alternate and sequential interlaced fields, and `V4L2_CID_VPE_BUFS_PER_JOB`.
