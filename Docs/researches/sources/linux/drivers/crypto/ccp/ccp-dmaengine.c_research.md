# Research: sources/linux/drivers/crypto/ccp/ccp-dmaengine.c

## Purpose
This file exposes the CCP as a DMAengine provider for memory-to-memory copies and interrupt descriptors. It translates DMA transactions into chains of CCP passthrough commands, tracks descriptor lifecycle across created/pending/active/complete lists, and manages channel registration and teardown.

## Important APIs/Data Structures
- Module parameters: `dma_chan_attr`, `dmaengine`, plus `ccp_get_dma_chan_attr`.
- Resource management: `ccp_free_cmd_resources`, `ccp_free_desc_resources`, `ccp_free_chan_resources`, `ccp_cleanup_desc_resources`, `ccp_do_cleanup`.
- Descriptor execution: `ccp_issue_next_cmd`, `ccp_free_active_cmd`, `__ccp_next_dma_desc`, `ccp_handle_active_desc`, `__ccp_pending_to_active`, `ccp_cmd_callback`.
- DMAengine hooks: `ccp_tx_submit`, `ccp_prep_dma_memcpy`, `ccp_prep_dma_interrupt`, `ccp_issue_pending`, `ccp_tx_status`, `ccp_pause`, `ccp_resume`, `ccp_terminate_all`.
- Registration: `ccp_dmaengine_register`, `ccp_dmaengine_unregister`, `ccp_dma_release`, `ccp_dma_release_channels`.

## Control Flow
`ccp_dmaengine_register` allocates per-channel state, creates slab caches for DMA commands and descriptors, configures the `struct dma_device`, initializes one DMA channel per CCP command queue, installs DMAengine method pointers, and registers the provider unless the `dmaengine` module parameter disables it.

A memcpy request flows through `ccp_prep_dma_memcpy`, which fabricates single-entry source/destination scatterlists and passes them to `ccp_create_desc`. That helper walks source and destination SGs in lockstep, splits the transfer into minimal passthrough commands, creates a `struct ccp_dma_cmd` for each segment, and hangs them off a newly allocated `struct ccp_dma_desc`.

After `ccp_tx_submit` moves the descriptor to the pending list, `ccp_issue_pending` promotes pending descriptors to active and primes execution by calling `ccp_cmd_callback(desc, 0)`. Each actual hardware completion re-enters `ccp_cmd_callback`, which advances through the command chain, marks descriptors complete or error, invokes DMAengine callbacks/dependencies, and schedules cleanup of acknowledged completed descriptors.

## Dependencies
- Linux DMAengine core, DMA mapping, scatterlist helpers, tasklets, and slab caches.
- Base CCP command submission through `ccp_enqueue_cmd`.
- Internal passthrough command format from `<linux/ccp.h>` and `ccp-dev.h`.

## Integration Points
- Registered by `ccp-dev-v3.c` and `ccp-dev-v5.c` during device initialization.
- Uses one DMAengine channel per CCP hardware queue.
- Operates on top of the generic CCP passthrough engine, not a separate copy engine.

## Risks
- The provider decomposes DMA transfers into many small CCP passthrough commands, so large or fragmented copies can create high command overhead.
- Pause and terminate paths are explicitly incomplete (`TODO` comments), so semantics under cancellation or in-flight pause are weak.
- Resource lifetime is list-heavy and concurrent; descriptor or command leaks would accumulate in slab caches.

## Test/Build Signals
- Build signals: DMAengine capability bits advertise `DMA_MEMCPY` and `DMA_INTERRUPT`, with optional `DMA_PRIVATE` based on vdata and module parameter overrides.
- Runtime signals: debug traces on descriptor/cmd lifecycle and successful `dma_async_device_register`.
- Validation should cover memcpy, interrupt descriptors, pause/resume, terminate-all, channel-private/public policy, and cleanup of acknowledged completed descriptors.
