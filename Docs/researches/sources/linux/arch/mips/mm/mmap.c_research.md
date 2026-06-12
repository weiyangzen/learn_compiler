# Research: sources/linux/arch/mips/mm/mmap.c

## Purpose
This file implements the MIPS architecture-specific unmapped-area search policy and a kernel virtual-address validity predicate.

## Important APIs/Data Structures
Important APIs are `arch_get_unmapped_area()`, `arch_get_unmapped_area_topdown()`, the shared search engine `arch_get_unmapped_area_common()`, and the exported helper `__virt_addr_valid()`. Key data is `shm_align_mask`, which encodes cache-coloring constraints for shared/file-backed mappings.

## Control Flow
The search logic first validates fixed mappings against `TASK_SIZE` and shared-aliasing constraints, then optionally color-aligns requested addresses for shared/file-backed mappings, and finally asks `vm_unmapped_area()` for either a top-down or bottom-up search. The top-down path explicitly falls back to bottom-up if it fails. `__virt_addr_valid()` separately checks whether a kernel virtual address lies inside the expected direct-mapped range and resolves to a valid PFN.

## Dependencies
It depends on generic Linux mmap placement helpers, MIPS cache-alias policy through `shm_align_mask`, and direct-map PFN translation helpers. Visible compile-time dependencies include `<linux/compiler.h>`, `<linux/elf-randomize.h>`, `<linux/errno.h>`, `<linux/mm.h>`, `<linux/mman.h>`, `<linux/export.h>`, `<linux/personality.h>`, `<linux/random.h>`, ....

## Integration Points
This file integrates cache-aliasing constraints from the active cache backend with the generic Linux mmap layout code, and the direct-address validity helper is exported for other MIPS subsystems.

## Risks
The main risk is aliasing correctness for shared mappings. If `shm_align_mask` or the color-alignment logic drifts from the actual cache backend's needs, shared executable or file-backed mappings can alias in ways that are hard to debug. The top-down fallback policy also affects userspace VA layout stability.

## Test/Build Signals
Build signals are successful linkage of the arch mmap hooks and export of `shm_align_mask` and `__virt_addr_valid()`. Runtime signals are working shared/file mmap placement on alias-prone CPUs and valid direct-address checks by other kernel code.
