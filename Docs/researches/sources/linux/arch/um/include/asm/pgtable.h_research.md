# Research: sources/linux/arch/um/include/asm/pgtable.h

## Purpose
- Defines UML PTE flag bits, permission helpers, PFN conversions, and the TLB-sync bookkeeping hooks that bridge Linux MM changes to host `mmap` state.

## Important APIs/Data Structures
- Primary callable surface includes `pte_none`, `pte_read`, `pte_exec`, `pte_write`, `pte_dirty`, `pte_young`, `pte_needsync`, `pte_mkclean`, `pte_is_zero`, `pte_get_bits`.
- Important constants/macros include `_PAGE_PRESENT`, `_PAGE_NEEDSYNC`, `_PAGE_RW`, `_PAGE_USER`, `_PAGE_ACCESSED`, `_PAGE_DIRTY`, `_PAGE_PROTNONE`, `_PAGE_SWP_EXCLUSIVE`, `VMALLOC_OFFSET`, `VMALLOC_START`.

## Control Flow
- This header has no standalone runtime path; consumers either expand its macros/inlines at compile time or link against the extern declarations it advertises.
- Call sites most often enter through helpers such as `pte_none`, `pte_read`, `pte_exec`, `pte_write`, `pte_dirty`, `pte_young`, with all execution happening in the including compilation unit.
- Preprocessor inclusion of `asm/page.h`, `linux/mm_types.h`, `asm/pgtable-4level.h`, `asm/pgtable-2level.h`, `as-layout.h` shapes the active definitions before any caller compiles.

## Dependencies
- It directly includes `asm/page.h`, `linux/mm_types.h`, `asm/pgtable-4level.h`, `asm/pgtable-2level.h`, `as-layout.h`, which indicates whether it depends mainly on generic kernel helpers, UML shared glue, or host-side wrappers.
- Most dependencies are architecture glue points: generic asm headers provide defaults, and this file narrows them for UML where needed.

## Integration Points
- Integration happens implicitly whenever generic kernel code includes the UML asm directory and picks up these overrides instead of another architecture's behavior.

## Risks
- Host resource management is a primary risk area here: short I/O, failed ioctls, or incomplete cleanup can leak descriptors or leave guest-visible state inconsistent.
- Interrupt and event ordering matter; races around pending state, suspension, or asynchronous wakeups would likely manifest as lost or duplicated work.
- Memory-layout assumptions are sensitive here, so off-by-one ranges, stale sync markers, or wrong protection bits can turn into hard-to-debug guest faults.

## Test/Build Signals
- There are no self-tests in the header itself; successful compilation of its includers is the main signal that its contract is still valid.
