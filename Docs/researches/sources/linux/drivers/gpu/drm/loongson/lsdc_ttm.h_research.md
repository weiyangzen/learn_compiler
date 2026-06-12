# Research: sources/linux/drivers/gpu/drm/loongson/lsdc_ttm.h

## Purpose
This header defines the public TTM/GEM buffer-object interface for the Loongson LSDC DRM driver. It establishes memory-domain constants, the LSDC buffer-object wrapper, conversion helpers, and prototypes consumed by the rest of the Loongson display driver.

## Important APIs and Data Structures
`LSDC_GEM_DOMAIN_SYSTEM`, `LSDC_GEM_DOMAIN_GTT`, and `LSDC_GEM_DOMAIN_VRAM` are the placement-domain bits used by allocation and pinning paths. `struct lsdc_bo` embeds `struct ttm_buffer_object`, a GEM-protected list node, an `iosys_map`, vmap/sharing counters, kernel map state (`struct ttm_bo_kmap_obj`, `kptr`, `is_iomem`), size/initial-domain metadata, and a reusable `struct ttm_placement` with four places. Inline helpers convert between `drm_gem_object`, `ttm_buffer_object`, and `lsdc_bo`.

## Control Flow
Callers include this header to allocate or import BOs with `lsdc_bo_create()`, reserve them before mutation, validate/pin them into a domain, map them for CPU access, clear them, and release references. Initialization consumers call `lsdc_ttm_init()` once for the device and optionally `lsdc_ttm_debugfs_init()` after the DRM minor/debugfs tree exists.

## Dependencies
The declarations depend on Linux container/list APIs, `iosys-map`, DRM GEM, and TTM buffer-object, placement, range-manager, and translation-table types. `struct lsdc_device` is intentionally not defined here; it is supplied by the local driver header included by C files.

## Integration Points
This header is the contract between the TTM implementation in `lsdc_ttm.c` and the rest of the LSDC DRM driver. GEM object code uses the conversion helpers; modeset or cursor/frontbuffer code uses pinning and GPU-offset helpers; debug and teardown paths use the TTM init/debugfs prototypes.

## Risks
Because `struct lsdc_bo` exposes mutable placement arrays and counters, callers must respect locking and reservation expectations from TTM. `sharing_count` and `vmap_count` are only fields here; their correctness depends on external code updating them consistently. The conversion helpers assume the embedded layout never changes.

## Test and Build Signals
Header build health is shown by all LSDC objects compiling against current DRM/TTM APIs. Runtime validation comes indirectly through BO allocation, PRIME import, pin/unpin, mmap/kmap, and debugfs paths that use these declarations.
