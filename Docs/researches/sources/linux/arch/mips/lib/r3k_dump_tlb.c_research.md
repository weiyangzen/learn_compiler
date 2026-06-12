# Research: sources/linux/arch/mips/lib/r3k_dump_tlb.c

## Purpose
- Implements an R3000-style TLB dump helper for debugging older MIPS MMUs.

## Important APIs/Data Structures
- `dump_tlb_regs()` prints the current index/entryhi/entrylo state.
- `dump_tlb_all()` walks all entries through the local `dump_tlb()` helper.

## Control Flow
- The dumper records the current ASID, iterates TLB indices with inline `tlbr`, filters out unused or nonmatching entries, prints the decoded physical/permission bits, and restores the original `EntryHi` ASID state.

## Dependencies
- Depends on R3000-specific entry flag semantics and generic kernel logging.

## Integration Points
- Only built when `CONFIG_CPU_R3000` is enabled from the MIPS lib Makefile.

## Risks
- As with the R4x00 dumper, temporary CP0 state changes must be restored exactly even though the code is only for debugging.

## Test/Build Signals
- The TLB dump output itself is the signal used during MMU fault analysis.
