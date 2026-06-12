# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/PDB/add-symbols.cpp

## Purpose
DIA/PDB shell test that verifies `target symbols add` can attach a renamed PDB and then expose global variable information.

## Important APIs/Data Structures
Defines `struct A` and an empty `main` with a global or static variable `a` checked by `target variable a`. The LLDB command sequence sets a breakpoint, adds `%t-renamed.pdb`, runs, and queries the variable.

## Control Flow
The file is built with clang-cl, the generated PDB is renamed, LLDB first sets a breakpoint without symbols, manually adds the renamed PDB, runs, and checks symbolized breakpoint and variable output.

## Dependencies
Requires `lld`, `target-windows`, `%build`, LLDB, FileCheck, and the DIA-oriented PDB configuration from the directory.

## Integration Points
Covers manual PDB attachment in the non-NativePDB PDB test area and validates that symbol loading affects breakpoints and target variables.

## Risks
PDB identity matching, environment selection of the reader, and line-number stability around `main` can affect results.

## Test/Build Signals
Passing output confirms the renamed PDB is accepted and `target variable a` prints using the loaded debug info. Local directives include: // REQUIRES: lld, target-windows; // RUN: %build --compiler=clang-cl --nodefaultlib --output=%t.exe %s; // RUN: mv %t.pdb %t-renamed.pdb; // RUN: env LLDB_USE_NATIVE_PDB_READER=0 %lldb \; // RUN:   -o "b main" \; plus 12 more directive(s). The file contains 10 CHECK-related assertion line(s).
