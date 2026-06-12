# Research: sources/llvm-project/clang-tools-extra/clang-tidy/NoLintDirectiveHandler.h

## Purpose
`NoLintDirectiveHandler.h` declares the suppression helper responsible for locating NOLINT directives.

## Important APIs/Data Structures
The main API is `NoLintDirectiveHandler::shouldSuppress(DiagnosticsEngine::Level, const Diagnostic &, StringRef DiagName, SmallVectorImpl<tooling::Diagnostic> &NoLintErrors, bool AllowIO, bool EnableNoLintBlocks)`. The class uses a private PImpl for cache and parsing implementation.

## Control Flow
Consumers create one handler, call `shouldSuppress()` for each diagnostic, and receive both a boolean suppression decision and any malformed-NOLINT diagnostics in the output vector.

## Dependencies
The header depends on Clang diagnostics, LLVM string refs, small-vector forward declarations, tooling diagnostic forward declarations, and `std::unique_ptr`.

## Integration Points
It is owned by `ClangTidyContext` and exposed indirectly for tools that need clang-tidy-compatible suppression behavior.

## Risks
The API leaves note-following-primary suppression to callers, because it is stateless per invocation. `AllowIO` and `EnableNoLintBlocks` materially change suppression coverage and cost.

## Test/Build Signals
Build signals are PImpl linkage and compatibility with Clang diagnostic types. Runtime signals are suppression decisions plus malformed NOLINT diagnostics returned to callers.

