# Research: sources/llvm-project/lldb/tools/lldb-test/FormatUtil.h

## Purpose
This header declares output formatting utilities for `lldb-test`.

## Important APIs/Data Structures
Important structures are `LinePrinter`, nested move-only `LinePrinter::Line`, and `AutoIndent`. Methods cover indentation, newline handling, line printing, `formatv`-based line formatting, binary dumps, and current indent access.

## Control Flow
Callers create a `LinePrinter`, use `line()` or `printLine`/`formatLine` to emit indented lines, and can scope indentation with `AutoIndent`.

## Dependencies
It depends on LLVM `ArrayRef`, `StringRef`, `Twine`, `formatv`, and raw streams.

## Integration Points
The utilities support `lldb-test` subcommands that need deterministic textual output for tests.

## Risks
`Line` converts to `raw_ostream &`; misuse after move would be unsafe, though assignment is deleted. `AutoIndent` assumes scoped lifetime and a live `LinePrinter`.

## Test/Build Signals
Signals are successful compilation and stable expected-output tests for formatting users.
