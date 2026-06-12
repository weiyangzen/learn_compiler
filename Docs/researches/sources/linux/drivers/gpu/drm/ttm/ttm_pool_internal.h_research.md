# Research: sources/linux/drivers/gpu/drm/ttm/ttm_pool_internal.h

## Purpose
This internal header provides small flag helpers for TTM page pools.

## Important APIs/Data Structures
It defines `ttm_pool_uses_dma_alloc()`, `ttm_pool_uses_dma32()`, and `ttm_pool_beneficial_order()`, all reading `pool->alloc_flags`. The helpers interpret `TTM_ALLOCATION_POOL_USE_DMA_ALLOC`, `TTM_ALLOCATION_POOL_USE_DMA32`, and the low byte used as a beneficial allocation order.

## Control Flow
Each helper is a single inline return expression over `struct ttm_pool`.

## Dependencies
The header includes TTM allocation and pool public headers for flag and structure definitions.

## Integration Points
`ttm_pool.c` uses these helpers throughout allocation, mapping, DMA32 selection, and pool type selection. KUnit pool and device tests include the header to assert flag-dependent behavior.

## Risks
Encoding beneficial order in the low byte of `alloc_flags` creates a compact but implicit ABI. Callers must avoid colliding feature flags with the order mask.

## Test/Build Signals
Directly referenced by `ttm_pool_test.c` and `ttm_device_test.c`. Failing flag expectations there are the main signal for changes in this header.
