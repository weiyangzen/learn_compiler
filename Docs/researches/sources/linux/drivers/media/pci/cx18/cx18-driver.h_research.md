# Research: sources/linux/drivers/media/pci/cx18/cx18-driver.h

## Purpose
This is the central internal header for the cx18 driver. It defines device limits, card and stream IDs, debug infrastructure, DMA buffer geometry, VBI state, stream/MDL/queue types, DVB embedding, global device state, helper macros, and cross-file prototypes.

## Important APIs/Data Structures
Major structures include `struct cx18`, `struct cx18_stream`, `struct cx18_mdl`, `struct cx18_buffer`, `struct cx18_queue`, `struct cx18_dvb`, `struct cx18_in_work_order`, `struct vbi_info`, and `struct cx18_open_id`. Important constants define memory windows, stream types, card IDs, default buffer sizing, debug flags, stream/global flags, VBI sample geometry, and `CX18_MAX_MMIO_WR_RETRIES`. Helper macros include `CX18_DEBUG*`, `CX18_ERR/WARN/INFO`, `file2id()`, `cx18_raw_vbi()`, and V4L2 subdevice broadcast wrappers.

## Control Flow
The header has no direct runtime control flow, but it defines state machines used by fileops, stream code, mailbox completion, ioctl handling, firmware init, and probe/remove. Per-stream flags track claimed/streaming/internal/application/stop states, while global flags track firmware, radio, pause, init, and failure state.

## Dependencies
It pulls in Linux module, PCI, IRQ, I2C, workqueue, mutex/list/slab, V4L2, tuner, IR, DVB, videobuf2, `cx18-mailbox.h`, `cx18-av-core.h`, and `cx23418.h`.

## Integration Points
Every listed implementation file relies on this header. It is the shared representation used by PCI probe, V4L2 file handles, firmware mailboxes, DMA buffer queues, DVB demux delivery, GPIO/I2C subdevices, and controls.

## Risks
Because this file centralizes layout and flags, changes have broad ABI and concurrency effects. Flag collisions, stream ID changes, queue layout changes, or buffer-size mistakes can break firmware communication, user-visible devices, or DMA completion handling.

## Test/Build Signals
Build failures here are high fan-out. Runtime validation includes correct stream creation, clean capture start/stop, reliable mailbox handling, correct VBI geometry for 50/60 Hz, and coherent log/debug output.
