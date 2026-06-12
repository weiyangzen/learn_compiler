# Research: sources/linux/drivers/nvdimm/pfn_devs.c

## Purpose
`pfn_devs.c` manages NVDIMM PFN personality devices and their metadata. It exposes sysfs configuration, validates existing PFN/DAX info blocks, initializes new metadata, and prepares `dev_pagemap` ranges for fsdax mappings.

## Important APIs/Data Structures
- Exported helpers: `to_nd_pfn()`, `is_nd_pfn()`, `nd_pfn_validate()`, `nd_pfn_probe()`, and `nvdimm_setup_pfn()`.
- `struct nd_pfn` is the runtime device state, including namespace attachment, UUID, mode, alignment, and `struct nd_pfn_sb`.
- Sysfs attributes include `mode`, `align`, `uuid`, `namespace`, `resource`, `size`, and `supported_alignments`.
- `struct nd_pfn_sb` from `pfn.h` is the persistent metadata contract.

## Control Flow
Device creation allocates an ID from the parent region, initializes a device, attaches an optional namespace, and registers it as a seed or discovered child. Probe reads the info block, validates signature, checksum, parent UUID, mode, alignment, page-size compatibility, and namespace bounds. If metadata is absent and the region is writable, initialization computes the data offset, PFN count, truncation, and checksum, clears metadata badblocks, writes the superblock, then sets up the `dev_pagemap` range and optional altmap.

## Dependencies
The file depends on libnvdimm bus locking, namespace attach/detach helpers, badblocks, memremap/altmap mechanics, transparent hugepage alignment capabilities, `struct page` sizing, and namespace byte I/O.

## Integration Points
`region.c` creates PFN seed devices. `pmem.c` calls `nd_pfn_probe()` while discovering namespace personalities and calls `nvdimm_setup_pfn()` before attaching a PFN-backed disk. DAX device code uses the same metadata with `DAX_SIG`.

## Risks
PFN metadata is persistent, so validation must reject unsafe alignments, stale UUIDs, incompatible page sizes, or bad offsets. Altmap calculations depend on subsection alignment and can silently reduce usable capacity. The local source contains duplicated lines in `size_show()` and comments; those are likely import artifacts and should be watched in build validation.

## Test/Build Signals
Useful signals include namespace creation in `ram` and `pmem` modes, re-probe after reboot, unsupported alignment tests, read-only-region metadata failures, poisoned metadata clearing, fsdax mapping tests, and compile coverage for KMSAN page-struct override paths.
