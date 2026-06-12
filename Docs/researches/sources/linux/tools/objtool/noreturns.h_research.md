# Research: sources/linux/tools/objtool/noreturns.h

## Purpose
Lists known kernel functions that do not return, for inclusion by code that defines the `NORETURN()` macro.

## Important APIs/Data Structures
- Repeated `NORETURN(symbol)` entries enumerate exits, panics, CPU-dead paths, Rust unwind/BUG helpers, Xen/SEV termination paths, and other terminal routines.

## Control Flow
This file is data-like: the including source controls what `NORETURN()` expands to, such as table generation or marking symbols during analysis.

## Dependencies
Requires the includer to define `NORETURN` before including this header. It has no include guard by design in many table-style patterns, though this file itself is a simple list.

## Integration Points
Used by objtool's control-flow analysis to understand calls that terminate execution, preventing false fallthrough/unreachable diagnostics.

## Risks
The list must track kernel behavior. Missing noreturn functions can produce false warnings; incorrectly listed returning functions can hide real control-flow bugs.

## Test/Build Signals
Objtool warning quality is the main signal. Build failures occur if included without a compatible `NORETURN` macro definition.
