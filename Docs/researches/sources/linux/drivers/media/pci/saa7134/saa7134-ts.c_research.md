# Research: sources/linux/drivers/media/pci/saa7134/saa7134-ts.c

## Purpose

`saa7134-ts.c` implements the shared transport-stream DMA path for saa7134 MPEG-capable boards. It provides vb2 queue operations, TS hardware initialization, TS start/stop sequencing, DMA channel 5 programming, and IRQ completion for generic TS consumers such as DVB and Empress.

## Important APIs/Data Structures

- Module parameters are `ts_debug`, `tsbufs`, and `ts_nr_packets`.
- `saa7134_ts_qops` exports queue setup, buffer init, buffer prepare, buffer queue, and stop-streaming callbacks.
- Exported helpers include `saa7134_ts_buffer_init()`, `saa7134_ts_buffer_prepare()`, `saa7134_ts_queue_setup()`, `saa7134_ts_start_streaming()`, `saa7134_ts_stop_streaming()`, and `saa7134_ts_qops`.
- Hardware lifecycle functions are `saa7134_ts_init_hw()`, `saa7134_ts_init1()`, `saa7134_ts_stop()`, `saa7134_ts_start()`, `saa7134_ts_fini()`, and `saa7134_irq_ts_done()`.
- Per-device state includes `dev->ts`, `dev->ts_q`, `dev->ts_field`, and `dev->ts_started`.

## Control Flow

Core early init calls `saa7134_ts_init1()` for MPEG-capable cards. It clamps buffer count and packet count parameters, initializes the TS DMA queue and timeout, sets `need_two` so activation can program alternating top/bottom DMA addresses, allocates the page table, and initializes TS hardware.

When vb2 prepares a buffer, `saa7134_ts_buffer_prepare()` validates plane size, sets payload to `TS_PACKET_SIZE * nr_packets`, records the field, and builds the DMA page table. Buffer activation toggles `dev->ts_field`, programs RS channel 5 BA1/BA2 to current and next buffers, enables DMA bits, arms the timeout, and starts TS hardware if not already running.

Streaming start rejects TS capture when planar video capture is busy because both share DMA resources, returning queued buffers to `VB2_BUF_STATE_QUEUED`. Stop disables the TS interface and delegates shared queue cleanup to `saa7134_stop_streaming()`. IRQ completion checks the field bit in status, completes the active buffer only after the expected half, and advances the queue.

## Dependencies

The file depends on saa7134 core DMA/page-table helpers, register definitions, vb2 DMA SG memory, board TS metadata such as parallel/serial mode and `ts_force_val`, timers, and IRQ dispatch from the core or MPEG ops.

## Integration Points

- DVB and Empress queues reuse `saa7134_ts_qops` and shared TS helpers.
- Core `saa7134_set_dmabits()` enables task and IRQ bits when `dev->ts_q.curr` is active.
- Core IRQ dispatch calls `dev->mops->irq_ts_done()` if provided, otherwise `saa7134_irq_ts_done()`.
- GO7007 uses the same TS hardware but supplies a custom IRQ handler and manual stream setup.
- Suspend/resume requeues the TS queue and calls `saa7134_ts_init_hw()` through core resume paths.

## Risks

- TS and planar video share DMA channel resources; missing busy checks in alternate paths could corrupt capture.
- `need_two` queue activation relies on a next buffer for stable double-buffer programming, so underruns need timeout/IRQ recovery to be correct.
- Field/status bit interpretation controls when buffers are completed; a wrong bit test causes half-buffer or delayed completion bugs.
- The page-table allocation in init has no local error handling in this file.
- Serial versus parallel TS setup is entirely board metadata driven.

## Test/Build Signals

- Build should validate exported TS symbols against DVB, Empress, and core modules.
- Runtime tests should cover DVB/Empress streaming with MMAP and READ, streamoff, timeout recovery, and planar-video conflict returning `-EBUSY`.
- Hardware tests should include both parallel and serial TS boards.
- IRQ debug should show alternating top/bottom completions without lost-buffer warnings.
