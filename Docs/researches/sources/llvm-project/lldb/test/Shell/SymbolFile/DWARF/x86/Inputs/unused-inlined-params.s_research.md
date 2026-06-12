# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/Inputs/unused-inlined-params.s

## Purpose
This assembly fixture models inlined functions with used, unused, and partially live parameters so LLDB can test frame-variable behavior for inlined call sites.

## Important APIs/Data Structures
It defines functions `main`, `other`, `printf`, and `_start`, inlined regions for `f` and `g`, break labels, `.debug_loc` lists for `used` and `partial` parameters, and DWARF DIEs for abstract subprograms, inlined subroutines, formal parameters, and abstract origins.

## Control Flow
The executable control flow enters `main`, executes inlined `f`, inlined `g`, calls `other`, and `other` contains another inlined `f`. Debug locations change between pre-printf and between-printf labels.

## Dependencies
It depends on x86_64 assembly, DWARF location-list semantics, and consuming LLDB tests that set breakpoints at the named labels.

## Integration Points
The fixture is designed for LLDB inline-frame reconstruction, parameter liveness, abstract-origin resolution, and debug-location evaluation.

## Risks
The live ranges are the core of the test; moving labels or changing instruction order without updating `.debug_loc` will invalidate expected parameter availability.

## Test and Build Signals
No local RUN lines exist. Consuming tests should observe unused parameters omitted or unavailable, used parameters recoverable, and partially live parameters changing availability by breakpoint.
