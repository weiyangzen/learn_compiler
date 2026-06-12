# Research: sources/linux/arch/m68k/kernel/vectors.h

## Purpose
This header exposes the early vector-table initialization entry point.

## Important APIs/data structures
It declares a single function: `void base_trap_init(void);`.

## Control flow
There is no logic in the header itself. It exists so early boot code can call the vector-base initialization routine.

## Dependencies
There are no direct includes besides the SPDX header; the declaration is intentionally minimal.

## Integration points
`vectors.c` implements `base_trap_init()`. Early boot assembly such as `sun3-head.S` calls it before `start_kernel()`.

## Risks
As with other low-level headers, declaration drift would break assembly/C integration in the earliest boot phase.

## Test/build signals
Build success is the primary signal. Runtime validation is that early exception vectors are live before later trap setup.
