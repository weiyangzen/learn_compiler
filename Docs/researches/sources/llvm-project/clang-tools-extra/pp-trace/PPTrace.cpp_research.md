# Research: sources/llvm-project/clang-tools-extra/pp-trace/PPTrace.cpp

## Purpose
Implements the `pp-trace` executable, a Clang tooling frontend that prints preprocessor callback activity as a YAML-like trace.

## Important APIs/Data Structures
Defines command-line options `-callbacks` and `-output`, `PPTraceAction`, `PPTraceFrontendActionFactory`, and `main`.

## Control Flow
`main` parses common tooling options, converts comma-separated callback globs into `(GlobPattern, enabled)` filters, creates a `ClangTool`, opens the output file, and runs a frontend action. The action registers `PPCallbacksTracker`, then emits all collected callbacks between `---` and `...` at source-file end.

## Dependencies
Depends on Clang AST/frontend/tooling/option APIs, LLVM command-line, filesystem, glob, output file, colored diagnostics, and the local tracker header.

## Integration Points
Acts as both a user-facing extra tool and a PPCallbacks regression-test driver in the clang-tools-extra lit suite.

## Risks
Filter order is meaningful and invalid glob syntax exits immediately. Output uses text-with-CRLF mode, so tests must account for platform line ending behavior.

## Test/Build Signals
Built by `pp-trace/CMakeLists.txt`; lit tests invoke the binary through `check-clang-extra`.
