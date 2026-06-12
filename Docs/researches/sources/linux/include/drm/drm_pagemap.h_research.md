# Research: sources/linux/include/drm/drm_pagemap.h

## Purpose
`drm_pagemap.h` declares the DRM device-memory pagemap interface used to associate `struct dev_pagemap` pages with DRM-managed device memory, peer-device addressing, and migration between system RAM and device memory. The header is centered on GPU SVM and `ZONE_DEVICE` integration, with no implementation code beyond reference-count and address helper inlines.

## Important APIs/Data Structures
Important types are `enum drm_interconnect_protocol`, `struct drm_pagemap_addr`, `struct drm_pagemap_ops`, `struct drm_pagemap`, `struct drm_pagemap_devmem_ops`, `struct drm_pagemap_devmem`, and `struct drm_pagemap_migrate_details`. Key APIs include `drm_pagemap_init()`, `drm_pagemap_create()`, `drm_pagemap_page_to_dpagemap()`, `drm_pagemap_put()`, `drm_pagemap_migrate_to_devmem()`, `drm_pagemap_evict_to_ram()`, `drm_pagemap_devmem_init()`, `drm_pagemap_populate_mm()`, `drm_pagemap_destroy()`, and `drm_pagemap_reinit()`. Inline helpers encode address metadata, get references, get unless zero, and read page `zone_device_data`.

## Control Flow
Drivers initialize or create a `drm_pagemap` around a `dev_pagemap` and provide operations for mapping device pages, unmapping them, populating an `mm`, and destroying resources. Migration flows through `drm_pagemap_devmem` operations: populate device PFNs, copy pages to device memory, copy pages back to RAM, and optionally release device allocations. With `CONFIG_ZONE_DEVICE` disabled, lookup and put helpers become no-ops or return `NULL`, so callers must tolerate absent device-memory support.

## Dependencies
This header depends on Linux DMA direction types, HMM, memory hotplug/dev_pagemap infrastructure, `struct page`, `struct mm_struct`, completions, krefs, and DMA fences. It forward-declares DRM and device objects to keep the include surface smaller.

## Integration Points
The interface integrates DRM drivers with HMM migration, `dev_pagemap` page metadata, peer-to-peer device access, runtime power and unbind handling, and optional pagemap caches/shrinkers declared in `drm_pagemap_util.h`.

## Risks
The comments emphasize lifetime and reclaim risks: destroy may run from atomic or reclaim context, may happen after provider device unbind, and must not touch already devm-freed resources. Migration callbacks must honor page order encoding and fence ordering. Incorrect reference handling around `kref` or stale `zone_device_data` can cause use-after-free.

## Test/Build Signals
Build coverage depends heavily on `CONFIG_ZONE_DEVICE`; disabled builds should compile through inline stubs. Useful tests would exercise migration to device memory, eviction to RAM, page-to-pagemap lookup, peer copy direction selection, and provider unbind while mappings are active.
