# Research: sources/linux/arch/mips/include/asm/types.h

## Purpose
Selects the generic LL64 integer type model for MIPS. It exists mainly so MIPS code can include a canonical arch `types.h` without redefining the integer universe locally.

## Important APIs/Data Structures
The file contributes an include path and guard but no additional API surface in this snapshot.

## Control Flow
Compile-time include-only behavior.

## Dependencies
Direct dependencies: `asm-generic/int-ll64.h`. These includes show whether the header is binding to generic kernel helpers, other MIPS arch contracts, or exported uapi definitions.

## Integration Points
Transitively used by large portions of the arch and uapi type stack.

## Risks
Low on its own; most risk would come from changing the selected generic model.

## Test/Build Signals
The file is mostly compile-time metadata or macro glue, so validation comes more from successful inclusion and downstream use than from direct unit-style execution.
