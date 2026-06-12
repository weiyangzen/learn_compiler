# Research: sources/linux/arch/x86/include/asm/pgtable_32.h

## Purpose
Collects the 32-bit x86 page-table entry points, boot page-table globals, and the build-time selection between classic two-level and PAE three-level paging implementations.

## Important APIs/Data Structures
- `swapper_pg_dir`, `initial_page_table`, and `initial_pg_pmd` are the boot-time top-level paging artifacts exported to the rest of the 32-bit architecture code.
- `paging_init()` and `sync_initial_page_table()` declare the major initialization entry points for bringing the 32-bit page tables online.
- The file chooses `pgtable-3level.h` for `CONFIG_X86_PAE` and `pgtable-2level.h` otherwise, making it the selector between the two 32-bit paging modes.
- `kpte_clear_flush()` documents the canonical pattern for clearing a kernel PTE and immediately flushing the corresponding kernel TLB entry.
- `PAGE_TABLE_SIZE(pages)` and `LOWMEM_PAGES` are sizing helpers used when reserving boot-time `.brk` space for initial page tables.

## Control Flow
The main control decision is compile-time: PAE versus non-PAE includes. Runtime helpers are limited to PTE clear/flush sequencing and the exported paging-init entry points implemented elsewhere.

## Dependencies
- Includes: `<asm/pgtable_32_types.h>`, `<asm/processor.h>`, `<linux/threads.h>`, `<linux/bitops.h>`, `<linux/list.h>`, `<linux/spinlock.h>`.
- Configuration gates visible in this header: `CONFIG_X86_PAE`.
- Externally supplied state or entry points referenced directly: `extern pgd_t swapper_pg_dir[1024]`, `extern pgd_t initial_page_table[1024]`, `extern pmd_t initial_pg_pmd[]`.
- Named types declared locally include `struct mm_struct`, `struct vm_area_struct`.
- Callable surface visible from this header includes `paging_init`, `sync_initial_page_table`.

## Integration Points
- Consumed by 32-bit boot, head, and MM init code, and by common x86 pgtable logic once the per-mode include has been chosen.

## Risks
- This file sits on the boundary between head-time boot page tables and the steady-state MM implementation, so mis-sizing or mis-selecting the paging mode causes very early boot failures.

## Test/Build Signals
- Coverage should include 32-bit PAE and non-PAE kernels, especially early boot paths.
