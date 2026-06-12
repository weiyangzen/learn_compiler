# Research: sources/linux/arch/x86/include/asm/mmu_context.h

## Purpose
Implements the x86 `mm_context_t` lifecycle and context-switch helper layer: LDT management, LAM duplication, PKRU-related checks, ASID setup, and the inline pieces of `switch_mm` support.

## Important APIs/Data Structures
- `struct ldt_struct`, `init_new_context_ldt()`, `ldt_dup_context()`, `destroy_context_ldt()`, `load_mm_ldt()`, and `switch_ldt()` define the optional LDT sub-management API.
- `mm_lam_cr3_mask()`, `dup_lam()`, `mm_untag_mask()`, `mm_reset_untag_mask()`, and `arch_pgtable_dma_compat()` cover Linear Address Masking state handling.
- `init_new_context()`, `destroy_context()`, `activate_mm`, `deactivate_mm`, `arch_dup_mmap()`, and `arch_exit_mmap()` are the core context lifecycle helpers.
- `is_64bit_mm()`, `is_notrack_mm()`, `set_notrack_mm()`, and `arch_vma_access_permitted()` expose policy checks that other MM code can call.

## Control Flow
- Fork/exec context creation initializes the mutex, allocates a new context ID by incrementing `last_mm_ctx_id`, resets TLB generation state, optionally seeds pkey allocation, and initializes global-ASID and LDT/LAM state.
- Address-masking helpers are careful about races: `mm_lam_cr3_mask()` uses `READ_ONCE()` because switch paths can race with LAM enablement for kernel threads.
- Memory-map duplication first copies pkey state, informs paravirt code of the new mmap, duplicates LAM state, and finally clones the LDT.
- Access-permission checks intentionally enforce PKRU only for the current process, and never for execute permissions or foreign VMAs.

## Dependencies
- Depends on MM types, pkeys, TLB trace events, x86 TLB flush/paravirt helpers, debug register state, GS-segment helpers, and descriptor support.

## Integration Points
- Sits directly in the x86 process lifecycle: fork, exec, exit_mmap, and context switch logic all consume the helpers from this file.
- Also integrates with paravirtual MM hooks, PKRU enforcement, LDT management, LAM-tagged address support, and temporary-mm switching.

## Risks
- The switch path is concurrency-sensitive. Incorrect preemption assumptions, CR3/LAM races, or missed LDT teardown can break task isolation or crash entry code.
- `arch_vma_access_permitted()` has deliberate exceptions for foreign VMAs and execute accesses; misunderstanding that policy could lead to false positives in permission checks.

## Test/Build Signals
- Build signals include `CONFIG_MODIFY_LDT_SYSCALL`, `CONFIG_ADDRESS_MASKING`, `CONFIG_X86_INTEL_MEMORY_PROTECTION_KEYS`, and `CONFIG_X86_64`.
- The explicit inclusion of `asm-generic/mmu_context.h` indicates this file implements only the x86-specific layer on top of the generic MMU-context contract.
