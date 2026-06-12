# Research: sources/linux/drivers/dma/dmaengine.h

## Purpose
This private header provides inline helper utilities for DMAEngine driver implementations. It is not the public client API; it centralizes cookie tracking, residue helpers, callback extraction/invocation, and access to a few DMAEngine core helpers.

## Important APIs/data structures
- Cookie helpers:
  - `dma_cookie_init()`
  - `dma_cookie_assign()`
  - `dma_cookie_complete()`
  - `dma_cookie_status()`
- Residue helpers:
  - `dma_set_residue()`
  - `dma_set_in_flight_bytes()`
- Callback helpers built around `struct dmaengine_desc_callback`:
  - `dmaengine_desc_get_callback()`
  - `dmaengine_desc_callback_invoke()`
  - `dmaengine_desc_get_callback_invoke()`
  - `dmaengine_desc_callback_valid()`
- Cross-file declarations:
  - `dma_get_slave_channel()`
  - `dma_get_any_slave_channel()`
  - `dmaengine_get_debugfs_root()`

## Control flow
- Drivers initialize per-channel cookie state with `dma_cookie_init()`.
- Submit paths call `dma_cookie_assign()` while holding appropriate channel locks.
- Completion paths call `dma_cookie_complete()` before invoking callbacks.
- Status paths typically call `dma_cookie_status()`, optionally then overriding residue/in-flight data with `dma_set_residue()` or `dma_set_in_flight_bytes()`.
- Callback helpers allow drivers to snapshot callback pointers before dropping locks and then invoke either legacy callbacks or result-reporting callbacks uniformly.

## Dependencies
- Public `<linux/dmaengine.h>` definitions.
- Optional debugfs support through `CONFIG_DEBUG_FS`.
- Memory ordering via `barrier()` in `dma_cookie_status()`.

## Integration points
- Included by many DMA controller drivers in `drivers/dma/`, including several files in this work item.
- Provides the standard private contract between controller drivers and the DMAEngine core for cookie accounting and callback behavior.
- Exposes `dmaengine_get_debugfs_root()` so drivers can hang their own debugfs files off the DMAEngine per-device directory when debugfs is enabled.

## Risks
- These are low-level inline helpers with lock-order assumptions documented in comments but not enforced except by the caller; misuse causes subtle cookie or callback races.
- `dma_cookie_complete()` `BUG_ON`s if called with an invalid cookie, so driver misuse can crash the kernel.
- Drivers that forget to snapshot callbacks before descriptor reuse can race user callbacks despite the helper availability.

## Test/build signals
- The header explicitly states it is private to DMA engine drivers, which is the primary usage contract.
- Inline helpers are simple and widely reused, so build success across controller drivers is a strong integration signal.
- The debugfs helper compiles to `NULL` when `CONFIG_DEBUG_FS` is disabled, showing a deliberate optional dependency boundary.
