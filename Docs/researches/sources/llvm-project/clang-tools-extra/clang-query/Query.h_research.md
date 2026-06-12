# Research: sources/llvm-project/clang-tools-extra/clang-query/Query.h

## Purpose
This header defines clang-query's command object hierarchy and the query kinds understood by the parser and runtime.

## Important APIs and Data Structures
It declares `OutputKind`, `QueryKind`, ref-counted `Query`, `QueryRef`, concrete query structs, `SetQuery<T>`, `SetExclusiveOutputQuery`, `EnableOutputQuery`, `DisableOutputQuery`, and `FileQuery`.

## Control Flow
Each query object exposes `run(raw_ostream &, QuerySession &)`. Settings queries mutate fields by member pointer. Output settings can be exclusive (`set output`) or non-exclusive (`enable/disable output`).

## Dependencies
It depends on `QuerySession`, Clang dynamic matcher `VariantValue`, LLVM intrusive ref-counting, and strings/optionals.

## Integration Points
`QueryParser` constructs these objects; `ClangQuery.cpp` runs them in batch or interactive mode; `FileQuery` chains parsing for command files.

## Risks
`RemainingContent` is part of the parser/file execution contract and must be set correctly by query constructors or parser paths. Template specializations for `SetQueryKind` must stay aligned with `QueryKind`.

## Test/Build Signals
Compile-time coverage validates query class definitions. Behavioral tests should assert that each parsed command produces the expected `QueryKind` and session mutation.
