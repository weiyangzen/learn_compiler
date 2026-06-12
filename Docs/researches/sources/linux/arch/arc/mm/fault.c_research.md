# Research: sources/linux/arch/arc/mm/fault.c

## Purpose
Handles ARC page faults and protection violations, bridging hardware exception state to Linux VMA lookup, permission checks, fault handling, signal delivery, and kernel oops fallback.

## Important APIs/Data Structures
- `handle_kernel_vaddr_fault()` synchronizes task top-level page tables with `swapper_pg_dir` for vmalloc/pkmap/fixmap faults.
- `do_page_fault()` is the main exception entry point.
- Uses `vm_fault_t fault`, `FAULT_FLAG_*`, and `struct vm_area_struct`.

## Control Flow
- Kernel vmalloc-range faults in kernel mode avoid taking locks and copy kernel page-table entries into the current mm.
- Normal user/process faults reject interrupt/no-mm contexts, decode write/execute intent from ECR, and call `lock_mm_and_find_vma()`.
- After permission checks, `handle_mm_fault()` drives demand paging/COW.
- Completion, retry, OOM, SIGBUS, SIGSEGV, extable fixup, or fatal `die("Oops", ...)` paths are selected based on the returned `vm_fault_t` and mode.

## Dependencies
- Depends on generic MM fault core, ARC ECR decoding, and extable recovery.
- Uses perf software page-fault accounting and generic signal delivery helpers.

## Integration Points
- Called from slow-path TLB miss handling in `tlbex.S`.
- Successful faults later flow into TLB/cache update code via `update_mmu_cache_range()`.

## Risks
- Locking rules are strict: kernel-vaddr faults must not take the usual MM locks.
- ECR cause decoding must remain consistent with hardware definitions or write/exec permission decisions will be wrong.
- Fatal-path distinction between retryable faults and true errors is subtle around `VM_FAULT_COMPLETED` and `VM_FAULT_RETRY`.

## Test/Build Signals
- Runtime signals include correct user SIGSEGV/SIGBUS behavior, functioning vmalloc faults, and demand-paging/COW success.
- Fault injection around user-copy and vmalloc accesses exercises both extable and kernel-vaddr special handling.
