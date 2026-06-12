# Research: sources/linux/arch/mips/include/uapi/asm/resource.h

## Purpose
Defines the MIPS userspace resource-limit numbering differences from the generic defaults. It is part of the stable `getrlimit`/`setrlimit` ABI.

## Important APIs/Data Structures
Prominent macros/constants: `RLIMIT_NOFILE`, `RLIMIT_AS`, `RLIMIT_RSS`, `RLIMIT_NPROC`, `RLIMIT_MEMLOCK`.

## Control Flow
Constant definitions only.

## Dependencies
Direct dependencies: `asm-generic/resource.h`. These includes show whether the header is binding to generic kernel helpers, other MIPS arch contracts, or exported uapi definitions.

## Integration Points
Used by libc and kernel resource-limit syscall paths.

## Risks
ABI visible; wrong numeric assignments break userspace limit management.

## Test/Build Signals
The file is mostly compile-time metadata or macro glue, so validation comes more from successful inclusion and downstream use than from direct unit-style execution.
