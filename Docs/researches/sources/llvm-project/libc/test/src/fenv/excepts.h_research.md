# Research: sources/llvm-project/libc/test/src/fenv/excepts.h

## Purpose
Provides the shared list of standard floating-point exception constants for fenv tests.

## Important APIs/Data Structures
Defines constexpr EXCEPTS with FE_DIVBYZERO, FE_INVALID, FE_INEXACT, FE_OVERFLOW, and FE_UNDERFLOW, plus ALL_EXCEPTS as their OR combination.

## Control Flow
There is no runtime control flow; including tests iterate this array or use the combined mask.

## Dependencies
Depends only on hdr/fenv_macros.h for FE_* constants.

## Integration Points
Included by the fenv tests that need a portable standard-exception set without relying directly on FE_ALL_EXCEPT.

## Risks
The file deliberately excludes non-standard FE_ALL_EXCEPT extensions, so implementation-specific exceptions are not covered by consumers.

## Test/Build Signals
Build signal is successful constexpr initialization under the active fenv macro definitions.
