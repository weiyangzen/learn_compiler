# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/NativePDB/break-by-function.cpp

## Purpose
This test verifies that LLDB can set breakpoints by function name using NativePDB debug information, including overloaded and static functions.

## Important APIs/data structures
The source defines three overloads of `OvlGlobalFn`, a `static int StaticFn`, and `main` that calls them.

## Control flow
The file is compiled and linked with a PDB, then LLDB runs `Inputs/break-by-function.lldbinit`, which sets breakpoints on `main`, `OvlGlobalFn`, and `StaticFn`.

## Dependencies
It requires `lld`, `x86`, `%clang_cl`, `lld-link`, `%lldb`, `FileCheck`, and the lldbinit script.

## Integration points
It covers NativePDB function indexing, breakpoint resolver integration, overload handling, static function visibility, and source-line attribution for breakpoint locations.

## Risks
Name lookup may miss static functions, collapse overloads into one location, or set breakpoints at declaration lines rather than executable code.

## Test/build signals
Expected checks include a breakpoint on `main`, `Breakpoint 2: 3 locations` for `OvlGlobalFn`, and a breakpoint on `StaticFn`.
