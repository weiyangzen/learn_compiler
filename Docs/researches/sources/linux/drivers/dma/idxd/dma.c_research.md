# Research: sources/linux/drivers/dma/idxd/dma.c

## Purpose
This file binds enabled kernel IDXD work queues to the Linux DMAEngine API. It prepares hardware descriptors for interrupt and memcpy operations, submits them directly to a work queue, completes DMAEngine transactions, and registers/unregisters DMA channels per work queue.

## Important APIs/data structures
- Core completion helper: `idxd_dma_complete_txd()`.
- Descriptor builders: `op_flag_setup`, `idxd_prep_desc_common`, `idxd_dma_prep_interrupt`, `idxd_dma_submit_memcpy`.
- DMAEngine callbacks: `idxd_dma_alloc_chan_resources`, `idxd_dma_free_chan_resources`, `idxd_dma_tx_status`, `idxd_dma_issue_pending`, `idxd_dma_tx_submit`, `idxd_dma_terminate_all`, `idxd_dma_synchronize`.
- Device/channel registration: `idxd_register_dma_device`, `idxd_unregister_dma_device`, `idxd_register_dma_channel`, `idxd_unregister_dma_channel`.
- Subdriver hooks: `idxd_dmaengine_drv_probe`, `idxd_dmaengine_drv_remove`, exported `idxd_dmaengine_drv`.
- Uses `struct idxd_dma_dev`, `struct idxd_dma_chan`, `struct idxd_desc`, and `struct idxd_wq` from [idxd.h](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/idxd.h).

## Control flow
- Global DMAEngine registration begins in `idxd_register_dma_device()`, which allocates `idxd_dma_dev`, initializes DMAEngine capabilities (`DMA_INTERRUPT`, `DMA_PRIVATE`, optional `DMA_MEMCPY`, completion-no-order), installs callback methods, registers the device, and stores it on the parent `idxd_device`.
- When a WQ config device binds to the `dmaengine` subdriver, `idxd_dmaengine_drv_probe()` verifies the parent device is enabled and the configured driver name matches, sets the WQ type to kernel, enables the WQ through `idxd_drv_enable_wq()`, then registers one DMA channel on that WQ.
- `idxd_register_dma_channel()` allocates an `idxd_dma_chan`, appends it to the global DMAEngine device’s channel list, initializes each preallocated `idxd_desc`’s `dma_async_tx_descriptor`, and registers the channel with the DMAEngine core.
- Submit path: prep functions allocate an `idxd_desc` from the WQ, fill a hardware descriptor (`NOOP` for interrupt or `MEMMOVE` for memcpy), and return the embedded async descriptor. `idxd_dma_tx_submit()` assigns the cookie and immediately calls `idxd_submit_desc()`, so `issue_pending()` is intentionally a no-op.
- Completion path: `idxd_dma_complete_txd()` translates device completion status and teardown context into `dmaengine_result`, retries invalid interrupt handles when supported, completes the cookie/callback, unmaps DMA mappings, and frees the descriptor when requested.
- Remove path: `idxd_dmaengine_drv_remove()` quiesces the WQ, unregisters the DMA channel, disables the WQ, and leaves device-wide DMAEngine registration to the parent `idxd` device driver.

## Dependencies
- Common IDXD state and helper APIs from [idxd.h](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/idxd.h).
- WQ enable/disable/flush logic from [device.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/device.c).
- Descriptor allocation/submission helpers implemented outside this file but declared in [idxd.h](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/idxd.h).

## Integration points
- Provides the `dmaengine` subdriver object that registers on the `dsa` bus.
- Depends on the parent `idxd` device driver from [device.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/device.c) to create and enable the base device before any WQ can be bound.
- Shares completion semantics with teardown paths in [device.c](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/dma/idxd/device.c), which call back into `idxd_dma_complete_txd()`.

## Risks
- `idxd_dma_tx_status()` always returns `DMA_OUT_OF_ORDER`, reflecting hardware semantics but limiting client introspection.
- Because `tx_submit()` immediately enqueues to hardware, client assumptions about deferred `issue_pending()` semantics do not apply.
- Completion retry for invalid interrupt handles can recurse into resubmission behavior outside this file, so teardown paths must be careful to quiesce first.

## Test/build signals
- Successful probe of the `dmaengine` subdriver indicates that device enable, WQ enable, DMA descriptor preallocation, and channel registration all succeeded.
- Build-time signal includes correct export of `idxd_dmaengine_drv`.
