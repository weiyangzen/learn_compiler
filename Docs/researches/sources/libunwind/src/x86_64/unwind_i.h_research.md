# Research: sources/libunwind/src/x86_64/unwind_i.h

## Purpose
Declares x86_64 backend internals shared across cursor initialization, stepping, register access, trace caching, and resume code.

## Important APIs/Data Structures
DWARF column numbers (`RAX`..`RIP`), backend symbol aliases such as `x86_64_sigreturn`, `ACCESS_MEM_FAST`, and function prototypes for signal-frame helpers and local resume.

## Control Flow
Acts as the backend contract: it binds libunwind’s public register namespace to DWARF columns, wires architecture-specific symbol names, and enables raw memory dereferences in `UNW_LOCAL_ONLY` builds when validation is off.

## Dependencies
Includes `libunwind-x86_64.h`, `libunwind_i.h`, and system `ucontext.h`.

## Integration Points
Included by nearly every x86_64 backend file in this subset. It is the main integration surface between generic DWARF code and the x86_64-specific implementation.

## Risks
The `ACCESS_MEM_FAST` macro trades safety for speed in local-only mode, so misuse can turn bad unwind metadata into raw invalid reads.

## Test/Build Signals
This header has no standalone tests, but its contracts are exercised across the entire x86_64 source and test subset.
