# Research: sources/linux/arch/csky/kernel/atomic.S

## Purpose
This assembly source provides low-level callable routines for the architecture, with control encoded directly in labels and register-level calling conventions. Primary exported entry points include csky_cmpxchg. The leading comments indicate: SPDX-License-Identifier: GPL-2.0.

## Important APIs/Data Structures
Callable routines: csky_cmpxchg. Direct header dependencies start with: linux/linkage.h, abi/entry.h.

## Control Flow
Control flow is register- and label-driven, with explicit prologue/epilogue handling, branches on condition codes, and direct jumps or returns instead of structured C statements.

## Dependencies
The file directly includes linux/linkage.h, abi/entry.h, tying it to architecture register definitions, generic kernel helpers, or generated headers. Assembly routines depend on ABI-specific register conventions, macros from included headers, and exact symbol names expected by C callers or subsystem glue code.

## Integration Points
These routines integrate through exported symbols such as csky_cmpxchg, which are called from C code, trap vectors, or subsystem wrappers expecting exact calling conventions.

## Risks
Register-save mistakes, stack-frame mismatches, or ABI drift can cause silent corruption that ordinary C type checking cannot catch. The file relies on memory-ordering or atomic-instruction semantics, so correctness depends on exact barrier placement and CPU feature assumptions.

## Test/Build Signals
Build validation is assembly and link success under the active ABI, followed by runtime exercise of the exported entry points or trap/hypercall paths. Runtime-oriented smoke points include: csky_cmpxchg.
