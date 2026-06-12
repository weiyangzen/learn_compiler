# Research: sources/linux/arch/mips/include/uapi/asm/bitsperlong.h

## Purpose
Defines the userspace-visible `__BITS_PER_LONG` value for MIPS and delegates common mechanics to the generic header. It is part of the ABI type model.

## Important APIs/Data Structures
Prominent macros/constants: `__BITS_PER_LONG`.

## Control Flow
Compile-time only.

## Dependencies
Direct dependencies: `asm-generic/bitsperlong.h`. These includes show whether the header is binding to generic kernel helpers, other MIPS arch contracts, or exported uapi definitions.

## Integration Points
Used by exported userspace headers and libc tooling that needs the target word size.

## Risks
ABI critical even though the file is small; a wrong value breaks many structure and syscall interface assumptions.

## Test/Build Signals
The file is mostly compile-time metadata or macro glue, so validation comes more from successful inclusion and downstream use than from direct unit-style execution.
