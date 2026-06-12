# Research: sources/linux/drivers/dma/sh/shdma-base.c

## Purpose
This file is the shared DMAengine base library for SH-family DMA controllers. It abstracts descriptor chaining, slave-ID reservation, runtime PM sequencing, threaded IRQ handling, residue/status reporting, and DMAengine callback wiring so controller-specific drivers only provide low-level channel operations through `struct shdma_ops`.

## Important APIs/Data Structures
- `enum shdma_desc_status` defines the shared descriptor lifecycle: `IDLE`, `PREPARED`, `SUBMITTED`, `COMPLETED`, and `WAITING`.
- The file operates on `struct shdma_dev`, `struct shdma_chan`, and `struct shdma_desc` from `linux/shdma-base.h`, plus controller hooks in `struct shdma_ops`.
- Global `shdma_slave_used` is a bitmap that enforces exclusive slave-ID allocation across all users of this base library.
- Core exported helpers are `shdma_chan_filter`, `shdma_reset`, `shdma_request_irq`, `shdma_chan_probe`, `shdma_chan_remove`, `shdma_init`, and `shdma_cleanup`.
- Shared DMAengine callbacks installed by `shdma_init()` are `shdma_alloc_chan_resources`, `shdma_free_chan_resources`, `shdma_prep_memcpy`, `shdma_prep_slave_sg`, `shdma_prep_dma_cyclic`, `shdma_config`, `shdma_terminate_all`, `shdma_tx_status`, and `shdma_issue_pending`.

## Control Flow
- `shdma_init()` validates that the controller driver supplied the mandatory `shdma_ops`, allocates the channel pointer array, initializes the DMA device channel list, and wires the shared DMAengine callbacks.
- Channel setup uses `shdma_chan_probe()` to initialize cookies, PM state, locks, descriptor queues, and the DMAengine channel list entry.
- `shdma_alloc_chan_resources()` optionally binds a slave ID, allocates a fixed array of 32 embedded controller-specific descriptors, initializes each descriptor’s async metadata, and places them on the `ld_free` list.
- Preparation paths normalize memcpy, slave SG, and cyclic transfers into chains of `shdma_desc` objects built by `shdma_prep_sg()`. Large transfers are split into chunks using controller `desc_setup()` and linked on the free list with sentinel cookies (`-EBUSY`, `-EINVAL`, `-ENOSPC`) until submit time.
- `shdma_tx_submit()` assigns a real cookie to the head descriptor, marks all chunks submitted, moves them to `ld_queue`, powers up the device with runtime PM when transitioning from idle, calls controller `setup_xfer()` if needed, and may immediately start the queue.
- `shdma_issue_pending()` either kicks `shdma_chan_xfer_ld_queue()` or records a pending PM state. The helper starts the first `DESC_SUBMITTED` descriptor when the controller hook says the channel is not busy.
- IRQ handling is split into `chan_irq()` and `chan_irqt()`. The top half delegates to controller `chan_irq()` to acknowledge or decide whether the thread should run. The thread marks the first matching submitted descriptor complete, starts the next queued descriptor, then runs `shdma_chan_ld_cleanup()` to invoke callbacks, recycle acked descriptors, keep cyclic descriptors alive, and drop the runtime PM reference when the queue empties.
- `shdma_terminate_all()` halts the controller, optionally records partial progress through `get_partial()`, and cleans all queued descriptors. `shdma_reset()` is a stronger path used from controller error/NMI handlers: it halts every channel, flushes all queues back to free lists, invokes callbacks for aborted descriptors, and reestablishes PM state.

## Dependencies
- DMAengine core and SH DMA base definitions from `linux/shdma-base.h`.
- Runtime PM for power-up/power-down around active queues.
- Generic IRQ and threaded IRQ APIs.
- Kernel bitmap, list, slab, and spinlock facilities.
- Controller-specific behavior supplied through `struct shdma_ops`.

## Integration Points
- Controller drivers integrate by calling `shdma_init()`, `shdma_chan_probe()`, and `shdma_request_irq()`, and by implementing `shdma_ops` methods such as `start_xfer`, `setup_xfer`, `set_slave`, `desc_setup`, `channel_busy`, `halt_channel`, `desc_completed`, and optional `get_partial` / `chan_irq`.
- Non-DT users can still pass a legacy `chan->private` `struct shdma_slave`; DT users rely on `shdma_chan_filter()` and later `dmaengine_slave_config()`.
- Clients see a normal DMAengine device, but the base library assumes exclusive slave IDs and a single shared slave-capable SHDMA family in the system.

## Risks
- The code uses subtle list topology to keep multi-chunk chains on the global free list until submit time; misuse by a controller driver can silently corrupt chaining.
- Runtime PM state transitions (`ESTABLISHED`, `BUSY`, `PENDING`) are interleaved with lock drops and `pm_runtime_barrier()`, so controller hooks must tolerate setup being re-entered after resets or failed bring-up.
- `shdma_chan_filter()` explicitly does not support multiple independent SHDMA slave-capable controllers sharing the generic filter model.
- Transfer status treats a missing cookie in the queue as `DMA_ERROR`, which is correct for aborted work but can surprise callers if cookies are mishandled elsewhere.
- Error-reset behavior invokes callbacks for aborted descriptors and forcibly resets queue state; controller drivers need to align their hardware recovery with that semantic.

## Test/Build Signals
- This file builds as a standalone module/base library with `module_init(shdma_enter)` and `module_exit(shdma_exit)`.
- Exported symbols indicate it is intended for reuse by multiple SH-family controller drivers.
- There are no direct self-tests in the file; operational validation comes from successful controller integration, correct IRQ registration, runtime PM transitions, and the many `dev_dbg`, `dev_warn`, `BUG_ON`, and error returns around queue corruption and setup failures.
