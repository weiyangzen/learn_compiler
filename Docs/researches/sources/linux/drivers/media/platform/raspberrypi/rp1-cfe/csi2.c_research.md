# Research: sources/linux/drivers/media/platform/raspberrypi/rp1-cfe/csi2.c

## Purpose
This file implements the RP1 CSI-2 DMA subdevice and register programming helpers. It configures CSI-2 channels, tracks optional discard/overflow errors, manages the DPHY receiver entry points, handles CSI-2 DMA interrupts, and exposes subdev format/routing operations.

## Important APIs/data structures
The public functions are `csi2_isr()`, `csi2_set_buffer()`, `csi2_set_compression()`, `csi2_start_channel()`, `csi2_stop_channel()`, `csi2_open_rx()`, `csi2_close_rx()`, `csi2_init()`, and `csi2_uninit()`. `struct csi2_device` from `csi2.h` stores MMIO base, DPHY data, bus configuration, channel line counts, media pads, subdev, and error counters. Register macros define channel control, buffer, frame-size, compression, status, and discard fields.

## Control flow
`csi2_init()` initializes error locks, probes the DPHY, creates debugfs files, sets one sink and four source pads, initializes a streams-capable V4L2 subdev, and registers it. Format setup initializes one default sink-to-source route; sink pad format changes propagate to the paired source stream, while source pad changes may select the sink code, a 16-bit remap, or a compressed remap. Routing validation permits only 1-to-1 routes with source stream ID zero.

At runtime, `csi2_open_rx()` enables selected error IRQs, starts the DPHY, and configures EOP-as-EOL behavior. `csi2_start_channel()` clears channel state, programs VC/DT, mode, frame size, packing, auto-arm, and FS/FE_ACK interrupts. `csi2_set_buffer()` writes length, stride, high address, then low address to latch double-buffered registers. `csi2_isr()` clears status, emits per-channel SOF/EOF signals, traces debug counters, and optionally accumulates discard/overflow statistics.

## Dependencies
The file depends on runtime PM for debugfs register reads, debugfs/seq_file, vb2 DMA-contig address conventions, the local format helpers in `cfe.h`, DPHY helpers from `dphy.h`, and tracepoints from `cfe-trace.h`.

## Integration points
`cfe.c` calls the runtime helpers when preparing jobs, starting/stopping channels, opening/closing receiver hardware, and dispatching interrupts. The CSI2 subdev participates in the media graph between the remote source and either video nodes or the PiSP FE subdev.

## Risks
Register programming order matters: address low write latches buffer registers, and stop writes address low twice because hardware requires it. Error tracking is optional and guarded by a module parameter, so normal operation may not expose discard causes. Routing and source format rules must stay aligned with `cfe-fmts.h` remap entries. Wrong VC/DT from the source frame descriptor causes silent non-capture.

## Test/build signals
Build signals include successful compilation with tracepoints and subdev streams support. Runtime signals include visible `csi2_regs` debugfs output, optional `csi2_errors`, valid subdev routing, channel FS/FE trace events, correct buffer DMA programming, no unexpected discard/overflow counts, and successful DPHY start/stop around streaming.
