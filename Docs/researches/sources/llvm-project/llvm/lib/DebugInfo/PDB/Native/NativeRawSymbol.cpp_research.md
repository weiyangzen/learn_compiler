# Research: sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/NativeRawSymbol.cpp

Source group: `group-006328-9762a491f803`
Grouped report: `Docs/researches/groups/group-006328-9762a491f803_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/PDB/Native/NativeRawSymbol.cpp`
- Large default/null implementation of the raw symbol interface. Most methods return zero, empty strings, `false`, or null enumerators; `dump()` prints `symIndexId` and `symTag`.
- This is the base class for all native symbols, providing safe defaults for unsupported properties and search operations.
- Integration role is important for partial feature coverage: unsupported symbol kinds still have a stable API surface. Study note: many enums default to arbitrary non-null semantic values like `Cobol` or `Intel8080`, so callers must not treat base defaults as meaningful data.
