# Research: sources/libunwind/src/ptrace/_UPT_create.c

## Purpose
Allocates the opaque ptrace backend state object used as `as_arg` by remote unwinding sessions.

## Important APIs/Data Structures
Main API is `_UPT_create(pid_t pid)`. Important structure is `struct UPT_info`, especially `pid` and embedded `elf_dyn_info edi`.

## Control Flow
Allocates memory, zeroes it, stores the traced PID, and marks cached unwind-info formats invalid by setting `di_cache.format` and `di_debug.format` to `-1` (and `ktab.format` on IA64).

## Dependencies
Depends on `<string.h>` and `_UPT_internal.h`.

## Integration Points
Entry point for any client building a ptrace-backed unwinding context; the returned object is consumed by all other `_UPT_*` helpers.

## Risks
Main risk is misuse of object lifetime rather than algorithmic complexity.

## Test/Build Signals
Build signal is minimal; runtime signal is that later `_UPT_*` calls can use the returned object and see clean cache state.
