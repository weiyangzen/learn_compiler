# Research: sources/linux/mm/interval_tree.c

## Purpose
`interval_tree.c` instantiates interval-tree helpers for file-backed VMA mappings and anonymous VMA chains. These trees support efficient lookup of VMAs or anon-vma chains overlapping a page-offset range.

## Important APIs and Data Structures
For file mappings, `INTERVAL_TREE_DEFINE()` creates `vma_interval_tree` operations over `struct vm_area_struct`, using `shared.rb`, `shared.rb_subtree_last`, `vma_start_pgoff()`, and `vma_last_pgoff()`. The file adds `vma_interval_tree_insert_after()` for ordered insertion after a known predecessor. For anonymous mappings, a second `INTERVAL_TREE_DEFINE()` creates `__anon_vma_interval_tree` operations over `struct anon_vma_chain`, and the exported wrappers are `anon_vma_interval_tree_insert()`, `anon_vma_interval_tree_remove()`, `anon_vma_interval_tree_iter_first()`, `anon_vma_interval_tree_iter_next()`, and optional `anon_vma_interval_tree_verify()`.

## Control Flow
The generated interval-tree code handles normal insert, remove, and iteration. `vma_interval_tree_insert_after()` manually selects the red-black-tree link immediately after `prev`, updates `rb_subtree_last` on the descent path, links the node, and invokes `rb_insert_augmented()`. Anonymous VMA wrapper insert records cached start/end offsets under `CONFIG_DEBUG_VM_RB` before delegating to the generated insert.

## Dependencies
The file depends on `linux/mm.h`, `linux/fs.h`, `linux/rmap.h`, and `linux/interval_tree_generic.h`. It uses red-black tree augmentation through the generic interval-tree macro and VMA offset helpers from MM headers.

## Integration Points
File mapping reverse-map code uses `vma_interval_tree` for `mapping->i_mmap`. Anonymous reverse mapping uses the anon-vma interval tree through `anon_vma_chain`. The debug verifier supports RB-tree consistency checks when `CONFIG_DEBUG_VM_RB` is enabled.

## Risks
Tree augmentation correctness is critical: stale `rb_subtree_last` values can cause missed overlapping VMA lookups. `vma_interval_tree_insert_after()` assumes the new node has the same start offset as `prev`; violating that triggers `VM_BUG_ON_VMA()` and would corrupt ordering. Debug cached offsets must stay synchronized with VMA offset changes.

## Test and Build Signals
Build signals include successful macro instantiation and `CONFIG_DEBUG_VM_RB` coverage. Runtime validation comes from mapping/rmap workloads, page-cache invalidation, migration, reclaim, and anon-vma reverse-map operations. Debug kernels can call `anon_vma_interval_tree_verify()` to catch cached offset drift.
