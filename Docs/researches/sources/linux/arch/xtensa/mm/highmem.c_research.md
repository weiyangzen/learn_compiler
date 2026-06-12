# Research: sources/linux/arch/xtensa/mm/highmem.c

**Purpose**
Provides Xtensa highmem kmap/fixmap initialization and color-aware fixed-address indexing for aliasing caches.

**Important APIs/Data Structures**
- Per-color `last_pkmap_nr_arr[]` and `pkmap_map_wait_arr[]` when aliasing requires separate queues.
- `kmap_local_map_idx()` and `kmap_local_unmap_idx()`.
- `kmap_init()` boot-time setup.

**Control Flow**
If the D-cache way size exceeds page size, the file allocates one waitqueue per cache color and computes fixmap indices by combining slot type, CPU ID, and reversed cache-color offset. `kmap_init()` validates that pkmap does not overlap temporary TLB mapping space and initializes the waitqueues when needed.

**Dependencies**
- Linux highmem APIs and Xtensa TLB/cache alias constants.

**Integration Points**
- Supports alias-aware temporary mappings used by highmem page access and by cache maintenance code in `mm/cache.c`.

**Risks**
- Index calculations are architecture-specific and must match fixmap layout assumptions from `mm/mmu.c`.
- Cache-color mistakes here can create silent aliasing bugs across highmem mappings.

**Test/Build Signals**
- Build signal: only meaningful under `CONFIG_HIGHMEM`; some structures exist only when `DCACHE_WAY_SIZE > PAGE_SIZE`.
- Runtime signal: failures usually surface as mapping/cache alias bugs rather than direct logs.
