# Research: sources/linux/mm/migrate_device.c

## Purpose

`migrate_device.c` implements migration between CPU-addressable system memory and `ZONE_DEVICE` memory, primarily for HMM/device-private and device-coherent memory. It provides a driver-facing protocol for collecting a VMA range or device PFN range, unmapping CPU page tables, allowing the driver to allocate/copy destination memory, migrating kernel `struct page` metadata, and finalizing CPU mappings.

The code is best-effort for most migrations but treats device-private migration back to system memory as important because failure can become a userspace fault signal in device-memory fault paths.

## Important APIs and Data Structures

- `struct migrate_vma` is the central caller-provided state: VMA, range, source PFN array, destination PFN array, flags, page counts, optional fault page, and pgmap owner.
- Source and destination arrays use `MIGRATE_PFN_*` bits such as `MIGRATE_PFN_MIGRATE`, `MIGRATE_PFN_WRITE`, `MIGRATE_PFN_COMPOUND`, and encoded PFNs from `migrate_pfn()`.
- `migrate_vma_setup()` validates the range, collects pages, installs migration entries, and leaves movable pages locked/unmapped.
- `migrate_vma_pages()` / `migrate_device_pages()` migrate `struct page` metadata from source to destination.
- `migrate_vma_finalize()` / `migrate_device_finalize()` restore CPU mappings to either destination pages or original pages and unlock/drop references.
- `migrate_device_range()` and `migrate_device_pfns()` migrate device-private PFNs without a VMA walk.
- `migrate_device_coherent_folio()` moves one device-coherent folio back to normal memory.

## Control Flow

The VMA-based flow starts in `migrate_vma_setup()`. It validates that the range is inside a non-special, non-hugetlb, non-DAX VMA and that caller arrays are present. `migrate_vma_collect()` wraps a page-table walk in an MMU-notifier invalidate range so secondary MMUs can drop mappings. The walk callbacks collect holes, PTE mappings, PMD/THP mappings, device-private entries, device-coherent pages, and anonymous zero-page opportunities into the `src` array.

During collection, supported present pages may be pinned, locked, unmapped from the CPU page table, converted to migration entries, and have their rmap removed. Compound/THP handling either records `MIGRATE_PFN_COMPOUND`, splits folios, or skips unsupported cases. Empty anonymous PTE holes can be marked migratable so a driver can populate previously unbacked virtual addresses.

After collection, `migrate_vma_unmap()` calls `migrate_device_unmap()`. This drains LRU state, isolates non-device folios, calls `try_to_migrate()` where needed, checks pin/refcount constraints with `migrate_vma_check_page()`, and restores pages that cannot migrate.

The caller then allocates and copies destination pages and sets `dst` entries. `migrate_vma_pages()` delegates to `__migrate_device_pages()`, which handles new anonymous population, THP split fallback, device-private/coherent constraints, swapcache cleanup for anonymous migration to device memory, `folio_migrate_mapping()`, and `folio_migrate_flags()`. Finally, `migrate_vma_finalize()` calls `__migrate_device_finalize()` to add non-device destinations to LRU, remove migration PTEs, unlock source/destination folios, and drop references.

Device-PFN based flows skip the VMA walk. `migrate_device_range()` and `migrate_device_pfns()` lock source PFNs, mark compound runs, unmap them, then rely on the same pages/finalize protocol.

## Dependencies

This file depends on HMM-style `memremap`/`dev_pagemap`, page-table walking, MMU notifiers, rmap migration entries, folio migration helpers from `migrate.c`, memcg charging, anon-vma preparation, THP helpers, page allocation helpers, and architecture TLB/cache flush operations. It uses `internal.h` for shared MM internals and swap-entry helpers for device-private PTE/PMD entries.

Major behavior changes under `CONFIG_ARCH_ENABLE_THP_MIGRATION` and runtime `thp_migration_supported()`.

## Integration Points

- GPU, accelerator, or device-memory drivers call `migrate_vma_setup()`, copy pages between system and device memory, call `migrate_vma_pages()`, update their device page tables, then call `migrate_vma_finalize()`.
- MMU notifier users receive `MMU_NOTIFY_MIGRATE` ranges and can use `pgmap_owner` to avoid unnecessary invalidations.
- Fault handlers can pass a locked `fault_page` so collection and finalization do not unlock the page being faulted.
- The generic migration helpers in `migrate.c` provide mapping replacement and flag transfer.
- Device teardown can use `migrate_device_range()` or `migrate_device_pfns()` when the driver knows PFNs but not every virtual mapping.

## Risks

The protocol is stateful and ordering-sensitive. Drivers must allocate valid locked destination pages, copy data before finalization, preserve visibility to CPU before restoring mappings, and inspect `MIGRATE_PFN_MIGRATE` bits after each phase. Incorrect `pgmap_owner` filtering can migrate or invalidate the wrong device pages. Refcount checks must reject pinned pages, while restoration must replace migration entries and unlock exactly the pages still owned by the flow. THP compound migration has fallback split paths that can leave array entries partially rewritten. Anonymous hole population must avoid userfaultfd-missing regions and unstable address spaces.

## Test and Build Signals

Build signals include `CONFIG_DEVICE_PRIVATE`, device-coherent memory support, MMU notifier support, THP migration, memcg, and architectures with PMD migration entries. Runtime tests should cover migration system-to-device, device-to-system, migration of holes, zero pages, write-protected mappings, dirty mappings, fault-page migration, pinned-page rejection, compound/THP migration and split fallback, non-anonymous VMA skip behavior, and driver unload paths using PFN-range migration. Useful failures are cleared `MIGRATE_PFN_MIGRATE` bits, `-EINVAL` setup validation, `-EBUSY` from coherent folio migration, and restored CPU PTEs after finalize.
