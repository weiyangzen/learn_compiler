# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/find-variable-dwo.cpp

## Purpose
This test verifies global variable lookup when DWARF v5 pubnames and split DWARF DWO files are used across multiple translation units.

## Important APIs/data structures
The source conditionally defines `one::foo` and `two::foo`, each an `int`, and includes `_start` for linking. The lookup API is `lldb-test symbols --name=foo --find=variable`.

## Control flow
Two object/DWO pairs are produced through Clang IR and `llc`, split with `llvm-objcopy --split-dwo`, linked together, and searched for `foo`.

## Dependencies
It requires `lld`, `%clangxx`, `llc`, `llvm-objcopy`, `llvm-readobj`, `lldb-test`, and `FileCheck`.

## Integration points
The test covers split-DWARF variable indexing, DWARF v5 pubnames/debug-names handling, namespace-scoped globals, and declaration line reporting.

## Risks
LLDB may fail to consult DWO-backed indexes, lose one compile unit, or produce declaration locations pointing at the skeleton object instead of the source lines.

## Test/build signals
Expected output reports `Found 2 variables` and lists both `foo` variables as `int` with declaration lines in `find-variable-dwo.cpp`.
