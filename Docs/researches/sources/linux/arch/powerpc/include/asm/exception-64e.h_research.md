# Research: sources/linux/arch/powerpc/include/asm/exception-64e.h

## Purpose
Defines Book3E 64-bit low-level exception save-area layout and assembly macros for TLB miss and interrupt return handling.

## Important APIs/data structures
The header defines PACA save offsets (`EX_*`, `EX_TLB_*`), `START_EXCEPTION`, the `TLB_MISS_PROLOG` and `TLB_MISS_RESTORE` families, `SET_IVOR`, and the return macros `RFI_TO_KERNEL` and `RFI_TO_USER`. It also declares `interrupt_base_book3e` to C code.

## Control flow
Assembly exception handlers use `TLB_MISS_PROLOG` to save volatile state across nested exceptions, switch to PACA-managed exception frames, and preserve SRR0/SRR1. Matching epilogs either unwind one nesting level or restore level-0 context for error paths before returning with `rfi`.

## Dependencies
This is primarily assembler-facing and assumes the surrounding Book3E exception code, SPR names, and PACA layout.

## Integration points
Used by low-level Book3E exception assembly, IVOR initialization, and TLB miss handling.

## Risks
This code manages nested exceptions under re-entrancy pressure. Any save-area offset mismatch or SPR misuse would corrupt exception context and likely hard-crash the system.

## Test/build signals
Build signals are successful assembly of Book3E exception paths. Runtime confidence comes from stable interrupt/TLB miss handling and correct nested-exception recovery on Book3E PPC64 systems.
