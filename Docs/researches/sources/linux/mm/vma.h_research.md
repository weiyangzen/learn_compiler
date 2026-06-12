# Research: sources/linux/mm/vma.h

## Purpose

`vma.h` is the internal API header for core VMA manipulation. It defines the state structures, helper macros, inline maple-tree iterator wrappers, accounting classifiers, compatibility helpers, and function declarations used by `vma.c`, `vma_init.c`, `vma_exec.c`, and other MM code.

## Important APIs/Data Structures

- `struct vma_prepare` describes the VMAs, file mapping, anon-vma, insertion, and removal work needed around a VMA structural update.
- `struct unlink_vma_file_batch` batches removal of file-backed VMAs from a shared mapping.
- `struct vma_munmap_struct` records a munmap operation, including target VMAs, unmap range, userfaultfd list, accounting deltas, unlock behavior, and PTE-clearing state.
- `enum vma_merge_state` and `struct vma_merge_struct` describe merge attempts, including adjacent VMAs, target range, flags, file, policy, userfaultfd context, anonymous name, copied-from source, behavior modifiers, and internal merge actions.
- `struct unmap_desc` describes a page-table unmap/free operation over one or more detached VMAs.
- Macros such as `UNMAP_STATE`, `VMG_STATE`, and `VMG_VMA_STATE` initialize common state objects.
- Inline wrappers around maple-tree operations include VMA iterator configuration, preallocation, load, store, clear, previous/next range, and empty-area search helpers.

## Control Flow

The header does not implement the large algorithms, but it encodes their expected flow. Callers create a `vma_merge_struct` using `VMG_STATE` or `VMG_VMA_STATE`, then pass it to merge/expand/modify functions. Munmap code creates a `vma_munmap_struct` and often derives an `unmap_desc` through `UNMAP_STATE` or inline initialization helpers. VMA insertion into maple trees uses the pattern of preallocating with `vma_iter_prealloc()`, configuring ranges with `vma_iter_config()`, and storing with `vma_iter_store_new()` or `vma_iter_store_overwrite()`.

The inline compatibility helper `compat_set_vma_from_desc()` applies a `vm_area_desc` back to an existing VMA, including pgoff, file, VMA flags, page protection, vm ops, and private data. Accounting classifiers identify executable, stack, and data mappings from flags. `map_deny_write_exec()` encodes the MDWE policy check for proposed VMA flag transitions.

## Dependencies

This header depends on core MM type declarations being available to consumers, especially `struct vm_area_struct`, `struct mm_struct`, `struct vma_iterator`, maple-tree state, VMA flags, mempolicy, userfaultfd context, files, mappings, and page protections. It assumes the lower-level maple-tree API and VMA attachment/detachment helpers are in scope through included MM headers.

## Integration Points

The declarations in this header are the local contract for VMA lifecycle code. `vma.c` implements most functions declared here; `vma_init.c` implements VMA allocation/freeing; `vma_exec.c` implements exec-only stack setup and relocation. Other MM paths use the declarations for munmap, mremap, mprotect-like modifications, userfaultfd registration, brk growth, stack expansion, VMA lookup gaps, and mmap region creation.

## Risks

The state structures are mutable by design, especially `struct vma_merge_struct`, so callers must not assume fields are stable after merge attempts. Iterator helpers manipulate maple-tree ranges directly and require correct preallocation and positioning by the caller. The `last - 1` range convention means zero-length ranges would be invalid. `compat_set_vma_from_desc()` changes live VMA fields and must only be used in the compatibility path it documents. MDWE checks depend on accurate old/new VMA flag snapshots.

## Test/Build Signals

Build signals are primarily type and configuration coverage: `CONFIG_DEBUG_VM_MAPLE_TREE`, `CONFIG_64BIT`, `CONFIG_STACK_GROWSUP`, and `CONFIG_MMU` change declarations and inline behavior. Debug assertions in store helpers emit maple-tree warnings when iterators are positioned incorrectly. Tests should indirectly cover the header through VMA merge, munmap, mmap, mremap, stack expansion, MDWE, and mmap-prepare compatibility paths that rely on these structures and inline helpers.
