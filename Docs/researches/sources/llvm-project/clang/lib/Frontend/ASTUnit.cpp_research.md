# Research: sources/llvm-project/clang/lib/Frontend/ASTUnit.cpp

Source group: `group-004914-6573adb3f50f`
Grouped report: `Docs/researches/groups/group-004914-6573adb3f50f_research.md`

## `sources/llvm-project/clang/lib/Frontend/ASTUnit.cpp`
Purpose: core implementation of `ASTUnit`, clang’s reusable translation-unit container for parsing, loading serialized ASTs, preambles, reparsing, diagnostics capture, serialization, and code completion caching.

Important symbols/configuration:
- Utility helpers: `SimpleTimer`, `valueOrNull`, `moveOnNoError`, main-file remapping loader, and hashing helpers for macros/top-level decls.
- Diagnostics infrastructure: `FilterAndStoreDiagnosticConsumer`, `CaptureDroppedDiagnostics`, source-file filtering, and standalone diagnostic translation.
- AST loading path: `LoadFromASTFile()` reconstructs language/PP/header/target state from a serialized AST, builds `Preprocessor`, `ASTContext`, `ASTReader`, and optionally `Sema`.
- Parse/reparse path: `Parse()`, `LoadFromCompilerInvocation()`, `Reparse()`, `ResetForParse()`, and preamble support via `getMainBufferWithPrecompiledPreamble()`.
- Top-level tracking: `TopLevelDeclTrackerConsumer`, `TopLevelDeclTrackerAction`, `ASTUnitPreambleCallbacks`, file-level declaration indexing, and hash maintenance.
- Code completion: `CacheCodeCompletionResults()`, `AugmentedCodeCompleteConsumer`, hidden-name filtering, and reuse of cached global completions.
- Serialization and location helpers: `Save()`, `serialize()`, preamble/main-file location mapping, preprocessing entity access, input kind inference, debug-only concurrency guard.

Dependencies:
- Very broad frontend/AST/sema/serialization stack: `CompilerInvocation`, `CompilerInstance`, `Preprocessor`, `ASTReader/Writer`, `PrecompiledPreamble`, `Sema`, `HeaderSearch`, VFS/FileManager/SourceManager, diagnostics, and LLVM support utilities.

Integration role:
- `ASTUnit` is a high-level orchestration object used by libclang/editor-style workflows where TUs must be loaded, reparsed, queried, code-completed, or serialized incrementally.

Risks:
- This file coordinates many lifetimes manually: remapped buffers, diagnostic clients, preamble state, compiler-instance transfer, and crash-recovery cleanup.
- Multiple paths intentionally swallow errors with `consumeError`, reducing visibility into failures.
- Preamble reuse and location remapping are correctness-sensitive and depend on source-manager identity preservation.
- Hash-based code-completion cache invalidation is approximate by design.

Study notes:
- Read by subsystem: loading, parsing/reparsing, preamble, top-level tracking, code completion, serialization.
- `transferASTDataFromCompilerInstance()` is central to understanding ownership movement from `CompilerInstance` into `ASTUnit`.
