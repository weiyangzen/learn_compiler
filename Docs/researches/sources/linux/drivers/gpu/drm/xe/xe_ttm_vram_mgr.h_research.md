# Research: sources/linux/drivers/gpu/drm/xe/xe_ttm_vram_mgr.h

## Purpose
`xe_ttm_vram_mgr.h` declares the public API and conversion helpers for Xe VRAM TTM resource managers.

## Important APIs/Data Structures
The header includes `xe_ttm_vram_mgr_types.h` and declares initialization, SG table export/free, availability, CPU-visible size, and used-memory query functions. Inline helpers `to_xe_ttm_vram_mgr_resource()` and `to_xe_ttm_vram_mgr()` convert from embedded TTM base types to Xe-specific containers.

## Control Flow
There is no dynamic control flow. The inline helpers use `container_of()` and assume the passed `ttm_resource` or `ttm_resource_manager` belongs to this manager implementation.

## Dependencies
It depends on the type definitions header and forward-declares `enum dma_data_direction`, `struct xe_device`, `struct xe_tile`, and `struct xe_vram_region`. It relies on TTM and SG types being visible through included type headers or caller includes.

## Integration Points
VRAM setup, stolen setup, BO placement/mapping code, and DMA-buf export paths include this header to initialize managers and interpret VRAM resources. The conversion helpers are used by implementation and callers that need Xe-specific resource metadata.

## Risks
Misusing conversion helpers on a non-Xe/non-VRAM TTM object causes invalid container access. The API exposes `__xe_ttm_vram_mgr_init()` for shared stolen usage; callers must pass coherent size, IO size, memory type, and page-size values.

## Test/Build Signals
Compile-time checks catch prototype drift with the `.c` implementation. Runtime correctness is reflected by successful VRAM/stolen manager initialization and SG/accounting helper behavior.
