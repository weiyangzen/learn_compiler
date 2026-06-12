# Research: sources/linux/drivers/staging/media/meson/vdec/vdec.c

## Purpose
This file implements the main V4L2 mem2mem device for the Amlogic Meson video decoder. It owns device probing, video node registration, queue setup, stream start/stop, format negotiation, control/event support, IRQ dispatch, runtime session state, and integration between ESParser, VDEC engine ops, and codec ops.

## Important APIs/Data Structures
- `SIZE_VIFIFO` defines a 16 MiB parsed-bitstream FIFO backing allocation.
- `amvdec_get_output_size()` exports aligned output plane sizing.
- `vdec_m2m_ops`, `vdec_vb2_ops`, `vdec_ioctl_ops`, and `vdec_fops` implement the V4L2 mem2mem device interface.
- Session helpers manage output/capture queue setup, buffer recycling thread, stream power-on/off, canvas/timestamp/recycle cleanup, and source-change resume.
- Probe builds `struct amvdec_core`, maps registers, acquires clocks/reset/canvas/syscon resources, initializes ESParser, registers IRQs, V4L2 device, mem2mem device, and video device.
- IRQ handlers dispatch to the current session's codec ISR callbacks.

## Control Flow
Open allocates and initializes an `amvdec_session`, default formats, controls, locks/lists/work, file handle, and mem2mem context. Format ioctls clamp dimensions, select output codec format, choose capture format, propagate colorspace metadata, and reject changes when queues are busy. Queue setup sizes source and capture planes and enforces minimum capture buffer counts based on codec requirements. Start streaming waits until output is active, handles source-change resume when capture restarts, allocates VIFIFO, resets session counters/state, powers clocks and VDEC engine, starts recycle thread if needed, marks the core current session, and schedules parser work. Stop streaming stops recycle/power if active, frees VIFIFO/canvases/timestamps/private codec state, returns queued buffers, and clears stream flags. Device-run schedules ESParser work. Probe and remove manage the global platform driver lifecycle.

## Dependencies
This file depends on platform device/OF matching, clocks, MMIO, regmap syscon, interrupts, kthreads, V4L2 ioctl/event/ctrl/mem2mem/device APIs, VB2 DMA-contig, ESParser, helper functions, and platform-specific format/revision data from `vdec_platform.h` through `vdec.h`.

## Integration Points
It is the central integration point for all listed Meson VDEC files. Codec ops from MPEG/H.264/VP9 are invoked through selected output format entries. VDEC engine ops such as `vdec_1_ops` power/configure hardware. ESParser feeds source buffers. Helper code handles register access, canvas mapping, timestamp matching, source-change events, and aborts. The media userspace surface is a single V4L2 mem2mem video node.

## Risks
The driver supports one active session through `core->cur_sess`; concurrent users are serialized by returning `-EBUSY` at stream start. Stop paths must coordinate recycle thread, delayed parser work, IRQ inactivity, drain callbacks, and queued-buffer ownership. `vdec_wait_inactive()` waits for 50 ms of no IRQ, which is heuristic. Source-change resume depends on userspace reconfiguring capture and on codec `resume()` behavior. Queue setup for YUV420M sets plane sizes/bytesperline in a way that should be validated against V4L2 expectations. Probe resource ordering is broad, so cleanup correctness matters.

## Test/Build Signals
Build signals include successful linking of mem2mem, VB2, ESParser, platform data, engines, and codec ops. Runtime validation should cover probe on supported compatibles, video node creation, `VIDIOC_QUERYCAP`, format enum/try/set/get, request buffers/streamon for output and capture, decode for each supported codec, source-change events, EOS events, abort paths, streamoff cleanup, and single-session `-EBUSY` behavior.
