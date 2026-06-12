# Research: sources/linux/drivers/dma/virt-dma.c

## Purpose
This file supplies the generic runtime half of the `virt-dma` helper layer used by many DMAengine drivers. It centralizes descriptor submission, descriptor lookup/freeing, completion callback execution, and channel initialization so hardware-specific drivers can focus on register programming and interrupt handling.

## Important APIs/data structures
- `struct virt_dma_desc` and `struct virt_dma_chan` are declared in `virt-dma.h`; this C file implements their active behaviors.
- Exported APIs:
  - `vchan_tx_submit()`: assigns a cookie and moves a descriptor from `desc_allocated` to `desc_submitted`.
  - `vchan_tx_desc_free()`: frees a reusable descriptor explicitly.
  - `vchan_find_desc()`: searches the issued list for a cookie.
  - `vchan_dma_desc_free_list()`: releases every descriptor on a list through the channel’s `desc_free` callback.
  - `vchan_init()`: initializes cookie state, list heads, tasklet, and inserts the channel into `dma_device.channels`.
- `vchan_complete()` tasklet is the core callback dispatcher for completed and cyclic descriptors.

## Control flow
Hardware-specific drivers typically call `vchan_tx_prep()` from the header during descriptor preparation, then DMAengine calls back into `vchan_tx_submit()` here to move that descriptor into `desc_submitted`. Later, the hardware driver moves submitted descriptors to `desc_issued` using `vchan_issue_pending()` and eventually calls either `vchan_cookie_complete()` or `vchan_cyclic_callback()` from interrupt context. Those helpers schedule the tasklet configured by `vchan_init()`. `vchan_complete()` then detaches `desc_completed`, snapshots a pending cyclic callback if any, drops the lock, invokes callbacks, and either requeues reusable descriptors or calls the driver-provided `desc_free` method.

## Dependencies
- Linux DMAengine cookie/callback APIs.
- Tasklet and spinlock primitives.
- Driver-specific `desc_free` implementations supplied through `virt_dma_chan`.

## Integration points
- Exported with `EXPORT_SYMBOL_GPL`, making it a shared internal utility for many DMA controller drivers in `drivers/dma/`.
- Relies on `virt-dma.h` inline helpers for state transitions such as `vchan_issue_pending()` and `vchan_vdesc_fini()`.
- Integrates directly with `dma_device.channels`, so any driver using `vchan_init()` automatically registers its channel node into the DMAengine core list.

## Risks
- `vchan_find_desc()` only searches the issued list, so callers wanting visibility into submitted or completed-but-not-freed descriptors must use other state knowledge.
- Completion callback execution happens in tasklet context; drivers must guarantee they do not schedule new callbacks after synchronization begins.
- Reuse semantics are subtle: descriptors marked reusable are reinserted into `desc_allocated` rather than freed, which is correct but easy for driver authors to misuse.

## Test/build signals
- Build signal: this file is library-like support code with GPL exports rather than a standalone driver.
- Runtime signal: debug logs around submission/freeing can confirm descriptor lifecycle ordering.
- Functional signal: any `virt-dma` based driver depends on this tasklet to invoke callbacks and dispose of completed descriptors correctly; callback starvation usually points here or to driver misuse of the helper API.
