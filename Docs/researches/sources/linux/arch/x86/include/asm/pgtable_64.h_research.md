# Research: sources/linux/arch/x86/include/asm/pgtable_64.h

## Purpose
Provides the x86-64 concrete page-table globals and inline accessors for leaf and non-leaf entry updates, swap entry encoding, and early extra mappings.

## Important APIs/Data Structures
- Boot-time globals such as `level4_kernel_pgt`, `level3_kernel_pgt`, `level2_fixmap_pgt`, `level1_fixmap_pgt`, and `init_top_pgt` define the canonical initial x86-64 page-table skeleton.
- `native_set_pte/pmd/pud/p4d/pgd()` and the corresponding `native_*_clear()` / `native_*_get_and_clear()` helpers define the raw update semantics for 64-bit entries.
- `native_set_p4d()` and `native_set_pgd()` incorporate PTI shadow-table handling when 5-level paging is not active.
- The `__swp_*` macros define x86-64 swap-entry encoding directly in 64-bit entry space, and helpers like `cleanup_highmap()`, `init_extra_mapping_uc()`, and `init_extra_mapping_wb()` support early mapping maintenance.

## Control Flow
The inline setters are mostly single writes, but `native_set_p4d()` and `native_set_pgd()` branch for PTI shadow-table propagation. Swap encoding is declarative but reflects a distinct control decision: offsets are bitwise inverted so the high physical bits stay set in non-present entries.

## Dependencies
- Includes: `<linux/const.h>`, `<asm/pgtable_64_types.h>`, `<asm/processor.h>`, `<linux/bitops.h>`, `<linux/threads.h>`, `<asm/fixmap.h>`, `<asm/pgtable-invert.h>`.
- Configuration gates visible in this header: `CONFIG_SMP`, `CONFIG_MITIGATION_PAGE_TABLE_ISOLATION`.
- Externally supplied state or entry points referenced directly: `extern p4d_t level4_kernel_pgt[512]`, `extern p4d_t level4_ident_pgt[512]`, `extern pud_t level3_kernel_pgt[512]`, `extern pmd_t level2_kernel_pgt[512]`, `extern pmd_t level2_fixmap_pgt[512]`, `extern pte_t level1_fixmap_pgt[512 * FIXMAP_PMD_NUM]`.
- Named types declared locally include `struct mm_struct`.
- Callable surface visible from this header includes `paging_init`, `set_pte_vaddr_p4d`, `set_pte_vaddr_pud`, `WRITE_ONCE`, `native_set_pte`, `native_set_pte`, `WRITE_ONCE`, `native_set_pmd`, `native_make_pte`, `native_pte_clear`, ....

## Integration Points
- Consumed by the common `pgtable.h` layer plus x86-64 boot and mapping-init code that manipulates the initial paging hierarchy.
- Connects to PTI, KMSAN, fixmap, GUP fast-permission checks, and kcore virtual-address translation.

## Risks
- Top-level update helpers must preserve PTI shadow semantics; missing that link breaks user/kernel page-table pairing.
- The swap-entry encoding is ABI with the rest of MM and with crash-analysis tools that inspect raw entries.

## Test/Build Signals
- Coverage should include x86-64 with and without PTI, plus early-mapping and swap paths.
