# Research: sources/linux/include/linux/dmaengine.h

## Purpose
This header defines the central Linux DMA engine client and provider API. It describes DMA capabilities, channels, descriptors, transaction preparation, metadata handling, completion status, termination semantics, channel lookup/request, and provider registration.

## Important APIs/data structures
- Core types include `dma_cookie_t`, `enum dma_status`, `enum dma_transaction_type`, `enum dma_transfer_direction`, `enum dma_ctrl_flags`, and `dma_cap_mask_t`.
- Transfer descriptions include `struct data_chunk`, `struct dma_interleaved_template`, `struct dma_vec`, `struct dma_slave_config`, and `struct dma_slave_caps`.
- Runtime/provider structures include `struct dma_chan`, `struct dma_chan_dev`, `struct dma_router`, `struct dma_async_tx_descriptor`, `struct dma_tx_state`, `struct dma_device`, and metadata operations in `struct dma_descriptor_metadata_ops`.
- Client helpers include `dmaengine_prep_slave_single()`, `dmaengine_prep_slave_sg()`, `dmaengine_prep_dma_cyclic()`, `dmaengine_prep_interleaved_dma()`, `dmaengine_prep_dma_memcpy()`, `dmaengine_prep_dma_memset()`, submit/issue/status helpers, pause/resume/terminate/synchronize helpers, channel request/release APIs, and descriptor reuse helpers.
- Provider APIs include `dma_async_device_register()`, `dma_async_device_unregister()`, channel register/unregister, and callback slots in `struct dma_device`.

## Control flow
Client flow is: request or find a channel, configure it if needed, prepare a descriptor through a capability-specific helper, optionally attach or retrieve descriptor metadata, submit the descriptor to get a cookie, call `dma_async_issue_pending()`, poll with `dmaengine_tx_status()` or wait helpers, then terminate/synchronize/release as needed. The helpers mostly validate `chan`, `chan->device`, and the relevant provider callback, then dispatch into `struct dma_device`.

Provider flow is: initialize `struct dma_device`, set capability masks and callback operations, register device/channels, allocate resources when channels are requested, create descriptors in prep callbacks, assign cookies in descriptor `tx_submit`, push work in `device_issue_pending`, report progress via `device_tx_status`, and release resources during unregister.

## Dependencies
The header depends on device model types, scatterlists, bitmaps, async transaction concepts, DMA mapping/unmap support, per-CPU stats, krefs, ID allocation, debugfs/seq file declarations through included types, and optional config gates such as `CONFIG_DMA_ENGINE`, `CONFIG_ASYNC_TX_DMA`, `CONFIG_ASYNC_TX_ENABLE_CHANNEL_SWITCH`, and `CONFIG_RAPIDIO_DMA_ENGINE`.

## Integration points
It is the contract between DMA controller drivers and client subsystems such as storage, networking, audio, display, crypto/offload, and memory-copy users. It also integrates with device tree/channel naming through `dma_request_chan()`, managed device lifetime through `devm_dma_request_chan()`, router teardown through `struct dma_router`, and async_tx capability selection.

## Risks
The API is callback-heavy, so missing provider callbacks return `NULL` or errors at runtime. Termination ordering is subtle: after `dmaengine_terminate_async()`, callers must use `dmaengine_synchronize()` before freeing memory or callback resources unless they used `dmaengine_terminate_sync()`. Descriptor metadata modes are mutually exclusive per descriptor. Cookie wraparound and residue reporting depend on provider correctness. Reusable descriptors require capability checks before reuse/free.

## Test/build signals
Compile coverage verifies callback signatures and config-dependent stubs. Runtime signals include successful channel requests, non-error cookies from `dmaengine_submit()`, `DMA_COMPLETE` status progression, correct residue values, clean termination synchronization, and provider registration/unregistration without dangling references.
