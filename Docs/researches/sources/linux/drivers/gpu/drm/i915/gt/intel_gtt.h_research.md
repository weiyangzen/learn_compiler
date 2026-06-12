# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_gtt.h

## Purpose
`intel_gtt.h` is the main contract for i915 GTT address spaces. It defines page-table formats, PTE/PDE bit encodings, VM structures, GGTT/PPGTT containers, page-table helper macros, VMA operation hooks, and the exported functions used by GGTT, PPGTT, migration, reset, and context code.

## Important APIs/Data Structures
- `struct i915_page_table`, `struct i915_page_directory`, and `struct i915_vm_pt_stash` model page-table objects, directory entries, use counts, and preallocated page-table chains.
- `struct i915_vma_ops` provides per-VM `bind_vma` and `unbind_vma` callbacks.
- `struct i915_address_space` owns the `drm_mm`, reservation object, scratch objects, bound/unbound lists, page-table callbacks, insertion callbacks, and VMA ops.
- `struct i915_ggtt` extends the base VM with GMADR mapping, GSM, fence registers, aliasing PPGTT, and global GGTT state.
- `struct i915_ppgtt` extends the base VM with a top-level page directory.
- Inline helpers cover VM type checks, refcounts, reservation refs, page-table indexing, page counts, directory access, and scatter-gather DMA iteration.

## Control Flow
The header establishes a callback-driven VM model. Generic callers lock or refcount an `i915_address_space`, then invoke callback slots such as `allocate_va_range`, `insert_entries`, `clear_range`, `read_entry`, and `cleanup`, while generation-specific implementations provide the actual page-table encoding and MMIO/PTE writes. VMA binding routes through `vm->vma_ops`, and page-table allocation flows through `alloc_pt_dma` or `alloc_scratch_dma`. Refcount helpers split VM object lifetime from shared reservation lifetime.

## Dependencies
The header includes Linux memory, scatterlist, kref, workqueue, and `drm_mm` primitives, plus i915 VMA, memory-region, reset, params, and selftest declarations. It depends on platform-specific code to supply PTE encoders, GGTT/PPGTT constructors, and callback implementations.

## Integration Points
`intel_gtt.c` implements many declarations here. `intel_ppgtt.c`, generation-specific PPGTT files, GGTT code, migration, LRC, and ring code consume the structures and callbacks. The `pte_encode`/`pte_decode` contract integrates with GEM object cache/PAT settings and LMEM flags, while `vma_ops` integrates with VMA resource bind/unbind flows.

## Risks
The header concentrates hardware bit definitions across generations; incorrect constants or callback assumptions affect all VM implementations. `__builtin_choose_expr` helpers require exact type usage. Shared reservation lifetime must match object ownership. `i915_pte_count()` assumes aligned non-zero ranges and not crossing unsupported boundaries. Callback fields may be NULL on unsupported VMs, so callers must validate capabilities before invoking optional operations.

## Test/Build Signals
Successful compilation validates structure visibility across i915 GT, GEM, and generation-specific PPGTT files. Useful runtime signals are PPGTT/GGTT creation, bind/unbind operations, page-table stash allocation, and selftests that exercise VM helpers under `CONFIG_DRM_I915_SELFTEST`.
