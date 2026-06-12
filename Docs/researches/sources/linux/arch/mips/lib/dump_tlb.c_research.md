# Research: sources/linux/arch/mips/lib/dump_tlb.c

## Purpose
- Implements a debug dump of R4x00-style TLB state, including extended fields such as guest IDs, page grain, and hardware table-walker registers when present.

## Important APIs/Data Structures
- `dump_tlb_regs()` prints the current CP0/TLB register set.
- `dump_tlb_all()` iterates the whole TLB through the internal `dump_tlb()` helper.
- `msk2str()` maps page-mask encodings to human-readable strings.

## Control Flow
- `dump_tlb_regs()` reads and prints the active CP0 TLB-related registers, conditionally including guestctl1, pagegrain, framemask, and HTW state depending on CPU features.
- `dump_tlb()` saves the current CP0 state, walks TLB indices with `tlb_read()`, filters unused or irrelevant entries, formats valid entries with ASID/MMID/guestid and page attributes, then restores the saved registers.

## Dependencies
- Depends on kernel logging, CP0/TLB accessors, MMU feature flags, and page/ASID helpers.

## Integration Points
- Used purely for low-level debugging when MIPS generic TLB dump support is enabled.

## Risks
- Although read-only, the code temporarily rewrites CP0 index/entryhi/pagemask state, so it must restore everything exactly to avoid perturbing the running CPU.
- Formatting logic must track evolving CPU feature combinations such as guestid or XPA support.

## Test/Build Signals
- The signal is the emitted TLB dump itself, which is useful during fault analysis and MMU bring-up.
