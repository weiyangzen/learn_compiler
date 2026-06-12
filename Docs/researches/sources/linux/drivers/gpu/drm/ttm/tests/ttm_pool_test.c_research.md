# Research: sources/linux/drivers/gpu/drm/ttm/tests/ttm_pool_test.c

## Purpose
This KUnit suite validates TTM pool allocation, DMA-address population, pool reuse by order and caching, freeing behavior, and pool finalization.

## Important APIs/Data Structures
It exercises `ttm_pool_init()`, `ttm_pool_alloc()`, `ttm_pool_free()`, `ttm_pool_fini()`, `ttm_tt_init()`, `ttm_sg_tt_init()`, and internal helpers `ttm_pool_uses_dma_alloc()`. Local structures include `struct ttm_pool_test_case`, `struct ttm_pool_test_priv`, `struct ttm_tt`, `struct ttm_pool`, and `struct ttm_pool_type`.

## Control Flow
The test init creates a basic DRM test device but not a full TTM device. Helpers create mock BO-backed `ttm_tt` objects and pre-populated pools. Parameterized allocation tests cover single page, multi-page order, larger-than-max-order allocations, and coherent DMA allocation variants. DMA-address tests use SG TT initialization to assert DMA address entries are filled. Reuse tests pre-populate pools, then check whether matching order/caching consumes an existing pool entry or mismatch paths allocate new entries. Free tests verify DMA-backed pages return to per-pool LRUs, non-DMA allocation frees cleanly, and finalization drains pool entries.

## Dependencies
The suite depends on `ttm_kunit_helpers`, `ttm_pool_internal.h`, TTM TT/pool APIs, Linux page and list-LRU behavior, and KUnit allocation/assertions.

## Integration Points
These tests are the direct validation layer for `ttm_pool.c` allocation heuristics. They cover how TT page vectors, DMA address arrays, allocation flags, caching, and page order selection interoperate.

## Risks
Some assertions inspect `page->private` to infer order or DMA metadata, which is an internal implementation detail. Pool reuse expectations depend on list-LRU counts and may need updates if global/per-device pool selection changes.

## Test/Build Signals
Registered as suite `ttm_pool`. Passing tests indicate that basic pool allocation/free, DMA mapping metadata, and pool reuse semantics still match the current TTM design.
