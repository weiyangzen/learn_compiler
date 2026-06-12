# Research: sources/llvm-project/libc/src/__support/CPP/scope.h

## Purpose
Implements a minimal scope-exit guard.

## Important APIs/Data Structures
Defines `scope_exit<EF>` with forwarding constructor, move constructor, deleted copy/assignment, destructor execution, `release`, and deduction guide.

## Control Flow
Construction stores the exit function and marks active. Move transfers the function and disables the source. Destruction calls the function unless released.

## Dependencies
Depends on `utility/forward.h`, `utility/move.h`, and libc macros.

## Integration Points
Used for cleanup paths where exceptions and standard library utilities are unavailable.

## Risks
Exit function exceptions are not handled here; moved-from and released states must be respected by callers.

## Test/Build Signals
CMake target `scope`; tests should verify destructor execution, release, and move transfer.
