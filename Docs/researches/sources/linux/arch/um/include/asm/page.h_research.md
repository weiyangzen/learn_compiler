# Research: sources/linux/arch/um/include/asm/page.h

## Purpose
- Defines UML page-table scalar types, virtual/physical translation helpers, and the architecture view of `PAGE_OFFSET` over host-backed UML physical memory.

## Important APIs/Data Structures
- Important constants/macros include `clear_page`, `copy_page`, `copy_user_page`, `pmd_val`, `pud_val`, `pte_val`, `pte_get_bits`, `pte_set_bits`, `pte_clear_bits`, `pte_copy`.

## Control Flow
- This header has no standalone runtime path; consumers either expand its macros/inlines at compile time or link against the extern declarations it advertises.
- Preprocessor inclusion of `linux/const.h`, `vdso/page.h`, `linux/pfn.h`, `linux/types.h`, `asm/vm-flags.h` shapes the active definitions before any caller compiles.

## Dependencies
- It directly includes `linux/const.h`, `vdso/page.h`, `linux/pfn.h`, `linux/types.h`, `asm/vm-flags.h`, `mem.h`, `asm-generic/memory_model.h`, `asm-generic/getorder.h`, which indicates whether it depends mainly on generic kernel helpers, UML shared glue, or host-side wrappers.
- Most dependencies are architecture glue points: generic asm headers provide defaults, and this file narrows them for UML where needed.

## Integration Points
- Integration happens implicitly whenever generic kernel code includes the UML asm directory and picks up these overrides instead of another architecture's behavior.

## Risks
- Memory-layout assumptions are sensitive here, so off-by-one ranges, stale sync markers, or wrong protection bits can turn into hard-to-debug guest faults.

## Test/Build Signals
- There are no self-tests in the header itself; successful compilation of its includers is the main signal that its contract is still valid.
