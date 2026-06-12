# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/NativePDB/native-setting.cpp

## Purpose
Validates how LLDB chooses the NativePDB reader from the `LLDB_USE_NATIVE_PDB_READER` environment variable when DIA is unavailable.

## Important APIs/Data Structures
The program is an empty `main`; the API under test is environment-controlled `target modules dump symfile` behavior across unset, empty, `0`, `1`, and arbitrary nonzero values.

## Control Flow
The test builds an executable, runs LLDB repeatedly with different environment variable values, and checks output prefixes for whether a PDB symbol file is found or native loading is enabled.

## Dependencies
Requires `!diasdk` and `target-windows`, plus `%build`, LLDB, and FileCheck. It relies on the absence of DIA SDK support in this configuration.

## Integration Points
Covers LLDB plugin selection for PDB symbol files and the environment bridge used by the shell tests to force NativePDB behavior.

## Risks
Environment parsing changes can flip the default reader. The test has many RUN lines, so prefix-specific expectations must stay aligned with the intended reader selection matrix.

## Test/Build Signals
Passing means unset/empty/zero/nonzero values produce the expected NO-ENV, ENV0, or ENV1 FileCheck output under a no-DIA build. Local directives include: // REQUIRES: !diasdk, target-windows; // RUN: %build -o %t.exe -- %s; // RUN: env -u LLDB_USE_NATIVE_PDB_READER %lldb %t.exe -o 'target modules dump symfile' 2>&1 | FileCheck --check-prefix=NO-ENV %s; // RUN: env LLDB_USE_NATIVE_PDB_READER= %lldb %t.exe -o 'target modules dump symfile' 2>&1 | FileCheck --check-prefix=NO-ENV %s; // RUN: env LLDB_USE_NATIVE_PDB_READER=0 %lldb %t.exe -o 'target modules dump symfile' 2>&1 | FileCheck --check-prefix=ENV0 %s; plus 24 more directive(s).
