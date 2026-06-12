# Research: sources/linux/drivers/media/pci/saa7134/saa7134-vbi.c

## Purpose

`saa7134-vbi.c` implements raw VBI capture for saa7134 video devices. It configures task A and task B VBI scaler windows, prepares vb2 buffers, programs DMA channels for both fields, and completes buffers only after both VBI fields have been captured.

## Important APIs/Data Structures

- Module parameters are `vbi_debug` and `vbibufs`.
- Constants `VBI_LINE_COUNT`, `VBI_LINE_LENGTH`, and `VBI_SCALE` define the captured VBI geometry and scaling.
- `task_init()` programs task-relative VBI start/stop, scale, phase, line length, and data-path registers.
- Queue callbacks are `queue_setup()`, `buffer_init()`, `buffer_prepare()`, and `buffer_activate()`, exposed as `const struct vb2_ops saa7134_vbi_qops`.
- Lifecycle/IRQ hooks are `saa7134_vbi_init1()`, `saa7134_vbi_fini()`, and `saa7134_irq_vbi_done()`.
- Per-device state includes `dev->vbi_q`, `dev->vbi_hlen`, `dev->vbi_vlen`, `dev->tvnorm`, and each buffer's `top_seen` flag.

## Control Flow

Core early init calls `saa7134_vbi_init1()`, which initializes the VBI DMA queue and timeout and clamps the requested buffer count. During vb2 queue setup, the driver computes VBI lines from the current TV norm, caps them at 17, uses 2048 bytes per line, and exposes a single plane sized for two fields.

Buffer preparation requires the first scatterlist offset to be page-aligned, validates plane size, sets payload, and builds the DMA page table. Activation programs both task A and task B VBI windows, sets raw data output format, programs RS DMA channels 2 and 3 to the two field offsets, starts DMA through `saa7134_set_dmabits()`, and arms the timeout.

The IRQ handler marks the top field as seen when status indicates it, waits for the subsequent field, completes the buffer with `VB2_BUF_STATE_DONE`, and advances the shared DMA queue. Finalization deletes the timeout timer.

## Dependencies

The file depends on saa7134 core DMA queue/page-table helpers, register definitions, V4L2/vb2 buffer APIs, current TV norm geometry, and core IRQ dispatch. It uses `saa7134_vb2_buffer_queue`, `saa7134_vb2_start_streaming`, and `saa7134_vb2_stop_streaming` from the shared video/vb2 support.

## Integration Points

- Core creates the VBI V4L2 node and assigns `dev->vbi_vbq` to it.
- Core `saa7134_set_dmabits()` enables VBI task and IRQ bits when `dev->vbi_q.curr` is active.
- Core IRQ dispatch routes RA0 status with VBI field bits to `saa7134_irq_vbi_done()`.
- VBI timeout recovery uses the common `saa7134_buffer_timeout()` path.
- TV norm changes affect queue setup by changing VBI vertical length.

## Risks

- VBI buffers require page-aligned DMA starts; nonaligned user buffers are rejected, and adding broader userptr support would need care.
- Both fields share one buffer with a `top_seen` state machine; missed IRQs can delay completion until timeout.
- Geometry is derived from the current TV norm at queue setup time, so changing standards while buffers are active may cause mismatched sizes.
- DMA channels 2 and 3 must stay coordinated with core task-enable and IRQ status bits.

## Test/Build Signals

- Build should verify the exported `saa7134_vbi_qops` integration with the video device setup.
- Runtime tests should open the VBI node, request buffers, stream raw VBI, and confirm payload size equals `vbi_hlen * vbi_vlen * 2`.
- Tests should cover PAL/NTSC-like norm changes before queue setup and streamoff/timeout cleanup.
- IRQ debug should show buffers completing after both fields, not after a single field.
