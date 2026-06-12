# Research: sources/linux/crypto/async_tx/async_memcpy.c

## Purpose
Implements an async-transaction wrapper for page-to-page memcpy that opportunistically offloads the copy to a DMA engine and falls back to synchronous CPU copying when needed.

## Important APIs/data structures
- Exported `async_memcpy()`: the only public API in the file.
- Uses `struct async_submit_ctl` for dependency/callback control.
- Uses `struct dmaengine_unmap_data` to manage DMA mappings for source and destination pages.

## Control flow
- `async_memcpy()` chooses a channel with `async_tx_find_channel(..., DMA_MEMCPY, ...)`.
- If a DMA device is available and alignment constraints pass, it maps the pages, prepares a DMA memcpy descriptor, attaches unmap metadata, and submits through `async_tx_submit()`.
- Otherwise it waits for dependent transactions with `async_tx_quiesce()`, maps the pages into the CPU, performs `memcpy()`, unmaps them, and finishes through `async_tx_sync_epilog()`.
- In both cases any temporary DMA mapping metadata is released with `dmaengine_unmap_put()`.

## Dependencies
- Async transaction core from `<linux/async_tx.h>`.
- DMA-mapping infrastructure and highmem page mapping helpers.

## Integration points
- Used by RAID recovery code and any kernel caller that wants dependency-aware page memcpy with DMA offload when possible.
- Relies on `async_tx.c` for channel selection and dependency submission semantics.

## Risks
- Correctness depends on DMA alignment checks and proper mapping direction flags.
- CPU fallback must preserve dependency ordering to match DMA semantics.
- The API works on `struct page` plus offsets rather than arbitrary virtual buffers, so caller setup matters.

## Test/build signals
- Build signal: compiled when `CONFIG_ASYNC_MEMCPY` is enabled.
- Runtime signal: exports `async_memcpy`.
- Debug signal: emits `(async)` vs `(sync)` `pr_debug` traces.
