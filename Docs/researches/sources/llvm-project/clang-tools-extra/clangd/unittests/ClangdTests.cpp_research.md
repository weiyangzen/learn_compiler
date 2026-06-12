# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/ClangdTests.cpp

## Purpose
`ClangdTests.cpp` is a broad unit-test suite for `ClangdServer` behavior: parsing, reparsing, diagnostics, config propagation, compile-command changes, threading, formatting, preamble/VFS behavior, completion fallbacks, custom AST actions, clang-tidy filtering, memory profiling, tweak formatting, and inactive-region publication.

## Important APIs/Data Structures
The file uses `ClangdServer`, `ClangdServer::Callbacks`, `MockFS`, `MockCompilationDatabase`, `OverlayCDB`, `GlobalCompilationDatabase`, sync helpers such as `runCodeComplete()`, `runLocateSymbolAt()`, and `runCustomAction()`, `Annotations`, `TestTU`, `ConfigFragment`, `TidyProvider`, `Tweak`, `FeatureModuleSet`, `MemoryTree`, and clang tooling replacements. Local helpers include `ErrorCheckingCallbacks`, `MultipleErrorCheckingCallbacks`, `replacePtrsInDump()`, `dumpAST()`, `dumpASTWithoutMemoryLocs()`, and `parseSourceAndDumpAST()`.

## Control Flow
Early tests parse sources, headers, and reparses by adding documents to a server and dumping ASTs through `customAction()`. Reparse and compile-command tests mutate mock filesystem or CDB state and assert diagnostics/AST changes. Threading tests issue randomized add/remove/completion/xref requests or deliberately overlap reparses while checking callback serialization. Later tests exercise formatting, system-header invalidation, preamble stat caches, fallback completion before preamble or compile commands are ready, custom actions, stack-overflow resilience, tidy check disabling, server memory profiling, feature-module tweaks, and inactive preprocessor regions.

## Dependencies
The file depends on most of clangd's server-facing test infrastructure: annotations, server, completion, compile commands, global CDB, sync API, mock FS, test TU, tidy provider, tweaks, memory profiling, threading, path support, Clang config/Sema/tooling, LLVM regex/VFS/error utilities, and gMock/gTest. Some behavior is platform- or sanitizer-sensitive, such as stack-overflow testing and library path search.

## Integration Points
These tests cover the core API consumed by the LSP layer. They validate `ClangdServer` integration with the TU scheduler, diagnostics callbacks, file-system overlays, compilation database updates, preamble invalidation, code completion, xrefs, clang-format, clang-tidy providers, feature modules, and memory profiling.

## Risks
The stress tests are intentionally concurrent and can expose timing-sensitive behavior; idle waits and callback locks are central to stability. AST dump comparisons require pointer-stripping and remain sensitive to Clang AST output changes. Diagnostic text, preamble-cache behavior, and system-header invalidation may vary with Clang, platform, or build flags.

## Test/Build Signals
The file is part of `ClangdTests`. Passing signals include all `ClangdServerTest.*`, `ClangdThreadingTest.*`, and `ClangdServer.*` cases completing with expected diagnostics, AST differences, completion results, formatting edits, memory tree entries, and inactive-region ranges.
