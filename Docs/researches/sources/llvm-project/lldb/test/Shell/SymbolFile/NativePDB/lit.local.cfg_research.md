# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/NativePDB/lit.local.cfg

## Purpose
Local lit configuration that forces tests in the NativePDB directory to use LLDB native PDB reader coverage.

## Important APIs/Data Structures
Sets `config.environment["LLDB_USE_NATIVE_PDB_READER"] = "1"` and declares recognized suffixes `.cpp`, `.ll`, `.s`, `.test`, and `.yaml`.

## Control Flow
Lit loads this file before running tests in the directory. The environment variable is then inherited by the RUN lines, and suffix registration controls which files lit treats as tests.

## Dependencies
Depends on lit configuration objects supplied by the LLDB test suite. It does not compile or run code itself.

## Integration Points
Connects the directory-level shell tests to the NativePDB backend by default, ensuring tests do not silently use DIA where available.

## Risks
Incorrect suffixes can hide tests, and changing the environment value can move coverage to a different PDB reader. This can invalidate the intent of NativePDB-specific tests.

## Test/Build Signals
There are no FileCheck lines; the signal is lit discovering the configured suffixes and running child tests with `LLDB_USE_NATIVE_PDB_READER=1`.
