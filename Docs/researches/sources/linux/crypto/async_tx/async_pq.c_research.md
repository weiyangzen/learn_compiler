# Research: sources/linux/crypto/async_tx/async_pq.c

## Purpose
Provides asynchronous RAID-6 P/Q syndrome generation and validation helpers, using DMA PQ engines when available and falling back to synchronous software RAID math otherwise.

## Important APIs/data structures
- Temporary page `pq_scribble_page` for synchronous generation when P or Q is omitted.
- Core helpers: `do_async_gen_syndrome()` and `do_sync_gen_syndrome()`.
- Exported APIs:
  - `async_gen_syndrome()`
  - `async_syndrome_val()`
- Uses `P(blocks, disks)` and `Q(blocks, disks)` macros to address the parity destinations.

## Control flow
- `async_gen_syndrome()` selects a DMA PQ channel and attempts the async path if DMA unmap data, source-count limits, and alignment requirements are satisfied.
- The async path collapses null source entries, maps source/destination pages, chooses coefficients from `raid6_gfexp`, and may chain multiple PQ descriptors through `do_async_gen_syndrome()` when the source count exceeds engine limits.
- If DMA is unavailable or unsuitable, the function quiesces dependencies, substitutes zero/scribble pages as needed, and computes the syndrome with `raid6_call.gen_syndrome()` or `xor_syndrome()`.
- `async_syndrome_val()` similarly prefers DMA validation via `device_prep_dma_pq_val()` and falls back to recomputing P/Q into a spare page and byte-comparing the results.
- Module init allocates `pq_scribble_page`; exit frees it.

## Dependencies
- DMA-engine PQ operations.
- RAID-6 finite-field helpers from `<linux/raid/pq.h>`.
- Async transaction submission, chaining, and synchronous epilog helpers.

## Integration points
- Serves higher-level RAID recovery code in `async_raid6_recov.c`.
- Exposed to any kernel consumer needing dependency-aware RAID-6 syndrome generation or validation.

## Risks
- Multi-descriptor chaining mutates `submit` flags and callbacks mid-flight; correctness depends on restoring the right semantics for the final fragment.
- The fallback path temporarily rewrites block pointers when P or Q is absent, so callers must tolerate those transient substitutions.
- DMA and software paths must produce identical parity results despite different handling of null sources and destination omission.

## Test/build signals
- Build signal: compiled when `CONFIG_ASYNC_PQ` is enabled.
- Runtime signal: exports `async_gen_syndrome` and `async_syndrome_val`.
- Init signal: module init fails if the spare scribble page cannot be allocated.
