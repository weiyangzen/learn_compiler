# Research: sources/gcc/libiberty/msdos.c

## Purpose
Provides minimal stub implementations for process and signal APIs missing in the historical `go32`/MS-DOS environment.

## Important APIs/Data Structures
Defines `vfork`, `sigsetmask`, and `waitpid`, plus a global message string. No data structures are used.

## Control Flow
`vfork` just writes an error message, `sigsetmask` is an empty stub, and `waitpid` always returns `-1`.

## Dependencies
Depends implicitly on low-level runtime functions like `write`; otherwise it is almost entirely standalone.

## Integration Points
This file exists purely to satisfy link requirements on very limited DOS targets where full Unix process control is unavailable.

## Risks
These are not real implementations. Any caller that expects working fork, signal-mask, or wait semantics will fail functionally even though the program links.

## Test/Build Signals
No self-tests exist. The main signal is simply whether legacy DOS builds can link.
