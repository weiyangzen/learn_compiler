# Research: sources/llvm-project/clang-tools-extra/clang-query/Query.cpp

## Purpose
This file implements executable query objects for clang-query: help, quit, match, let/unlet, settings, and command-file execution.

## Important APIs and Data Structures
It implements `Query::run` overrides for `InvalidQuery`, `NoOpQuery`, `HelpQuery`, `QuitQuery`, `MatchQuery`, `LetQuery`, and `FileQuery`. Internals include `CollectBoundNodes` and optional `QueryProfiler`.

## Control Flow
Invalid queries print an error and fail; help prints command documentation; quit sets `QS.Terminate`; let mutates `QS.NamedValues`. Match queries optionally enable profiling, bind the root matcher, run `MatchFinder` over each AST, set traversal kind, collect bindings, and print diagnostics, pretty output, detailed AST dumps, and final match count according to session flags. File queries read a file and repeatedly parse/run commands using each query's remaining content.

## Dependencies
It depends on `Query.h`, `QueryParser.h`, `QuerySession.h`, AST matchers, ASTUnit, ASTDumper, TextDiagnostic, timers, memory buffers, and raw streams.

## Integration Points
The CLI and command-file mode call these query objects. Dynamic matcher parsing occurs in `QueryParser`, while this file performs actual AST matching and output.

## Risks
Profiling aggregation is keyed by original source filename. Detailed output can be large. FileQuery returns false on the first failed command and writes some errors to `errs` rather than the supplied stream.

## Test/Build Signals
Tests should cover match counts, root binding on/off, output modes, traversal kind effects, profiling toggle, let/unlet named matchers, and file command sequencing.
