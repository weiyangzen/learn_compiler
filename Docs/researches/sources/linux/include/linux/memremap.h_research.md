# Research: sources/linux/include/linux/memremap.h

## Purpose
Declares dev_pagemap and memory-remap APIs for mapping device memory into the kernel page/folio model. It supports persistent memory, device-private/coherent memory, PCI P2PDMA, fsdax, vmemmap altmaps, and memory-failure callbacks.

## Important APIs/Data Structures
- `struct vmem_altmap` describes using part of a physical range to host its own `struct page` metadata.
- `enum memory_type` distinguishes system RAM-like ranges, device-private/coherent memory, fsdax, and PCI P2PDMA.
- `struct dev_pagemap_ops` provides page free, migration, fault, kill/cleanup, and memory-failure callbacks.
- `struct dev_pagemap` stores references, altmap, ranges, owner, flags, type, ops, and private data.
- Helpers test folio/page type, get/set zone-device private data, initialize zone-device pages/folios, and split private folios.
- Mapping APIs include `memremap_pages()`, `memunmap_pages()`, devm variants, `get_dev_pagemap()`, `put_dev_pagemap()`, `pgmap_pfn_valid()`, and compatibility alignment.

## Control Flow
A device driver fills `dev_pagemap`, calls `memremap_pages()` or devm variant to create page metadata and mappings, and later unmaps. Page lifecycle events call pgmap ops for free, migration, faults, and failure handling. Disabled-zone-device builds provide stubs for unsupported mapping APIs.

## Dependencies
Includes ranges, percpu refs, radix trees, memory hotplug, mm types, and optional memory-failure support. It depends on `ZONE_DEVICE`, altmap, and architecture memory mapping capabilities.

## Integration Points
Integrates DAX, HMM/device-private memory, CXL/NVDIMM-like memory, PCI peer-to-peer DMA, memory hotplug, migration, and hardware-poison recovery with the core page allocator model.

## Risks
Pgmap lifetime is refcounted and tied to page references; unmapping too early can leave dangling pages. Altmap accounting must avoid overlapping metadata and usable memory. Type helpers rely on folio/page zone-device metadata. Missing ops for a memory type can break migration or fault handling.

## Test/Build Signals
Build signals include `CONFIG_ZONE_DEVICE`, DAX, HMM, P2PDMA, and memory failure configs. Runtime validation should cover map/unmap, devm cleanup, PFN validity, page free callbacks, migration/fault paths, altmap sizing, and memory-failure callbacks.
