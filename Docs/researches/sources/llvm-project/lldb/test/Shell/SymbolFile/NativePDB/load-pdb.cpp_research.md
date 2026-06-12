# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/NativePDB/load-pdb.cpp

## Purpose
Verifies that LLDB can manually load a renamed PDB into an executable with `target symbols add` when the PDB filename differs from the embedded expectation.

## Important APIs/Data Structures
The source only defines `main(int, char**)`; the important API under test is the LLDB command sequence `target symbols add`, `b main`, and `image dump symfile`.

## Control Flow
The test builds `foo.exe` and `foo.pdb`, renames the PDB to `bar.pdb`, starts LLDB on the executable, manually adds the renamed PDB, sets a breakpoint, and dumps the symbol file. FileCheck validates the add message, breakpoint location, type record, and compile unit.

## Dependencies
Requires `lld`, `x86`, `clang_cl`, `lld-link`, LLDB, FileCheck, and filesystem operations for the rename.

## Integration Points
Covers LLDB target symbol-file attachment, NativePDB compile-unit loading, breakpoint resolution, and symfile dumping for a manually supplied PDB.

## Risks
The test can fail if UUID/signature matching rejects the renamed PDB, if the PDB is not associated with the image, or if line offsets change around `main`.

## Test/Build Signals
Passing output confirms `bar.pdb` was added to `foo.exe`, `main` is breakable, and `image dump symfile` shows the expected C++ compile unit and function type. Local directives include: // REQUIRES: lld, x86; // RUN: mkdir -p %t/executable; // RUN: rm -f %t/executable/foo.exe %t/executable/bar.pdb; // RUN: %clang_cl --target=x86_64-windows-msvc -Od -Z7 -c /Fo%t/executable/foo.obj -- %s; // RUN: lld-link -debug:full -nodefaultlib -entry:main %t/executable/foo.obj \; plus 6 more directive(s). The file contains 11 CHECK-related assertion line(s).
