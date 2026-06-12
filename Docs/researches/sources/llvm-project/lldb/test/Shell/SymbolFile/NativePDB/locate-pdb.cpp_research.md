# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/NativePDB/locate-pdb.cpp

## Purpose
Tests automatic PDB discovery through LLDB target debug-file-search paths when the PDB is outside the executable directory.

## Important APIs/Data Structures
Defines a minimal `main`; the LLDB behavior under test is `target.debug-file-search-paths` plus automatic loading of `bar.pdb` for `foo.exe`.

## Control Flow
The test builds `foo.exe` while writing the PDB to a separate symbols directory, runs LLDB with a setting that points at that directory, sets a breakpoint in `main`, and checks that the breakpoint resolves using source information.

## Dependencies
Requires `lld`, `x86`, `clang_cl`, `lld-link`, LLDB, FileCheck, and filesystem setup for executable and symbols directories.

## Integration Points
Exercises LLDB symbol-file location logic, NativePDB image association, and breakpoint resolution after out-of-tree PDB discovery.

## Risks
Search-path behavior, PDB identity matching, and Windows path normalization are central risks. If the PDB cannot be found, breakpoint resolution falls back to less precise symbol information.

## Test/Build Signals
Passing FileCheck output confirms LLDB found the PDB through the configured path and reports a source-qualified `main` breakpoint. Local directives include: // REQUIRES: lld, x86; // RUN: mkdir -p %t/executable; // RUN: rm -f %t/executable/foo.exe %t/executable/bar.pdb; // RUN: mkdir -p %t/symbols; // RUN: rm -f %t/symbols/bar.pdb; plus 8 more directive(s). The file contains 3 CHECK-related assertion line(s).
