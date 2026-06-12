# Research: sources/linux/mm/vma_exec.c

## Purpose

`vma_exec.c` contains VMA-only helpers used during exec setup. It creates the initial temporary stack VMA for a new executable image and later relocates that VMA downward. The file is intentionally narrow and warns that these helpers are not general-purpose VMA relocation or stack-management APIs.

## Important APIs/Data Structures

- `relocate_vma_down(struct vm_area_struct *vma, unsigned long shift)` moves an existing VMA downward by a byte shift and adjusts page tables and VMA range metadata.
- `create_init_stack_vma(struct mm_struct *mm, struct vm_area_struct **vmap, unsigned long *top_mem_p)` allocates and inserts the initial one-page stack VMA near `STACK_TOP_MAX`.
- The relocation path uses `VMA_ITERATOR`, `VMG_STATE`, `PAGETABLE_MOVE`, `vma_expand()`, `move_page_tables()`, `free_pgd_range()`, and `vma_shrink()`.
- The setup path uses `vm_area_alloc()`, `vma_set_anonymous()`, `ksm_execve()`, `vm_flags_init()`, `vm_get_page_prot()`, and `insert_vm_struct()`.

## Control Flow

`create_init_stack_vma()` allocates a fresh VMA, marks it anonymous, and takes the mmap write lock killably. It initializes KSM exec state, places the temporary stack at the architecture maximum stack address, sets stack flags including `VM_STACK_INCOMPLETE_SETUP`, adds soft-dirty when supported, initializes page protections, and inserts the VMA. On success it records one page in `mm->stack_vm` and `mm->total_vm`, unlocks the mmap lock, returns the VMA, and sets the top-memory pointer to the last word-sized address in the VMA. Error paths unwind KSM state, unlock, free the VMA, and clear the output VMA pointer.

`relocate_vma_down()` calculates old and new ranges, ensures the VMA is the first VMA at the target iterator position, expands the VMA to cover both old and new ranges, moves page tables downward, frees now-unused page-table ranges, and shrinks the VMA to the new relocated range. If page-table movement fails after expansion, the function relies on process cleanup to remove the inconsistent intermediate state.

## Dependencies

The file includes `"vma_internal.h"` and `"vma.h"`, so it depends on the same VMA, maple-tree, KSM, page-table, TLB, and MM helpers used by core VMA code. It is declared from `vma.h` only under `CONFIG_MMU`. It also depends on architecture-provided stack bounds such as `STACK_TOP_MAX` and user page-table limits.

## Integration Points

These functions integrate with `execve()` stack creation and adjustment. The initial VMA is inserted through the normal VMA insertion path, so it participates in the mm maple tree, accounting, and anonymous mapping behavior. Relocation uses normal VMA expansion/shrink helpers plus page-table movement and TLB gathering, making it tightly coupled to the generic VMA manipulation code in `vma.c`.

## Risks

The relocation helper is deliberately specialized and can leave cleanup to process teardown if `move_page_tables()` fails after expansion. It assumes there are no intervening VMAs between the new and old range. Arithmetic around `old_start - shift` must not underflow; the function only asserts `new_start <= new_end`, so callers must supply a sensible shift. The initial stack setup must correctly unwind KSM and allocated VMA state on failures. Stack flags include incomplete setup state, so subsequent exec code must finish configuration.

## Test/Build Signals

Build coverage requires `CONFIG_MMU`. Runtime validation is mostly by error returns: `-ENOMEM`, `-EFAULT`, and `-EINTR`. Useful tests include exec failure injection around VMA allocation, killable mmap locking, `ksm_execve()`, and `insert_vm_struct()`, plus stack relocation with overlapping and non-overlapping old/new ranges. Page-table movement failures and TLB cleanup paths are important fault-injection targets.
