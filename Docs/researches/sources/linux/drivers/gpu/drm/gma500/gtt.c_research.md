# Research: sources/linux/drivers/gpu/drm/gma500/gtt.c

## Purpose
This file manages the GMA500 graphics translation table: aperture resource allocation, PTE encoding, page insertion/removal, GTT enable/disable, range discovery, clearing, initialization, finalization, and resume.

## Important APIs/Data Structures
Public functions are `psb_gtt_init()`, `psb_gtt_fini()`, `psb_gtt_resume()`, `psb_gtt_allocate_resource()`, `psb_gtt_mask_pte()`, `psb_gtt_insert_pages()`, and `psb_gtt_remove_pages()`. It uses `struct psb_gtt` in driver-private state and a root `struct resource *gtt_mem` for aperture allocation.

## Control Flow
Initialization creates the GTT mutex, enables the GTT through PCI GMCH and PGETBL control registers, discovers GTT/GATT ranges from PCI BARs or Cedarview fallback values, maps the GTT page table, and clears every entry to a scratch page. Resource allocation chooses stolen-backed or system-backed subranges. Insert/remove lock the GTT mutex and write PTEs for pages or the scratch page, then read back the last slot to flush writes. Finalization unmaps, disables hardware, and destroys the mutex. Resume re-enables, rediscovers ranges, verifies page count consistency, clears the GTT, and disables on exit.

## Dependencies
Depends on PCI resources/configuration, ioremap/iowrite32, Linux resource allocation, scratch page setup in driver private state, MMU PTE flags, and psb register access macros.

## Integration Points
`gem.c` calls resource allocation and page insert/remove for GEM objects, and repopulates GTT entries after resume. Display scanout depends on GEM offsets allocated here. Driver initialization outside this subset must call GTT init before GEM memory setup.

## Risks
Cedarview fallback GATT uses a static fake resource, so address accounting is not real CPU physical address space. `psb_gtt_resume()` disables the GTT before returning, which matches the existing flow but is easy to misuse if callers expect it to remain enabled. `BUG_ON` in PTE masking can crash on unsupported high PFNs. Resource allocation divides stolen and system-backed space by `gtt.stolen_size`; incorrect stolen sizing can overlap regions.

## Test/Build Signals
Test GTT init on systems with valid and missing PCI GTT/GATT BARs, GEM allocation in stolen and system ranges, insert/remove flushes, suspend/resume with same GTT size, and cleanup after initialization failures.
