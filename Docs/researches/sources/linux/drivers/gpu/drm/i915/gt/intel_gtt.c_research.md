# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_gtt.c

## Purpose
`intel_gtt.c` provides common i915 graphics translation table helpers shared by GGTT and PPGTT implementations. It allocates and maps page-table memory, initializes and tears down `i915_address_space`, creates scratch pages, applies GTT workarounds, programs private PAT/PPAT entries, and builds small scratch VMAs used by read paths.

## Important APIs/Data Structures
- `i915_ggtt_require_binder()` and `intel_vm_no_concurrent_access_wa()` expose platform workaround predicates.
- `alloc_pt_lmem()`, `alloc_pt_dma()`, `map_pt_dma()`, and `map_pt_dma_locked()` allocate page-table objects and CPU-map them for PTE updates.
- `i915_address_space_init()`, `i915_address_space_fini()`, `i915_vm_release()`, and `i915_vm_resv_release()` manage VM lifetime, locks, lists, reservations, and async cleanup.
- `setup_scratch_page()` and `free_scratch()` manage the reserved scratch backing used for invalid or unbound page-table entries.
- `gtt_write_workarounds()` and `setup_private_pat()` program platform-specific MMIO state for GTT cache behavior and PAT indices.
- `__vm_create_scratch_for_read()` and `__vm_create_scratch_for_read_pinned()` create temporary scratch VMAs for read access.

## Control Flow
Page-table allocation first creates a GEM object in LMEM or internal system memory, makes all page-table objects share the VM reservation object, and optionally records client ownership. Mapping picks a coherent map type, with a Meteor Lake write-combined fallback for suspected ATS issues, then pins the map and makes the object unshrinkable. VM release is asynchronous: `i915_vm_release()` queues work, `__i915_vm_release()` drains bound/unbound VMA lists, synchronizes async binds, calls the VM cleanup callback, tears down `drm_mm`, and finally drops the shared reservation reference. Scratch setup tries a 64K scratch when needed for four-level PPGTT huge-page constraints, validates DMA contiguity/alignment, poisons/debug-clears the page, and falls back to 4K if necessary. PAT setup selects media, Xe-LPG, Xe-HP, Gen12, ICL, CHV/Gen9-LP, or BDW programming paths.

## Dependencies
This file depends on GEM object allocation and mapping helpers (`i915_gem_internal`, `i915_gem_lmem`), VM/VMA lifecycle helpers, `drm_mm`, uncore MMIO access, GT register definitions, MCR multicast writes, fault injection, and platform feature predicates from `i915_drv.h`-style macros exposed through included headers.

## Integration Points
`intel_ppgtt.c` uses the page-table allocation, DMA mapping, PD entry, and VM initialization helpers. GGTT-specific files use the shared address-space structure and scratch/PAT helpers. Reset and GT init paths call `gtt_write_workarounds()` and `setup_private_pat()` after load or reset. Migration code relies on `i915_vm_lock_objects()`, `i915_vm_alloc_pt_stash()`, and page-table DMA helpers through the VM callback contract.

## Risks
Reservation sharing is subtle: page-table objects borrow `vm->_resv`, so missing `i915_vm_resv_put()` paths can leak VM lifetime. Scratch alignment and 64K fallback are correctness-critical for huge-page PPGTT mappings. The VM teardown path must tolerate dying objects and delayed VMA destruction without freeing VM locks too early. PAT and workaround programming is generation-specific, so platform predicate drift can cause cacheability, coherency, or GPU hang regressions.

## Test/Build Signals
Build coverage depends on i915 compiling with the platform register and GEM APIs. Runtime signals include VM creation/destruction, PPGTT allocation, GTT workaround programming after reset, and scratch page allocation on 48-bit/64K-page systems. Selftest coverage is conditionally pulled in through `selftests/mock_gtt.c` when `CONFIG_DRM_I915_SELFTEST` is enabled.
