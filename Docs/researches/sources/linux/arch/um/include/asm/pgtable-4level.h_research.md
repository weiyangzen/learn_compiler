# Research: sources/linux/arch/um/include/asm/pgtable-4level.h

## Purpose
- Supplies UML-specific architecture glue for `pgtable-4level.h`, overriding or augmenting the generic Linux asm contract where UML needs custom behavior.

## Important APIs/Data Structures
- Primary callable surface includes `printk`, `pgd_mkuptodate`, `pud_clear`, `p4d_clear`, `pte_pfn`, `pfn_pmd`, `phys_to_pfn`, `__pmd`.
- Important constants/macros include `PGDIR_SHIFT`, `PGDIR_SIZE`, `PGDIR_MASK`, `PUD_SHIFT`, `PUD_SIZE`, `PUD_MASK`, `PMD_SHIFT`, `PMD_SIZE`, `PMD_MASK`, `PTRS_PER_PTE`.

## Control Flow
- This header has no standalone runtime path; consumers either expand its macros/inlines at compile time or link against the extern declarations it advertises.
- Call sites most often enter through helpers such as `printk`, `pgd_mkuptodate`, `pud_clear`, `p4d_clear`, `pte_pfn`, `pfn_pmd`, with all execution happening in the including compilation unit.
- Preprocessor inclusion of `asm-generic/pgtable-nop4d.h` shapes the active definitions before any caller compiles.

## Dependencies
- It directly includes `asm-generic/pgtable-nop4d.h`, which indicates whether it depends mainly on generic kernel helpers, UML shared glue, or host-side wrappers.
- Most dependencies are architecture glue points: generic asm headers provide defaults, and this file narrows them for UML where needed.

## Integration Points
- Integration happens implicitly whenever generic kernel code includes the UML asm directory and picks up these overrides instead of another architecture's behavior.

## Risks
- Memory-layout assumptions are sensitive here, so off-by-one ranges, stale sync markers, or wrong protection bits can turn into hard-to-debug guest faults.

## Test/Build Signals
- There are no self-tests in the header itself; successful compilation of its includers is the main signal that its contract is still valid.
