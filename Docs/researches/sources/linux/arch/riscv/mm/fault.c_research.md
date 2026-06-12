# Research: sources/linux/arch/riscv/mm/fault.c

## Purpose
Implements the RISC-V page-fault handler, including kernel fault diagnostics, vmalloc fault synchronization, and user/kernel fault dispatch into the generic MM fault machinery.

## Important APIs/data structures
- `handle_page_fault(struct pt_regs *regs)`.
- Diagnostic helpers `show_pte()`, `die_kernel_fault()`, `no_context()`.
- `vmalloc_fault()`, `access_error()`, `mm_fault_error()`, `bad_area*()`.

## Control flow
- The handler extracts `cause` and `badaddr`, gives kprobes first chance, traces the event, and special-cases vmalloc faults on relevant configs.
- Faults without a valid mm or while fault handling is disabled go through `no_context()`, which first attempts exception-table fixup and otherwise kills the task or oopses the kernel.
- User faults try the lockless `lock_vma_under_rcu()` path first, then fall back to `lock_mm_and_find_vma()` retry logic.
- Access permissions are checked before calling `handle_mm_fault()`.
- Error outcomes map to OOM, SIGBUS, SIGSEGV, or fatal kernel faults as appropriate.

## Dependencies
- Generic MM fault core, TLB flush helpers, kprobes, KFENCE, perf software page-fault events, and exception-table fixups.

## Integration points
- Central trap handler for page faults on RISC-V.
- Vmalloc synchronization uses `init_mm` as the reference kernel page table.

## Risks
- Kernel accesses to user memory without `SR_SUM` are treated as fatal unless an exception-table fixup exists.
- Vmalloc fault repair must not take locks because it can run in interrupt/critical contexts.
- Fault retry and signal-pending handling must track generic MM contracts exactly.

## Test/build signals
- Runtime signals include correct user SIGSEGV/SIGBUS behavior, successful vmalloc fault recovery, and useful kernel page-table diagnostics on fatal faults.
