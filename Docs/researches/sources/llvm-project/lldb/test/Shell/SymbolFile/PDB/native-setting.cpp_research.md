# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/PDB/native-setting.cpp

## Purpose
Validates PDB reader selection from `LLDB_USE_NATIVE_PDB_READER` when DIA SDK support is available.

## Important APIs/Data Structures
Defines empty `main`; the tested surface is repeated `target modules dump symfile` output under unset, empty, zero, one, and nonzero environment values.

## Control Flow
The executable is built once, then LLDB is launched many times with different environment variables and FileCheck prefixes. The expected matrix differs from the NativePDB no-DIA variant because DIA is available.

## Dependencies
Requires `diasdk` and `target-windows`, plus `%build`, LLDB, and FileCheck.

## Integration Points
Covers LLDB plugin selection between DIA and NativePDB in an environment where both reader paths may exist.

## Risks
Reader selection defaults are easy to regress. The file intentionally mirrors the NativePDB setting test, so prefix expectations must remain reader-specific.

## Test/Build Signals
Passing means each environment value selects the expected PDB reader and emits the corresponding checked symfile output. Local directives include: // REQUIRES: diasdk, target-windows; // RUN: %build -o %t.exe -- %s; // RUN: env -u LLDB_USE_NATIVE_PDB_READER %lldb %t.exe -o 'target modules dump symfile' 2>&1 | FileCheck --check-prefix=NO-ENV %s; // RUN: env LLDB_USE_NATIVE_PDB_READER= %lldb %t.exe -o 'target modules dump symfile' 2>&1 | FileCheck --check-prefix=NO-ENV %s; // RUN: env LLDB_USE_NATIVE_PDB_READER=0 %lldb %t.exe -o 'target modules dump symfile' 2>&1 | FileCheck --check-prefix=ENV0 %s; plus 24 more directive(s).
