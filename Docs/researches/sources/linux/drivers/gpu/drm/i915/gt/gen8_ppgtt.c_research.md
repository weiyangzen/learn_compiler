# Research: sources/linux/drivers/gpu/drm/i915/gt/gen8_ppgtt.c

## Purpose
This file implements gen8+ per-process graphics translation table (PPGTT) creation and management. It builds multi-level page tables, encodes PTE/PDE values, allocates and clears virtual address ranges, inserts system/local-memory mappings, handles huge-page layouts, and notifies vGPU hosts about page-table lifetimes.

## Important APIs/Data Structures
- Public creator: `gen8_ppgtt_create()`.
- PTE/PDE encoders: `gen8_pde_encode()`, `gen8_pte_encode()`, and `gen12_pte_encode()`.
- VM operation hooks: `gen8_ppgtt_alloc()`, `gen8_ppgtt_clear()`, `gen8_ppgtt_insert()`, `gen8_ppgtt_insert_entry()`, `xehp_ppgtt_insert_entry()`, `gen8_ppgtt_foreach()`, and `gen8_ppgtt_cleanup()`.
- Page-table helpers operate on `i915_ppgtt`, `i915_address_space`, `i915_page_directory`, `i915_page_table`, `i915_vm_pt_stash`, `i915_vma_resource`, and `sgt_dma`.

## Control Flow
`gen8_ppgtt_create()` initializes the VM, selects 3-level or 4-level topology, assigns allocation/insert/clear callbacks, builds scratch pages, allocates the top page directory, preallocates legacy PDPs when needed, notifies vGPU, and reserves workaround space if required. Allocation recursively walks page-directory levels, installing page tables from a stash under `pd->lock`. Clearing recursively replaces entries with scratch pages and frees empty page tables. Insert paths choose ordinary 4K PTE insertion or huge-page insertion, flush touched page-table cache lines, and record actual GTT page sizes.

## Dependencies
- GEM memory allocation helpers for internal and local-memory page-table objects.
- Scatterlist helpers from `i915_scatterlist.h`.
- PPGTT/GTT types and helpers from `intel_gtt.h`.
- vGPU/PV interfaces from `i915_vgpu.h` and `i915_pvinfo.h`.
- Trace/debug support through `i915_trace.h` and `GTT_TRACE()`.

## Integration Points
- Supplies the gen8+ implementation behind `i915_address_space` VM callbacks.
- Page-table inserts are paired with engine TLB/cache invalidation paths.
- Local-memory PTE flags support XeHP/Gen12 memory placement.
- vGPU notification writes PDP addresses into the VGT interface for host-side tracking.

## Risks
- Recursive page-table accounting uses atomic `used` counts; mismatches can leak page tables or free live tables.
- Huge/compact 64K layout has strict alignment and page-table fullness assumptions.
- Read-only PPGTT support is disabled on gen11/gen12 due hardware fault issues; changing this is high risk.
- Scratch sharing depends on every user respecting read-only semantics.

## Test/Build Signals
- Dense `GEM_BUG_ON()` checks validate alignment, range overflow, topology, compact-layout constraints, and usage counts.
- `I915_SELFTEST_ONLY(vm->scrub_64K)` deliberately poisons surplus 4K entries to test 64K behavior.
- Error injection and allocation failure paths are exercised through VM creation and bind selftests.
