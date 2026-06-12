# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/split-dwarf-inlining.cpp

## Purpose
This compact test checks that split-DWARF inline information contributes breakpoint locations for an always-inlined function.

## Important APIs/data structures
The source defines `__attribute__((always_inline)) int foo(int)` and `int bar(int) { return foo(x); }`.

## Control flow
The file is compiled with `-gsplit-dwarf`, `-g`, and `-fsplit-dwarf-inlining`; LLDB sets a breakpoint by function name `foo`.

## Dependencies
It uses `%clangxx`, `%lldb`, and `FileCheck`.

## Integration points
It exercises LLDB breakpoint resolution through split DWARF inline metadata and abstract/concrete inline subprogram records.

## Risks
Without DWO inline metadata or correct inline indexing, LLDB may set only one breakpoint location or miss the inlined call site.

## Test/build signals
The expected output is `Breakpoint 1: 2 locations`, covering the function and its inline instance.
