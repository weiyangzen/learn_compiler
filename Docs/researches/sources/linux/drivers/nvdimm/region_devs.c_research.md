# Research: sources/linux/drivers/nvdimm/region_devs.c

## Purpose
`region_devs.c` implements NVDIMM region device creation, attributes, lane locking, flush setup, and persistence capability helpers.

## Important APIs/Data Structures
- Exported APIs include `nd_region_activate()`, `to_nd_region()`, `nd_region_dev()`, `nd_region_provider_data()`, `nd_region_to_nstype()`, `nd_region_acquire_lane()`, `nd_region_release_lane()`, `nvdimm_pmem_region_create()`, `nvdimm_volatile_region_create()`, `nvdimm_region_delete()`, `nvdimm_flush()`, `generic_nvdimm_flush()`, `nvdimm_has_flush()`, `nvdimm_has_cache()`, and `is_nvdimm_sync()`.
- `struct nd_region` owns mappings, lane locks, namespace/BTT/PFN/DAX IDAs, flags, provider data, flush callback, and sysfs-visible metadata.
- Sysfs attributes expose size, alignment, namespace type, mappings, seeds, badblocks, resource, read-only state, flush capability, and persistence domain.

## Control Flow
Activation computes flush hint storage, rejects activation during overwrite operations, invalidates incoherent memory if needed, maps flush hint pages, and deduplicates duplicate flush addresses. Region creation validates mapping alignment, allocates an ID and per-CPU lanes, copies mapping descriptors, initializes device state, attaches attribute groups, and registers the device. Flush dispatch uses a provider callback when present or writes to mapped flush hint addresses with proper ordering barriers.

## Dependencies
The file depends on libnvdimm internals, memregion IDs, per-CPU storage, badblocks, sysfs, NVDIMM label helpers, cache invalidation APIs, pmem barriers, and I/O mapping helpers.

## Integration Points
Provider drivers call `nvdimm_pmem_region_create()` or `nvdimm_volatile_region_create()`. `region.c` calls `nd_region_activate()`. `pmem.c` calls flush and persistence helpers. Namespace and label code use available-DPA, cookies, mapping labels, and seed advancement.

## Risks
Flush hint mapping and deduplication directly affect persistence guarantees. Lane locking assumes static CPU-to-lane mapping and recursive acquisition behavior. Attribute visibility is dense and tied to memory-vs-BLK region semantics. The local file contains duplicated declarations/attributes in a few spots, which should be treated as a build risk in this source snapshot.

## Test/Build Signals
Signals include compiling region creation exports, creating PMEM and volatile regions, sysfs attribute visibility checks, deep_flush behavior, namespace allocation under varying interleave widths, CPU-lane concurrency stress, and persistence-domain reporting.
