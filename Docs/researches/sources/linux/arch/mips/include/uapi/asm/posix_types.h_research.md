# Research: sources/linux/arch/mips/include/uapi/asm/posix_types.h

## Purpose
Defines the MIPS userspace POSIX type tweaks layered on the generic type set, including `__kernel_daddr_t`. It is part of the exported base ABI.

## Important APIs/Data Structures
Key typedefs: `__kernel_daddr_t`. Prominent macros/constants: `__kernel_daddr_t`.

## Control Flow
Compile-time type declarations only.

## Dependencies
Direct dependencies: `asm/sgidefs.h`, `asm-generic/posix_types.h`. These includes show whether the header is binding to generic kernel helpers, other MIPS arch contracts, or exported uapi definitions.

## Integration Points
Used transitively by many other exported MIPS headers.

## Risks
Type-size mismatches propagate widely across the ABI.

## Test/Build Signals
The file is mostly compile-time metadata or macro glue, so validation comes more from successful inclusion and downstream use than from direct unit-style execution.
