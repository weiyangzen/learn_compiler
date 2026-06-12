# Research: sources/linux/drivers/dma/qcom/hidma_ll.c

## Purpose
This file implements the low-level Qualcomm HIDMA ring engine. It owns hardware reset/setup, TRE and EVRE ring allocation and programming, queueing to the transfer ring, interrupt consumption from the event ring, and translation of hardware completions into software callbacks.

## Important APIs/Data Structures
- Register block definitions for TRCA and EVCA describe the hardware programming model: control/status, ring base/length, doorbells, interrupt status/clear/enable, and event write pointer.
- `struct hidma_lldev` from `hidma.h` is the core object: TRE pool, pending TRE list, coherent rings, offsets, lock, tasklet, and handoff FIFO.
- `hidma_ll_request()` and `hidma_ll_free()` reserve or release a software TRE slot.
- `hidma_ll_set_transfer_params()` writes the local TRE image for memcpy/memset requests.
- `hidma_ll_queue_request()` copies one TRE into the hardware ring and tracks it in `pending_tre_list`.
- `hidma_ll_inthandler()` and `hidma_ll_inthandler_msi()` dispatch to `hidma_ll_int_handler_internal()` and `hidma_handle_tre_completion()`.
- `hidma_ll_setup()`, `hidma_ll_enable()`, `hidma_ll_disable()`, `hidma_ll_reset()`, `hidma_ll_init()`, and `hidma_ll_uninit()` manage the hardware lifecycle.

## Control Flow
- Initialization begins in `hidma_ll_init()`: validate resources, overprovision `nr_tres` by one entry, allocate TRE pool and pointer tracking arrays, allocate and align coherent TRE/EVRE rings, create the handoff FIFO, then call `hidma_ll_setup()`.
- `hidma_ll_setup()` clears IRQs, resets both event and transfer channels, programs ring base/length registers, configures interrupt mode with `hidma_ll_setup_irq()`, and enables both channels.
- The front-end fills a reserved `hidma_tre` and calls `hidma_ll_queue_request()`, which copies the local TRE image into the transfer ring, records it in `pending_tre_list`, increments `pending_tre_count`, and advances the ring write offset.
- `hidma_ll_start()` rings the transfer doorbell with the current write offset.
- On completion IRQ, `hidma_ll_inthandler()` reads enabled causes and repeatedly calls `hidma_ll_int_handler_internal()`. Normal completions clear the cause then consume EVRE entries; error causes clear IRQs, disable the channel, and force-complete all pending TREs as failed.
- `hidma_handle_tre_completion()` walks EVREs from the last processed offset to the hardware write pointer, extracts error info/code, maps each EVRE to the oldest pending TRE through `hidma_post_completed()`, and updates the EVRE doorbell.
- `hidma_post_completed()` removes the TRE from pending tracking, records status, pushes it into the FIFO, and schedules the tasklet `hidma_ll_tre_complete()`, which finally invokes the front-end callback.

## Dependencies
- Depends on `hidma.h` shared structures and the DMAengine status enum.
- Uses coherent DMA memory, relaxed MMIO access, tasklets, `kfifo`, `readl_poll_timeout()`, and atomic counters.
- Assumes the front-end (`hidma.c`) owns high-level descriptor lifecycle and callback semantics, while this file owns hardware sequencing.

## Integration Points
- This is the core service layer consumed by `hidma.c` for all data-path operations.
- Interrupt mode is selectable between wired and MSI via `hidma_ll_setup_irq()`, allowing the same completion logic to serve both platform configurations.
- Debug and status reporting in `hidma_dbg.c` directly inspect rings and offsets maintained here.

## Risks
- Completion ordering depends on the invariant that EVRE order matches queued TRE order; corruption in `pending_tre_list` or offsets will misattribute completions.
- The driver purposely uses relaxed MMIO for performance and documents that the ordering assumptions are hardware-specific, making this code risky to reuse or modify generically.
- Error handling globally disables the channel and marks all pending TREs failed, so one hardware fault can abort unrelated queued work.
- Ring alignment is adjusted by pointer arithmetic after allocation; mistakes in future size changes could break coherent ring programming subtly.

## Test/Build Signals
- Build signal: this file is required for the HIDMA channel driver to link because it supplies the entire low-level API declared in `hidma.h`.
- Runtime signal: healthy operation requires successful ring allocation, reset/enable poll success, rising `pending_tre_count` during submission, and EVRE interrupts that drain completions without hitting the error mask.

