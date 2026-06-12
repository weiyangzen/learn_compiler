# Research: sources/linux/drivers/dma/amd/ptdma/ptdma-dmaengine.c

## Purpose
`ptdma-dmaengine.c` adapts PTDMA and AE4DMA hardware queues into the generic DMAengine API. It handles virtual channel state, descriptor allocation, issue-pending logic, and variant-specific completion behavior.

## Important APIs/Data Structures
- Error handling for AE4:
  - `ae4_error_codes[]`
  - `ae4_check_status_error()`
- Descriptor/channel helpers:
  - `struct pt_dma_desc`
  - `struct pt_dma_chan`
  - `pt_alloc_dma_desc()`
  - `pt_create_desc()`
- DMAengine methods:
  - `pt_prep_dma_memcpy()`
  - `pt_prep_dma_interrupt()`
  - `pt_issue_pending()`
  - `pt_tx_status()`
  - `pt_pause()`, `pt_resume()`, `pt_terminate_all()`, `pt_synchronize()`
- Registration:
  - `pt_dmaengine_register()`
  - `pt_dmaengine_unregister()`

## Control Flow
- Descriptor preparation allocates a `pt_dma_desc`, fills an embedded `pt_cmd` passthrough request, and, for AE4, also queues that command on the target AE4 command list.
- `issue_pending()` pushes descriptors into the `virt-dma` queue and, when idle, starts execution by invoking `pt_cmd_callback()`.
- `pt_dma_start_desc()` resolves the correct command queue: classic PTDMA uses the single queue, AE4 uses the queue selected by channel ID.
- Classic PTDMA completion calls back through `pt_cmd_callback()`, which may start the next descriptor immediately.
- AE4 uses `pt_cmd_callback_work()`, where completion and cookie finalization are deferred to AE4 workqueue-driven command retirement.
- `pt_tx_status()` asks the active queue to refresh hardware completion/error state and then delegates final status computation to `dma_cookie_status()`.
- Registration creates one DMAengine channel for PTDMA or one per AE4 queue, sets capability bits (`DMA_MEMCPY`, `DMA_INTERRUPT`, `DMA_PRIVATE`), wires up `virt-dma`, and registers the device.

## Dependencies
- PTDMA core command execution in `ptdma-dev.c`.
- AE4 queue execution and work processing from `ae4dma-dev.c`.
- `virt-dma` and generic DMAengine internals.

## Integration Points
- This is the central shared layer that explains the `AMD_AE4DMA depends on AMD_PTDMA` Kconfig relationship.
- Debugfs and PCI layers are above and below this file respectively.

## Risks
- There are two completion models in one file: direct PTDMA completion and AE4 deferred workqueue completion. Mixing them increases maintenance complexity.
- Queue-full handling for AE4 uses a timeout/completion backpressure loop; bugs there could deadlock issue_pending paths.
- Address packing for AE4 descriptors differs from classic PTDMA and is easy to misread.

## Test/Build Signals
- `EXPORT_SYMBOL_GPL()` on AE4 error checking and DMAengine registration make this a shared backbone.
- Successful runtime registration should create DMAengine channels and debug roots for either PTDMA or AE4 variants.
