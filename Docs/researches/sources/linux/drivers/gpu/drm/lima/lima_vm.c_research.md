# Research: sources/linux/drivers/gpu/drm/lima/lima_vm.c

## Purpose
Implements Lima GPU virtual address management, including VM creation/destruction, BO VA assignment, page-table allocation, page mapping, unmapping, and debug printing.

## Important APIs/Data Structures
Important APIs are `lima_vm_create()`, `lima_vm_bo_add()`, `lima_vm_bo_del()`, `lima_vm_get_va()`, `lima_vm_map_bo()`, `lima_vm_print()`, and `lima_vm_release()`. Internal `struct lima_bo_va` tracks one BO's `drm_mm_node`, VM pointer, list link, and refcount.

## Control Flow
VM creation allocates a write-combined page directory, optionally maps the reserved DLBU page, and initializes a `drm_mm` VA range. BO add finds or creates a BO VA, inserts a node, walks the BO sg table, lazily allocates page-table bundles, and writes PTEs. BO delete decrements refs, unmaps PTEs, removes the node, and frees the VA record. Release tears down `drm_mm`, page tables, page directory, and VM memory.

## Dependencies
Depends on DMA coherent/write-combined allocation, `drm_mm`, scatter-gather DMA iteration, Lima GEM BO state, Lima device VA bounds, and register VM flags from `lima_regs.h`.

## Integration Points
The scheduler holds VM refs while tasks execute and switches MMU page-directory state through `lima_mmu` code. BO mapping is integrated with GEM object lifetime via each BO's `va` list and lock.

## Risks
Page-table allocation is lazy and partial failure must unwind mapped PTEs and `drm_mm` nodes correctly. `lima_vm_bo_del()` assumes a matching BO VA exists. Heap-sized BO unmap uses `heap_size` instead of node size, so callers must keep heap metadata accurate.

## Test/Build Signals
Build signals include successful compilation with DRM MM and DMA APIs. Runtime signals include stable BO mapping/unmapping, correct GPU page translations, useful `lima_vm_print()` output, and absence of MMU page faults during valid workloads.
