# Research: sources/llvm-project/lldb/unittests/SymbolFile/PDB/Inputs/test-pdb.h

## Purpose
This header fixture links the PDB source files together and creates inline header contribution records for tests.

## Important APIs/Data Structures
It declares `int bar(int n)`, includes `test-pdb-nested.h`, and defines `inline int foo(int n)`. Include guards use `TEST_PDB_H`.

## Control Flow
`foo` returns `baz(n) + 1`, so generated debug info includes this header and the nested header where `baz` is defined. `bar` is supplied by `test-pdb-alt.cpp`.

## Dependencies
It depends on `test-pdb-nested.h`. Both `test-pdb.cpp` and `test-pdb-alt.cpp` include this header.

## Integration Points
PDB tests use this header to verify header lookup with and without inline checking, line-table merging, and symbol context resolution across multiple compilands.

## Risks
Changing line numbers or inline definitions can invalidate address-to-line expectations in `SymbolFilePDBTests`. Removing the nested include would reduce coverage of nested header contributions.

## Test/Build Signals
Signals are PDB line records for `test-pdb.h` in both source compilands and successful inline-aware `ResolveSymbolContext` results.
