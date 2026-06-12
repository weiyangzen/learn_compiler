# Research: sources/llvm-project/clang-tools-extra/clang-query/QueryParser.h

## Purpose
This header declares the parser and completion API for clang-query command text.

## Important APIs and Data Structures
`QueryParser` exposes static `parse(StringRef, const QuerySession &)` and `complete(StringRef, size_t, const QuerySession &)`. Private state includes the remaining line, optional completion position, completion vector, and session reference.

## Control Flow
The parser object lexes words, parses setting subcommands, parses matcher expressions, finalizes queries, and accumulates completions when a completion position is present.

## Dependencies
It depends on `Query.h`, `QuerySession.h`, LLVM `LineEditor`, and C++ size types.

## Integration Points
`ClangQuery.cpp` uses the static API for batch `-c`, interactive readline, and command files through `FileQuery`.

## Risks
The class stores `StringRef` slices into caller-owned command strings, so command text must outlive parsing. Completion relies on pointer arithmetic within that same buffer.

## Test/Build Signals
Parser tests should validate returned query kinds, `RemainingContent`, and completion output for command and matcher contexts.
