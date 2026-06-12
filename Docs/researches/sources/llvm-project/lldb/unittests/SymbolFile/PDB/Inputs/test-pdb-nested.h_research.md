# Research: sources/llvm-project/lldb/unittests/SymbolFile/PDB/Inputs/test-pdb-nested.h

## Purpose
This header fixture provides a nested inline function for PDB line-table and inline-contribution tests.

## Important APIs/Data Structures
The only API is `inline int baz(int n)`. Include guards use `TEST_PDB_NESTED_H`.

## Control Flow
`baz` returns `n + 1`. Its inline definition appears in debug information for source files that include `test-pdb.h`.

## Dependencies
The header has no includes of its own. It is included by `test-pdb.h`, which is included by the source fixtures.

## Integration Points
PDB tests use this header to verify that nested header inline line entries can be resolved when `SourceLocationSpec` has `check_inlines` enabled.

## Risks
Changing the function body or line numbers changes expected PDB line-table addresses and file/line mappings. Removing inline status would undermine header contribution tests.

## Test/Build Signals
Signals are generated PDB line entries for `test-pdb-nested.h` and successful lookup of this header through `SymbolFilePDB::ResolveSymbolContext`.
