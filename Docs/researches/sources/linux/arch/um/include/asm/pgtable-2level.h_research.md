# Research: sources/linux/arch/um/include/asm/pgtable-2level.h

## Purpose
- Supplies UML-specific architecture glue for `pgtable-2level.h`, overriding or augmenting the generic Linux asm contract where UML needs custom behavior.

## Important APIs/Data Structures
- Primary callable surface includes `printk`, `pgd_mkuptodate`.
- Important constants/macros include `PGDIR_SHIFT`, `PGDIR_SIZE`, `PGDIR_MASK`, `PTRS_PER_PTE`, `USER_PTRS_PER_PGD`, `PTRS_PER_PGD`, `pte_ERROR`, `pgd_ERROR`, `set_pmd`, `pte_pfn`.

## Control Flow
- This header has no standalone runtime path; consumers either expand its macros/inlines at compile time or link against the extern declarations it advertises.
- Call sites most often enter through helpers such as `printk`, `pgd_mkuptodate`, with all execution happening in the including compilation unit.
- Preprocessor inclusion of `asm-generic/pgtable-nopmd.h` shapes the active definitions before any caller compiles.

## Dependencies
- It directly includes `asm-generic/pgtable-nopmd.h`, which indicates whether it depends mainly on generic kernel helpers, UML shared glue, or host-side wrappers.
- Most dependencies are architecture glue points: generic asm headers provide defaults, and this file narrows them for UML where needed.

## Integration Points
- Integration happens implicitly whenever generic kernel code includes the UML asm directory and picks up these overrides instead of another architecture's behavior.

## Risks
- Memory-layout assumptions are sensitive here, so off-by-one ranges, stale sync markers, or wrong protection bits can turn into hard-to-debug guest faults.

## Test/Build Signals
- There are no self-tests in the header itself; successful compilation of its includers is the main signal that its contract is still valid.
