# Research: sources/linux/drivers/media/platform/amlogic/meson-ge2d/ge2d.c

## Purpose

This file implements the Amlogic Meson GE2D V4L2 memory-to-memory driver. It exposes a `/dev/video*` mem2mem device for RGB-family image copy and rotation/flip operations, manages vb2 DMA-contiguous queues, programs GE2D registers for each job, and completes jobs from the hardware interrupt.

## Important APIs/Data Structures

- `struct ge2d_fmt` maps V4L2 pixel formats to GE2D hardware format and color-map encodings, including alpha presence and bit depth.
- `struct ge2d_frame` stores one queue side's buffer pointer, V4L2 pix format, crop/compose rectangle, and selected GE2D format.
- `struct ge2d_ctx` is per-open state with V4L2 file handle, input/output frames, ctrl handler, sequence counters, and flip/rotate flags.
- `struct meson_ge2d` is device-global state with V4L2 device, mem2mem device, video device, regmap, clock, mutex, and current context.
- `ge2d_hw_start()` is the central hardware programming routine for source/destination DMA addresses, strides, formats, clips, ALU operation, and command start.

## Control Flow

- Probe maps MMIO, initializes regmap, requests IRQ, obtains reset and clock, deasserts reset, enables the clock, registers V4L2 device, creates a video device, initializes V4L2 mem2mem, and registers the video node.
- Open allocates a context, initializes default input/output frames, creates mem2mem queues, initializes controls, and attaches the control handler to the file handle.
- Format ioctls enumerate supported RGB formats, clamp dimensions to `MAX_WIDTH`/`MAX_HEIGHT`, align bytesperline, compute `sizeimage`, and propagate output dimensions to capture, accounting for 90/270 rotation swaps.
- Queue operations allocate one-plane DMA-contiguous buffers, set payload sizes, and enqueue them into V4L2 mem2mem scheduling.
- `device_run()` selects the next source and destination buffers, records the current context, and calls `ge2d_hw_start()`; `ge2d_isr()` detects non-busy status, removes both buffers, copies timestamp/timecode/flags, marks them done, and finishes the mem2mem job.

## Dependencies

- Uses V4L2 device, ioctl, event, controls, and memory-to-memory framework APIs.
- Uses videobuf2 V4L2 and DMA-contiguous memory operations.
- Uses regmap-mmio for register access, platform IRQ/resource APIs, reset controls, clocks, and OF matching.
- Consumes register definitions and ALU helpers from `ge2d-regs.h`.

## Integration Points

- Device tree compatible string is `amlogic,axg-ge2d`.
- Userspace integrates through a V4L2 M2M video node with OUTPUT and CAPTURE queues, `VIDIOC_*FMT`, `REQBUFS/QBUF/DQBUF`, stream on/off, crop/compose selection, and controls.
- Controls include `V4L2_CID_HFLIP`, `V4L2_CID_VFLIP`, and `V4L2_CID_ROTATE`; rotation updates capture geometry and hardware command flags.
- IRQ completion is required for V4L2 mem2mem scheduler progress.

## Risks

- The file explicitly lists missing features: scaling, simple half vertical scaling, YUV input, source global alpha, and colorspace conversion.
- `ge2d_buf_prepare()` does not check actual plane size before setting payload; queue setup size checks are relied upon.
- `ge2d_isr()` treats `!GE2D_GE2D_BUSY` as completion and does not clear a dedicated interrupt status in this file, so IRQ semantics depend on hardware/regmap behavior.
- Rotation and flip flag names map to GE2D source/destination command bits; mistakes here manifest as mirrored or swapped output rather than obvious errors.
- The probe path calls `platform_get_irq()` and then requests it without checking a negative IRQ separately, relying on request failure handling.

## Test/Build Signals

- Build signal: enabling `CONFIG_VIDEO_MESON_GE2D` should compile against V4L2 mem2mem, vb2 DMA-contig, regmap, reset, and clock APIs.
- Probe signal: successful resource map, IRQ request, reset deassert, clock enable, V4L2 mem2mem init, and video registration should log the registered node.
- Format signal: enumeration should expose the RGB formats in `formats[]`, with unsupported requests falling back to the first format.
- Runtime signal: paired OUTPUT/CAPTURE buffers should complete with copied timestamps/flags and increasing source/capture sequence counters after IRQ completion.
