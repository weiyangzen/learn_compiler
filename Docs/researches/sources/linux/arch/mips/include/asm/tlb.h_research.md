# Research: sources/linux/arch/mips/include/asm/tlb.h

## Purpose
Adds MIPS-specific helpers on top of `asm-generic/tlb.h`, primarily around unique EntryHi values used during TLB management. It normalizes how the architecture avoids collisions during probe/update sequences.

## Important APIs/Data Structures
Prominent macros/constants: `_UNIQUE_ENTRYHI`, `UNIQUE_ENTRYHI`, `UNIQUE_GUEST_ENTRYHI`.

## Control Flow
No runtime control flow beyond macro expansion. Compile-time ISA width and feature macros decide how unique EntryHi values are formed.

## Dependencies
Direct dependencies: `asm/cpu-features.h`, `asm/mipsregs.h`, `asm-generic/tlb.h`. These includes show whether the header is binding to generic kernel helpers, other MIPS arch contracts, or exported uapi definitions.

## Integration Points
Included by TLB management code, context switching, and MM paths that need architecture-specific TLB helper constants in addition to the generic API.

## Risks
Wrong uniqueness rules can produce stale or conflicting TLB entries, which typically surface as memory corruption rather than clean faults.

## Test/Build Signals
The file is mostly compile-time metadata or macro glue, so validation comes more from successful inclusion and downstream use than from direct unit-style execution.
