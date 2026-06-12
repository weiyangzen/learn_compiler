# Research: sources/linux/crypto/async_tx/async_raid6_recov.c

## Purpose
Implements asynchronous RAID-6 recovery helpers for reconstructing either two missing data blocks or one missing data block plus the P parity block, with DMA acceleration when possible and synchronous RAID math as fallback.

## Important APIs/data structures
- Low-level math helpers:
  - `async_sum_product()`
  - `async_mult()`
- Two-data recovery variants:
  - `__2data_recov_4()`
  - `__2data_recov_5()`
  - `__2data_recov_n()`
- Exported APIs:
  - `async_raid6_2data_recov()`
  - `async_raid6_datap_recov()`
- Uses `struct async_submit_ctl` extensively to build chained recovery pipelines.

## Control flow
- `async_raid6_2data_recov()` normalizes failed-index ordering, chooses a synchronous fallback if DMA or a scribble buffer is unavailable, then selects one of three specialized recovery strategies based on the number of non-zero source data blocks.
- The specialized helpers compose async memcpy, async multiply, async XOR, and async syndrome generation steps to compute delta parity values and reconstruct missing data pages.
- `async_raid6_datap_recov()` similarly falls back to synchronous software when needed, otherwise computes the missing data page and P parity using a combination of syndrome generation, GF multiplication, and XOR chaining.
- Lower-level helpers try DMA PQ descriptors first and otherwise compute the finite-field math directly on mapped pages.

## Dependencies
- Async memcpy, async syndrome generation, and async XOR helpers.
- RAID-6 finite-field tables such as `raid6_gfexp`, `raid6_gfinv`, and `raid6_gfmul`.
- DMA PQ support for accelerated sum-product and multiply steps.

## Integration points
- Sits above `async_pq.c` and `async_memcpy.c` as a higher-level RAID recovery orchestration layer.
- Intended for RAID personalities or storage subsystems that want dependency-aware offloaded recovery work.

## Risks
- The logic rewrites entries in the `blocks` and `offs` arrays temporarily to repurpose failed buffers as scratch space; restoration correctness is essential.
- Specialized 4-disk and 5-disk shortcuts exist because DMA engines do not uniformly support zero/single-source PQ semantics, increasing branch complexity.
- Recovery math is highly stateful and split across chained async operations, making callback and dependency handling critical.

## Test/build signals
- Build signal: compiled when `CONFIG_ASYNC_RAID6_RECOV` is enabled.
- Runtime signal: exports `async_raid6_2data_recov` and `async_raid6_datap_recov`.
- Debug signal: emits per-operation `pr_debug` traces identifying disks and block lengths.
