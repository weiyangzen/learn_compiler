# Research: sources/linux/drivers/gpu/drm/v3d/v3d_mmu.c

## Purpose
Programs the V3D GPU MMU page table, flushes address translation state, and inserts/removes BO page-table entries.

## Important APIs and Data Structures
Defines PTE flag bits for valid, writable, big page, and superpage entries. Public APIs are `v3d_mmu_flush_all()`, `v3d_mmu_set_page_table()`, `v3d_mmu_insert_ptes()`, and `v3d_mmu_remove_ptes()`. It uses `struct v3d_bo`, V3D page size constants, and the device page-table arrays.

## Control Flow
Set-page-table writes the physical page table base and enables the MMU. Flush writes the shootdown register and waits for completion. Insert walks a BO's shmem pages, selects superpage/bigpage/normal PTEs when alignment allows, writes PTEs into the GPU page table, and flushes. Remove clears the corresponding PTE range and flushes.

## Dependencies
Depends on DRM print helpers and V3D register/device definitions. It relies on BO page information prepared in `v3d_bo.c`.

## Integration Points
Called during GEM init/reset to establish the table and during BO create/free/import to maintain mappings.

## Risks
Alignment and page-size selection must exactly match hardware rules. Missing flushes can leave stale translations. Incorrect BO page count or offset handling can corrupt unrelated mappings.

## Test and Build Signals
Signals include successful BO GPU access, MMU flush completion, no faults after BO mapping, and faults when expected for unmapped addresses.
