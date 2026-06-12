# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/NativePDB/inline_sites_live.cpp

## Purpose
Checks that live debugging through NativePDB preserves inline-site frames and variables for always-inlined functions.

## Important APIs/Data Structures
Defines `use(int)`, always-inlined `bar(int param)`, always-inlined `foo(int param)` with local `local`, and `main` that calls `foo(argc)`. Breakpoint comments mark inline locations.

## Control Flow
The `%build` substitution builds an executable, LLDB sources `Inputs/inline_sites_live.lldbinit`, and FileCheck expects stops in logical inline frames for `bar` and `foo`. The command script evaluates `param` and `local` at the inline stops.

## Dependencies
Requires `target-windows`, LLDB, FileCheck, the shell `%build` wrapper, and the companion `.lldbinit` script. It depends on inline debug information and optimized/inlined code shape from the toolchain.

## Integration Points
Exercises NativePDB inline-site parsing, logical frame synthesis, breakpoint resolution in inlined code, and variable location lookup inside inline scopes.

## Risks
Inlining decisions, line-table shifts, or variable location changes can alter frames and values. The test also depends on `always_inline` being honored and the command script using the expected breakpoint sites.

## Test/Build Signals
Passing output shows two breakpoint stops with frame names `bar(param=2)` and `foo(param=1)`, and expression evaluation returns the expected values. Local directives include: // REQUIRES: target-windows; // RUN: %build -o %t.exe -- %s; // RUN: %lldb -f %t.exe -s \; // RUN:     %p/Inputs/inline_sites_live.lldbinit 2>&1 | FileCheck %s The file contains 10 CHECK-related assertion line(s).
