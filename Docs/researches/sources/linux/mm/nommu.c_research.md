# Research: sources/linux/mm/nommu.c

## Purpose

`sources/linux/mm/nommu.c` is the replacement virtual-memory implementation for systems without an MMU. Because there are no page tables or demand faults, it implements `vmalloc` as physically contiguous kernel allocation, handles `mmap()` by direct file/device mapping or private copied memory, tracks globally shareable regions in an rbtree, and restricts operations such as `munmap()`, `mremap()`, stack growth, and fault handling to what NOMMU can safely support.

## Important APIs and Data Structures

- `struct rb_root nommu_region_tree` and `DECLARE_RWSEM(nommu_region_sem)`: global tree and lock for mapped, potentially shareable `vm_region` objects.
- `static struct kmem_cache *vm_region_jar`: slab cache for `struct vm_region`.
- `atomic_long_t mmap_pages_allocated`: count of pages allocated for copied mmap regions.
- `generic_file_vm_ops`: empty generic file VM operations for NOMMU.
- Vmalloc compatibility APIs: `vmalloc_noprof()`, `vzalloc_noprof()`, `vmalloc_user_noprof()`, node and 32-bit variants, `vfree()`.
- Mapping APIs: `do_mmap()`, `ksys_mmap_pgoff()`, `mmap_pgoff`, old mmap compatibility, `do_munmap()`, `vm_munmap()`, `mremap`.
- Region/VMA helpers: `add_nommu_region()`, `delete_nommu_region()`, `put_nommu_region()`, `setup_vma_to_mm()`, `delete_vma_from_mm()`, `split_vma()`, `vmi_shrink_vma()`.
- Remote access APIs: `access_remote_vm()`, `access_process_vm()`, and `copy_remote_vm_str()` under `CONFIG_BPF_SYSCALL`.
- File truncation guard: `nommu_shrink_inode_mappings()`.

## Control Flow

`mmap_init()` initializes global committed accounting, creates the `vm_region` cache, registers `vm.nr_trim_pages`, and initializes VMA state. Vmalloc-style allocation is mostly redirected to `kmalloc()`/`krealloc()` with highmem stripped and compound-page allocation requested; operations requiring arbitrary virtual remapping such as `vmap()`, `vunmap()`, `vm_map_ram()`, and fault handlers are unsupported and call `BUG()` or return errors.

`do_mmap()` is the main mapping path. It validates flags, length, file capabilities, permissions, executable policy, and security hooks in `validate_mmap_request()`. It converts the request to VMA flags with `determine_vm_flags()`, allocates a `vm_region` and VMA, takes file references, and then locks `nommu_region_sem`. For shareable mappings, it searches `nommu_region_tree` for compatible overlapping regions on the same inode and either reuses them or asks the file's `get_unmapped_area()` for a direct address. If direct mapping is unavailable or inappropriate, `do_mmap_private()` allocates exact pages, optionally reads file contents into the copy, zero-fills short reads, and marks `VM_MAPPED_COPY`. Successful mappings are inserted into the global region tree, optionally zeroed for anonymous mappings, attached to the process maple tree and file interval tree, and icache-flushed on first executable use.

`do_munmap()` requires the requested range to be covered by a single VMA. File-backed mappings generally must be removed as whole VMAs; anonymous copied mappings may be split or shrunk if the boundaries are page-aligned and touch an edge. Whole removals detach the VMA from the mm and file mapping, drop file and region references, and free copied pages when the region usage drops to zero. `exit_mmap()` walks all VMAs, cleans file interval state, deletes VMAs, and destroys the maple tree.

`mremap()` is intentionally narrow. It only accepts exact existing VMA ranges, disallows moving except a no-op fixed address, rejects shared mappings, and permits resizing only within the originally allocated copied region. Remote access helpers simply locate a VMA in the target mm and copy directly to or from the raw address when `VM_MAYREAD` or `VM_MAYWRITE` allows it, because NOMMU addresses are directly usable.

## Dependencies

This file depends on VMA maple-tree iteration, file and inode mapping interval trees, mempolicy-independent mmap security hooks, file `mmap_capabilities()`, `get_unmapped_area()`, `mmap_file()`, page allocation helpers, slab, user-copy helpers, icache flushing, sysctl, overcommit reserve sysctls, and architecture NOMMU context primitives. It deliberately omits normal MMU page-table, fault, and arbitrary virtual remapping machinery.

## Integration Points

The syscall layer reaches this file through `brk`, `mmap_pgoff`, old mmap, `munmap`, and `mremap`. Filesystems and device drivers integrate by advertising NOMMU mmap capabilities and by implementing direct mmap or unmapped-area callbacks. File truncation calls `nommu_shrink_inode_mappings()` to prevent shared mappings beyond the new EOF. Debuggers, procfs, BPF, and ptrace-like users call remote access helpers. Generic kernel code can call the exported vmalloc and remap compatibility functions, but many MMU-specific insertion APIs return `-EINVAL`.

## Risks

NOMMU mapping semantics differ sharply from MMU systems. `MAP_FIXED`, stack expansion, arbitrary remapping, page faults, and most page insertion APIs are unsupported. Private writable file mappings require full memory copies, so large maps can fail early and consume contiguous pages. Shared region reuse must match inode and page offsets carefully to avoid aliasing incompatible mappings. Region reference counts, file references, VMA maple-tree updates, and interval-tree updates must stay balanced across many error paths. Remote access copies directly from target addresses and depends entirely on VMA permission checks and address validity.

## Test and Build Signals

Runtime signals include warnings for invalid `munmap()` ranges, mismatched shared mapping attempts, failed region/VMA allocations, and memory dumps on mmap allocation failure. Tests should cover anonymous private mmap and partial unmap, private file copy mmap with short read zero-fill, direct `MAP_SHARED` device mappings, rejected `MAP_FIXED`, rejected unsupported remap APIs, `mremap()` resize limits, truncate interactions through `nommu_shrink_inode_mappings()`, vmalloc-user remapping with `VM_USERMAP`, and remote read/write helpers. Build coverage requires `CONFIG_MMU=n`, optional `CONFIG_DEBUG_NOMMU_REGIONS`, optional `CONFIG_BPF_SYSCALL`, and architecture old-mmap compatibility where enabled.
