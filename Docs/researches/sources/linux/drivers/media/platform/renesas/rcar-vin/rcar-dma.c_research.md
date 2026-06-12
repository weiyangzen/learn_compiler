# Research: sources/linux/drivers/media/platform/renesas/rcar-vin/rcar-dma.c

## Purpose
This file implements VIN hardware programming, crop/compose/scaler setup, interrupt-driven capture, videobuf2 queue operations, stream start/stop, CSI channel routing, and alpha register updates for the R-Car VIN driver.

## Important APIs/data structures
- Register macros cover VIN main control/status, frame capture, clipping, stride, memory-base slots, interrupt status/enable, data mode, CSI IFMD routing, and UDS scaler registers.
- `struct rvin_buffer` wraps `vb2_v4l2_buffer` with a queue list node.
- `rvin_scaler_gen2()`, `rvin_scaler_gen3()`, and `rvin_crop_scale_comp()` program crop, post-clip, stride, and scaler registers.
- `rvin_setup()` converts active V4L2 field, bus code, output pixel format, colorspace, and interface type into VIN register settings.
- `rvin_irq()` handles frame-start and frame/end capture interrupts, returns completed buffers, fills hardware slots, and drops frames to scratch buffers when userspace is late.
- `rvin_start_streaming()`, `rvin_stop_streaming()`, `rvin_dma_register()`, and `rvin_dma_unregister()` are exported to the core.
- `rvin_set_channel_routing()` programs CSI channel selection on master VIN instances.

## Control flow
`rvin_dma_register()` registers the V4L2 device, initializes mutex/spinlock/list state, sets up a single-plane `VIDEOBUF2_DMA_CONTIG` capture queue, and requests the shared IRQ. Queue setup validates buffer size, buffer prepare sets payload, and buffer queue appends user buffers under `qlock`.

Starting streaming allocates a coherent scratch buffer, validates and starts the upstream subdevice pipeline, resets sequence state, fills all hardware slots from queued buffers or scratch memory, calls `rvin_setup()`, applies crop/scale/compose, and enables continuous capture. The IRQ clears status, emits frame-sync events, waits for slot 0 synchronization at sequence zero, completes the captured slot buffer or drops scratch frames, increments sequence, and refills the slot. Stopping repeatedly disables capture until hardware is inactive, stops the upstream pipeline, disables interrupts, returns hardware and queued buffers, and frees scratch memory.

## Dependencies
This file depends on MMIO accessors, IRQ handling, spinlocks, DMA coherent allocation, videobuf2 DMA-contig memory operations, V4L2 pipeline and subdev stream APIs, media pad discovery, runtime PM for routing writes, and shared VIN state/types from `rcar-vin.h`.

## Integration points
`rcar-core.c` calls registration, unregister, routing, scaler, stream, and alpha helpers. `rcar-v4l2.c` controls active format, crop, compose, and alpha; those fields are consumed here during hardware setup. Upstream media subdevices are enabled/disabled via `v4l2_subdev_enable_streams()` and `v4l2_subdev_disable_streams()`.

## Risks
Buffer-slot management is interrupt-sensitive and protected by `qlock`; ordering bugs can return the wrong frame or overwrite a live slot. Scratch-buffer fallback keeps hardware running but silently drops frames. Format validation must agree with V4L2 ioctl negotiation or streaming returns `-EPIPE`. Address composition must preserve 128-byte alignment. Gen3/Gen4 NV12 scaling is explicitly rejected. Stop waits are bounded and log if hardware remains active.

## Test/build signals
Build signals are successful linkage with the core and V4L2 files. Runtime signals include initialized vb2 queue, IRQ delivery, frame-sync events, monotonically increasing sequence numbers, no "buffer too small" errors, no hardware stop timeout, successful stream-on/stream-off through media pipelines, and correct CHSEL routing writes when CSI links are enabled.
