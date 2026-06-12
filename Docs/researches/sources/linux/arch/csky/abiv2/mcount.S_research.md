# Research: sources/linux/arch/csky/abiv2/mcount.S

## Purpose
This assembly source provides low-level callable routines for the architecture, with control encoded directly in labels and register-level calling conventions. Primary exported entry points include ftrace_stub, _mcount, ftrace_caller, ftrace_graph_caller, return_to_handler, ftrace_regs_caller. The leading comments indicate: SPDX-License-Identifier: GPL-2.0.

## Important APIs/Data Structures
Callable routines: ftrace_stub, _mcount, ftrace_caller, ftrace_graph_caller, return_to_handler, ftrace_regs_caller, skip_ftrace. Direct header dependencies start with: linux/linkage.h, asm/ftrace.h, abi/entry.h, asm/asm-offsets.h.

## Control Flow
Control flow is register- and label-driven, with explicit prologue/epilogue handling, branches on condition codes, and direct jumps or returns instead of structured C statements.

## Dependencies
The file directly includes linux/linkage.h, asm/ftrace.h, abi/entry.h, asm/asm-offsets.h, tying it to architecture register definitions, generic kernel helpers, or generated headers. Assembly routines depend on ABI-specific register conventions, macros from included headers, and exact symbol names expected by C callers or subsystem glue code.

## Integration Points
These routines integrate through exported symbols such as ftrace_stub, _mcount, ftrace_caller, ftrace_graph_caller, return_to_handler, ftrace_regs_caller, which are called from C code, trap vectors, or subsystem wrappers expecting exact calling conventions.

## Risks
Register-save mistakes, stack-frame mismatches, or ABI drift can cause silent corruption that ordinary C type checking cannot catch.

## Test/Build Signals
Build validation is assembly and link success under the active ABI, followed by runtime exercise of the exported entry points or trap/hypercall paths. Runtime-oriented smoke points include: ftrace_stub, _mcount, ftrace_caller, ftrace_graph_caller, return_to_handler, ftrace_regs_caller.
