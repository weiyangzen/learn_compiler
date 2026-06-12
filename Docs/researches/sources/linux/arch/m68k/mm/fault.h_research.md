# Research: sources/linux/arch/m68k/mm/fault.h

## Purpose
This header declares the m68k page-fault handling entry points shared within the architecture MM code.

## Important APIs/Data Structures
It forward-declares `struct pt_regs` and declares `do_page_fault()` plus `send_fault_sig()`. Those functions operate on saved register frames and fault metadata supplied by the trap path.

## Control Flow
There is no executable flow in the header. Its role is to expose the page-fault and signal-delivery interfaces so other m68k exception code can call them with the correct signature.

## Dependencies
The header depends on matching definitions in `fault.c` and on whatever includes provide the full `struct pt_regs` definition to callers.

## Integration Points
It ties the trap/exception side of m68k into the MM fault-handling implementation in `fault.c`.

## Risks
The header is minimal, so the main risk is declaration drift. Because page-fault handlers sit on a critical architecture boundary, even small signature mismatches would be disruptive.

## Test/Build Signals
Build signal: successful inclusion and linkage anywhere the architecture fault path references these helpers. There are no standalone runtime behaviors in the header itself.
