# Research: sources/linux/crypto/async_tx/Kconfig

## Purpose
Declares configuration options for the asynchronous memory-transfer and RAID helper subsystem built on top of DMA engine capabilities.

## Important APIs/data structures
- `ASYNC_CORE`: base async transaction layer.
- `ASYNC_MEMCPY`, `ASYNC_XOR`, `ASYNC_PQ`, `ASYNC_RAID6_RECOV`: feature-specific async helpers.
- `ASYNC_TX_DISABLE_PQ_VAL_DMA` and `ASYNC_TX_DISABLE_XOR_VAL_DMA`: compile-time switches that force some validation operations away from DMA.

## Control flow
- This file only controls compilation.
- Feature options compose hierarchically: recovery depends on PQ and XOR support, and all helpers select `ASYNC_CORE`.

## Dependencies
- Selects lower-level helpers like `XOR_BLOCKS`.
- Couples the async-transaction source files to DMA-engine-enabled RAID and memcpy offload features.

## Integration points
- Drives which objects from `async_tx/Makefile` are built.
- Policy knobs such as `ASYNC_TX_DISABLE_PQ_VAL_DMA` alter behavior inside `async_pq.c`.

## Risks
- Forcing validation off DMA can change performance characteristics and test expectations.
- Misconfiguration can leave higher-level RAID helpers unavailable even if some lower layers are enabled.

## Test/build signals
- Build signal: direct source of all `CONFIG_ASYNC_*` feature gates for the listed async_tx files.
- No runtime logic or direct tests are present in the Kconfig file itself.
