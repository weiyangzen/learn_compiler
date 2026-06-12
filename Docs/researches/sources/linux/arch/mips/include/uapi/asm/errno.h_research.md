# Research: sources/linux/arch/mips/include/uapi/asm/errno.h

## Purpose
Defines the MIPS-specific errno extensions on top of the generic base errno set. It is part of the stable userspace ABI.

## Important APIs/Data Structures
Prominent macros/constants: `ENOMSG`, `EIDRM`, `ECHRNG`, `EL2NSYNC`, `EL3HLT`, `EL3RST`, `ELNRNG`, `EUNATCH`, `ENOCSI`, `EL2HLT`, `EDEADLK`, `ENOLCK`.

## Control Flow
Constant definitions only.

## Dependencies
Direct dependencies: `asm-generic/errno-base.h`. These includes show whether the header is binding to generic kernel helpers, other MIPS arch contracts, or exported uapi definitions.

## Integration Points
Used by all userspace and kernel code sharing exported errno numbers.

## Risks
Very ABI sensitive: renumbering or conflicting values breaks application error handling.

## Test/Build Signals
The file is mostly compile-time metadata or macro glue, so validation comes more from successful inclusion and downstream use than from direct unit-style execution.
