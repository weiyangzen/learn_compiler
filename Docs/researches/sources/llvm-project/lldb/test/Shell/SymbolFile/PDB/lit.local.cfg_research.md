# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/PDB/lit.local.cfg

## Purpose
Local lit configuration for the DIA-backed PDB shell-test directory.

## Important APIs/Data Structures
Sets `config.environment["LLDB_USE_NATIVE_PDB_READER"] = "0"` so tests default away from NativePDB.

## Control Flow
Lit imports this file before running tests in the directory, and child RUN commands inherit the environment setting.

## Dependencies
Depends on lit configuration support and LLDB recognizing `LLDB_USE_NATIVE_PDB_READER`.

## Integration Points
Separates DIA/PDB reader coverage from the NativePDB directory and prevents tests from silently using the wrong reader.

## Risks
If the variable is removed or changed, this directory may no longer exercise the intended PDB implementation.

## Test/Build Signals
There are no local checks; the signal is correct lit environment setup for descendant tests.
