# Research: sources/linux/drivers/media/platform/renesas/rcar_fdp1.c

## Purpose

`rcar_fdp1.c` implements the Renesas R-Car Fine Display Processor v1 V4L2 mem2mem driver. It accepts video output buffers, deinterlaces or passes progressive frames through the FDP1 hardware, and emits capture buffers in YUV or selected RGB formats.

## Important APIs/Data Structures

- `struct fdp1_dev` owns the platform device, MMIO registers, IRQ, V4L2 device, mem2mem device, video node, job lists, and runtime PM/FCP integration.
- `struct fdp1_ctx` is the per-filehandle state: V4L2 controls, source/capture queue data, deinterlacing mode, field queues, previous-field tracking, and scratch motion-mask DMA memory.
- `struct fdp1_fmt`, `struct fdp1_q_data`, `struct fdp1_field_buffer`, `struct fdp1_buffer`, and `struct fdp1_job` describe supported formats, negotiated queue geometry, field-level DMA addresses, vb2 buffers, and hardware work items.
- Public driver surfaces are `fdp1_fops`, `fdp1_ioctl_ops`, `fdp1_qops`, and `m2m_ops`.

## Control Flow

Probe allocates `fdp1_dev`, maps registers, requests the IRQ, optionally obtains an FCP handle from `renesas,fcp`, initializes V4L2 and the mem2mem scheduler, registers a video node, enables runtime PM briefly, and reads the hardware version. Opening the device creates an `fdp1_ctx`, initializes V4L2 controls and two mem2mem vb2 queues, and takes a runtime PM reference.

Format ioctls validate source and capture formats separately. Output accepts progressive and interlaced field layouts; capture format is derived from output geometry and colorimetry. When streaming, `fdp1_m2m_device_run()` removes one source buffer, breaks it into fields, prepares as many `fdp1_job` entries as the deinterlacing mode allows, and calls `fdp1_device_process()` to program RPF/WPF, IPC, LUT, interrupt, and command registers. `fdp1_irq_handler()` clears FDP1 interrupts and calls `device_frame_end()` for normal completion or error.

## Dependencies

The driver depends on V4L2 mem2mem, videobuf2 DMA-contig memory, runtime PM, platform IRQ/MMIO helpers, clocks, device tree, and the R-Car FCP helper API. Hardware programming depends on many local register definitions and static LUT tables in this file.

## Integration Points

Userspace integrates through a V4L2 mem2mem video node with MPLANE output/capture queues, buffer streaming ioctls, and controls such as alpha, deinterlacing mode, and minimum capture buffers. In-kernel integration is through `module_platform_driver()`, OF compatible strings for R-Car FDP1 variants, and optional FCP power/control coupling.

## Risks

The main risks are field ordering mistakes, buffer lifetime errors across queued fields and jobs, and deinterlacing modes that need previous or next fields. Runtime abort and stop paths manipulate hardware, internal queues, and vb2 completion under locks; missing a job or field completion would leak buffers or complete them twice. Format propagation is also sensitive because RGB capture is only valid for selected source colorimetry combinations.

## Test/Build Signals

Build coverage comes from compiling the Renesas media platform driver with V4L2 mem2mem and vb2 DMA-contig enabled. Runtime signals include successful `/dev/video*` registration, hardware version logging from `FD1_IP_INTDATA`, clean STREAMON/STREAMOFF cycles, expected `V4L2_CID_MIN_BUFFERS_FOR_CAPTURE` behavior for interlaced input, and IRQ-driven completion without `VB2_BUF_STATE_ERROR` or queue-not-empty warnings.
