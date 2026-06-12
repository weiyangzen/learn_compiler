# Research: sources/linux/drivers/dma/mediatek/mtk-cqdma.c

## Purpose
This file implements the MediaTek Command-Queue DMA controller as a dmaengine memcpy provider. It virtualizes multiple client channels onto a smaller set of physical channels, splits large memcpy operations into hardware-sized subtransactions, and uses per-physical-channel queues plus tasklets to serialize completions.

## Important APIs/data structures
- `struct mtk_cqdma_device`: top-level dmaengine device, clock handle, virtual-channel count, and physical-channel array.
- `struct mtk_cqdma_pchan`: physical channel state with MMIO base, IRQ, queue of active virtual descriptors, refcount, tasklet, and spinlock.
- `struct mtk_cqdma_vchan`: per-client virtual channel with `virt_dma_chan`, assigned physical channel, completion used for synchronization, and `issue_synchronize` flag.
- `struct mtk_cqdma_vdesc`: descriptor type used for both parent and child transactions; stores source, destination, length, residue, list node, and parent pointer.
- Hardware helpers: `mtk_dma_read/write/rmw/set/clr()`, `mtk_cqdma_poll_engine_done()`, `mtk_cqdma_hard_reset()`, `mtk_cqdma_start()`.
- dmaengine entry points: `mtk_cqdma_alloc_chan_resources`, `mtk_cqdma_free_chan_resources`, `mtk_cqdma_tx_status`, `mtk_cqdma_issue_pending`, `mtk_cqdma_prep_dma_memcpy`, `mtk_cqdma_terminate_all`.

## Control flow
- Probe allocates the controller object, reads optional DT `dma-requests` and `dma-channels`, maps one MMIO resource and one IRQ per physical channel, initializes all PCs and VCs, registers the async device and OF DMA controller, initializes hardware and tasklets, and logs registration.
- `mtk_cqdma_prep_dma_memcpy()` slices any transfer larger than `MTK_CQDMA_MAX_LEN` into multiple `mtk_cqdma_vdesc` objects. The first child acts as the parent descriptor returned to the client; later children link through `tx->next` and point their `parent` back to the first descriptor.
- `mtk_cqdma_alloc_chan_resources()` assigns each virtual channel to the least-referenced physical channel and enables/reset that PC on first use.
- `mtk_cqdma_issue_pending()` takes PC then VC locks, moves issued virtual descriptors into the physical queue, and starts the engine if the queue was previously empty.
- IRQ handling is shared across all physical channels. `mtk_cqdma_irq()` scans each PC for an interrupt flag, clears it, disables the corresponding IRQ line, and schedules the PC tasklet.
- The tasklet consumes one completed child descriptor via `mtk_cqdma_consume_work_queue()`, updates parent residue, completes the parent cookie once all children finish, starts the next queued child, runs dependencies, frees non-parent child descriptors, and re-enables the IRQ.
- `mtk_cqdma_terminate_all()` separates inactive descriptors from hardware-active ones. Active cleanup may block in `wait_for_completion()` until outstanding queued work for that VC drains.
- Remove kills VC and PC tasklets, disables interrupts and hardware, unregisters dmaengine and OF controller state.

## Dependencies
- Linux dmaengine core plus virt-dma (`../virt-dma.h`).
- Device tree integration through `of_dma_xlate_by_chan_id`.
- Runtime PM and clock management for the CQDMA clock.
- Platform resources: one MMIO resource and one IRQ per physical DMA channel, plus DT properties `dma-requests` and `dma-channels`.

## Integration points
- Exposes a platform driver matched on `"mediatek,mt6765-cqdma"`.
- Registers as a dmaengine provider with `DMA_MEMCPY` capability, 4-byte width support, segment residue granularity, and memory-to-memory direction only.
- Hooks into async-tx style chaining through descriptor `tx->next` and `DMA_RESIDUE_GRANULARITY_SEGMENT`.
- OF clients acquire virtual channels by numeric channel ID via `of_dma_xlate_by_chan_id`.

## Risks
- Resource release may block: active descriptor cleanup waits for queued work to drain because the hardware stop path is effectively deferred until software queue completion.
- Lock ordering is subtle and intentional: PC lock must nest outside VC lock to match IRQ/tasklet paths. Future changes that invert this order risk deadlock.
- Shared IRQ handler loops over all physical channels on each interrupt, which is simple but can add latency under heavy load.
- Parent/child descriptor splitting means failure in the middle of a large memcpy could leave partially completed state while the public cookie tracks only the parent.
- `mtk_cqdma_hw_init()` and `mtk_hsdma_hw_init()` style PM code uses `pm_runtime_get_sync()` without checking that exact return value path; error handling mostly hinges on clock enable and reset success.

## Test/build signals
- Built when `CONFIG_MTK_CQDMA` is enabled from the local Kconfig/Makefile.
- Compile-time signals include reliance on `DMA_VIRTUAL_CHANNELS` and `ASYNC_TX_ENABLE_CHANNEL_SWITCH`.
- Runtime health signals:
  - successful `dma_async_device_register()` and `of_dma_controller_register()`
  - successful hard resets during init
  - lack of timeout logs from `mtk_cqdma_poll_engine_done()`
- Functional testing should focus on large memcpy splitting, concurrent VC-to-PC mapping, residue reporting, and teardown during in-flight work.
