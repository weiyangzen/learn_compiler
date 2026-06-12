# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_ppgtt.c

## Purpose
`intel_ppgtt.c` provides common per-process GTT helpers: page-table/directory allocation, PD entry management, PPGTT creation, VMA bind/unbind wrappers, page-table stash allocation/mapping/freeing, hardware enable hooks, and base PPGTT initialization.

## Important APIs/Data Structures
- `alloc_pt()`, `alloc_pd()`, and `__alloc_pd()` create page table/directory structures and backing objects.
- `free_px()` frees page tables or directories.
- `__set_pd_entry()`, `clear_pd_entry()`, and `release_pd_entry()` manage directory entries and use counts.
- `i915_ppgtt_init_hw()` applies GTT workarounds and enables Gen6/Gen7 PPGTT hardware paths.
- `i915_ppgtt_create()` dispatches to Gen6 or Gen8+ constructors.
- `ppgtt_bind_vma()`/`ppgtt_unbind_vma()` implement generic VM VMA ops.
- `i915_vm_alloc_pt_stash()`, `i915_vm_map_pt_stash()`, and `i915_vm_free_pt_stash()` preallocate page-table structures for binding.

## Control Flow
Creation chooses the generation-specific PPGTT constructor, then traces the new VM. Binding first ensures the VA range is allocated via `vm->allocate_va_range()`, sets PTE flags for read-only and LMEM resources, inserts entries, and applies a write memory barrier. Unbind clears the VM range and invalidates the VMA TLB. Stash allocation estimates needed PT/PD counts across levels, allocates chains, maps their backing objects under the VM reservation lock, then frees any unused stash entries.

## Dependencies
The file depends on `intel_gtt.h` for VM structures/callbacks, `gen6_ppgtt.h` and `gen8_ppgtt.h` for generation constructors/enables, GEM LMEM allocation, and trace helpers.

## Integration Points
`intel_gtt.c` implements many lower-level helpers used here. VMA bind/unbind paths call the `ppgtt` VMA ops installed by `ppgtt_init()`. Migration builds a special PPGTT and uses the stash/foreach/allocate callbacks. LRC code reads PPGTT page-directory DMA addresses for context image setup.

## Risks
PD entry use counts and spin locking must prevent freeing active page tables. `pd_count()` intentionally overestimates for later misalignment; underestimation would cause bind-time allocation failures. PTE flags must match resource readonly/LMEM state. Optional callbacks such as `foreach` and `allocate_va_range` may be missing on unsupported VM implementations and must be checked by callers.

## Test/Build Signals
Build validates Gen6/Gen8 PPGTT constructor availability. Runtime signals include successful PPGTT creation, VMA binding/unbinding, page-table stash behavior, and TLB invalidation. PPGTT behavior is indirectly exercised by VM and migration selftests.
