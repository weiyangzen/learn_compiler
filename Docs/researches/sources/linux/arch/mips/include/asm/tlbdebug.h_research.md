# Research: sources/linux/arch/mips/include/asm/tlbdebug.h

## Purpose
Declares diagnostic helpers for dumping MIPS TLB state and relevant registers. It exists purely to expose debug entry points.

## Important APIs/Data Structures
Callable surface: `dump_tlb_regs`, `dump_tlb_all`.

## Control Flow
No logic in the header; runtime behavior lives in the dump functions defined elsewhere.

## Dependencies
The header has no direct includes in this snapshot, so its dependencies are mostly implicit: compiler support, surrounding include order, and external definitions referenced by its declarations or macros.

## Integration Points
Used by debug, crash, or bring-up code when TLB state needs to be printed.

## Risks
Low direct risk. The main issue is keeping declarations aligned with optional debug implementations.

## Test/Build Signals
Extern or inline entry points exposed here include `dump_tlb_regs`, `dump_tlb_all`.
