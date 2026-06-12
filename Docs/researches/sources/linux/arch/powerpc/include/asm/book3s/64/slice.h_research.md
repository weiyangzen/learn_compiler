# Research: sources/linux/arch/powerpc/include/asm/book3s/64/slice.h

## Purpose
Declares the PPC64 hash-mode slice allocator interface used to choose page sizes and unmapped regions across user address space. Slices partition the address space so different ranges can use different page sizes.

## Important APIs/Data Structures
Important definitions are `SLICE_LOW_SHIFT`, `SLICE_HIGH_SHIFT`, slice count/index macros, `SLB_ADDR_LIMIT_DEFAULT`, and the APIs `slice_get_unmapped_area()`, `get_slice_psize()`, `slice_set_range_psize()`, `slice_init_new_context_exec()`, and `slice_setup_new_exec()`.

## Control Flow
The header itself provides no implementations, but it defines the compile-time presence of custom unmapped-area hooks only when `CONFIG_PPC_64S_HASH_MMU` is enabled. Runtime implementations elsewhere consult and update per-mm slice metadata to place mappings and choose page sizes.

## Dependencies
Depends on the hash-mode page-table range constant `H_PGTABLE_RANGE`, `DEFAULT_MAP_WINDOW_USER64`, and generic MM structures. HUGETLB support influences which generic hooks are advertised.

## Integration Points
Integrated with mmap placement, exec setup, and hash-mode page-size selection on PPC64. Higher-level MM code sees these hooks when deciding where to place mappings in user space.

## Risks
Slice bookkeeping errors can misplace mappings or choose incompatible page sizes for a range. Because the functionality is hash-specific but exposed through generic MM hooks, mode assumptions must remain consistent.

## Test/Build Signals
Build signals are successful exposure of unmapped-area hooks in hash-mode configs. Runtime signals are sensible mmap placement and page-size selection behavior for PPC64 hash processes.
