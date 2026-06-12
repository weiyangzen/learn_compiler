# Research: sources/linux/crypto/async_tx/async_xor.c

## Purpose
Implements the async_tx XOR helper layer used by RAID and other block-recovery paths to offload XOR generation and zero-sum validation to DMA engines when possible, with a synchronous CPU fallback when hardware, alignment, or mapping requirements are not met.

## Important APIs/Data Structures
- `async_xor_offs()`, `async_xor()`: public XOR submission entry points.
- `async_xor_val_offs()`: public parity/zero-sum validation entry point.
- `do_async_xor()`: chunks multi-source XOR work to `dma_device->max_xor`.
- `do_sync_xor_offs()`: CPU fallback using `xor_gen()`.
- `struct async_submit_ctl`: carries dependency, callback, flags, and optional scribble space.
- `struct dmaengine_unmap_data`: tracks mapped source/destination pages for DMA cleanup.

## Control Flow
`async_xor_offs()` first picks a DMA channel with `async_tx_find_channel()`. If a device exists, unmap storage can be allocated, and all offsets satisfy DMA alignment constraints, it maps each source page plus the destination and hands the request to `do_async_xor()`. `do_async_xor()` may split work into chained XOR descriptors when the source count exceeds `max_xor`, preserving callback delivery only on the final segment and using fences for ordering. If descriptor allocation stalls, it forces forward progress by issuing pending work and retrying.

If DMA setup fails, the code quiesces dependency chains and falls back to `do_sync_xor_offs()`, optionally dropping the destination from the source list or zeroing it first based on async_tx flags.

`async_xor_val_offs()` follows the same pattern for XOR validation: use `device_prep_dma_xor_val()` when available, otherwise compute XOR into `dest`, wait for completion, and derive `SUM_CHECK_P` from whether the destination page is all zero.

## Dependencies
- Linux DMAEngine APIs and channel capability selection.
- Page-based memory access via `page_address()`.
- RAID XOR primitive `xor_gen()`.
- async_tx dependency and completion helpers.

## Integration Points
- Exported GPL symbols are consumed by RAID recovery/generation code and async_tx clients.
- Depends on DMA drivers implementing `device_prep_dma_xor()` and optionally `device_prep_dma_xor_val()`.

## Risks
- Fallback paths mutate `src_list`/offset handling assumptions; callers must respect the “destination at index 0 if reused as source” contract.
- Busy retry loops around descriptor allocation assume eventual DMA forward progress.
- Validation fallback writes into `dest`, so callers must provide a safe scratch/destination page.

## Test/Build Signals
- Built as a standalone GPL module with exported symbols, not a self-test.
- Logging is limited to `pr_debug()` and `WARN_ONCE()` for mapping-space issues, so runtime validation mostly depends on higher-level RAID tests.
