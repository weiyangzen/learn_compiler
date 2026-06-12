# Research: sources/linux/drivers/gpu/host1x/intr.c

## Purpose
Maintains ordered syncpoint fence queues and bridges hardware threshold interrupts to dma_fence signaling.

## Important APIs/data structures
`host1x_intr_init()`, `host1x_intr_start()`, `host1x_intr_stop()`, `host1x_intr_handle_interrupt()`, `host1x_intr_add_fence_locked()`, and `host1x_intr_remove_fence()` operate on per-syncpoint `host1x_fence_list` state.

## Control flow
Fences are inserted in threshold order. The hardware threshold is programmed to the earliest fence and enabled, or disabled when the list is empty. Interrupt handling loads the syncpoint value, signals all expired fences in order, then arms the next threshold.

## Dependencies
Depends on clock rate, IRQ registration in hardware ops, spinlocks, syncpoint load helpers, and fence signaling.

## Integration points
Used by dma_fence enable-signaling and timeout cancellation, initialized from `dev.c`, and started/stopped across runtime PM.

## Risks
Ordering by signed threshold deltas must handle wraparound. Locking must coordinate ISR, timeout removal, and dma_fence callbacks without list corruption.

## Test/build signals
Runtime signals are wait/fence completion, threshold IRQ activity, and no stale interrupt enablement after queues empty.
