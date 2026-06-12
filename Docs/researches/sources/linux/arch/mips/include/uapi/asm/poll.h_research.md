# Research: sources/linux/arch/mips/include/uapi/asm/poll.h

## Purpose
Adds the MIPS-specific `poll` alias constants on top of the generic poll ABI. It keeps the exported event-mask namespace compatible with existing userspace.

## Important APIs/Data Structures
Prominent macros/constants: `POLLWRNORM`, `POLLWRBAND`.

## Control Flow
Constant definitions only.

## Dependencies
Direct dependencies: `asm-generic/poll.h`. These includes show whether the header is binding to generic kernel helpers, other MIPS arch contracts, or exported uapi definitions.

## Integration Points
Used by userspace and kernel interfaces involving poll/select event masks.

## Risks
Small but ABI sensitive; wrong aliases confuse event handling in existing applications.

## Test/Build Signals
The file is mostly compile-time metadata or macro glue, so validation comes more from successful inclusion and downstream use than from direct unit-style execution.
