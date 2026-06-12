# Research: sources/linux/drivers/dma/virt-dma.h

## Purpose
This header defines the `virt-dma` programming model used by lightweight DMAengine drivers. It provides the core data structures and most of the queue-state inline helpers for allocated, submitted, issued, completed, terminated, and cyclic descriptors.

## Important APIs/data structures
- `struct virt_dma_desc`: embeds `struct dma_async_tx_descriptor`, a `dmaengine_result`, and a list node protected by `vc.lock`.
- `struct virt_dma_chan`: embeds `struct dma_chan`, a tasklet, a descriptor-free callback, a spinlock, five descriptor state lists, and an optional cyclic descriptor pointer.
- Key inline APIs:
  - `vchan_tx_prep()`: initializes a descriptor for DMAengine use and places it on `desc_allocated`.
  - `vchan_issue_pending()`: splices `desc_submitted` into `desc_issued`.
  - `vchan_cookie_complete()`: marks a descriptor complete and schedules callback handling.
  - `vchan_cyclic_callback()`: schedules a cyclic-period callback without final completion.
  - `vchan_terminate_vdesc()`: moves a descriptor to `desc_terminated` and clears `vc->cyclic` if needed.
  - `vchan_next_desc()`, `vchan_get_all_descriptors()`, `vchan_free_chan_resources()`, and `vchan_synchronize()`.

## Control flow
This header encodes the expected descriptor lifecycle. A driver allocates a hardware-specific object embedding `virt_dma_desc`, calls `vchan_tx_prep()`, and later DMAengine uses `vchan_tx_submit()` from the C file. Under lock, `vchan_issue_pending()` promotes submitted descriptors into the issued queue. Hardware completion paths call `vchan_cookie_complete()` or `vchan_cyclic_callback()`, both of which schedule the shared tasklet. Teardown uses `vchan_get_all_descriptors()` to drain all queues, `vchan_free_chan_resources()` to clear reuse flags before freeing, and `vchan_synchronize()` to kill the tasklet and free terminated cyclic descriptors safely.

## Dependencies
- Linux DMAengine, interrupt/tasklet, spinlock, and list APIs.
- Companion implementation in `virt-dma.c` for exported non-inline functions.
- Driver-provided `desc_free` callback for final object destruction.

## Integration points
- Included by many DMA controller drivers that want a queueing layer without reimplementing DMAengine bookkeeping.
- Works with the DMAengine descriptor reuse feature via `dmaengine_desc_test_reuse()` and `dmaengine_desc_clear_reuse()`.
- The header’s lock assertions document the required calling discipline for driver authors.

## Risks
- Callers must hold `vc.lock` for many helpers; misuse can corrupt internal list state.
- `vchan_synchronize()` assumes no new callbacks are scheduled after synchronization starts; drivers must enforce that ordering around interrupts and terminate paths.
- `vchan_get_all_descriptors()` drains every internal list, so using it in the wrong context can silently discard in-flight work.

## Test/build signals
- Build signal: this is header-only queue logic plus declarations for exported helpers.
- Review signal: any driver using `virt-dma` should map its hardware state machine onto these exact queues; mismatches usually show up as leaks, double callbacks, or terminated descriptors surviving synchronize.
