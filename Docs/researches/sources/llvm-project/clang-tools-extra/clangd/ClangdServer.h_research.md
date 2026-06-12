# Research: sources/llvm-project/clang-tools-extra/clangd/ClangdServer.h

## Purpose

`ClangdServer.h` declares the central clangd server API used to manage open source files, parse state, indexes, diagnostics, and language features. It is the embeddable interface underneath the LSP layer and exposes asynchronous methods for completion, navigation, formatting, refactoring, symbols, semantic data, diagnostics, and profiling.

The header documents the main threading contract: callers should use `ClangdServer` from a single thread, while slow operations are asynchronous and may invoke callbacks on other threads. Many operations observe cancellation contexts.

## Important APIs/Data Structures

- `ClangdServer::Callbacks`: event hooks for embedders:
  - diagnostics ready,
  - file status updates,
  - background index progress,
  - semantic invalidation,
  - inactive regions ready.
- `ClangdServer::Options`: configuration for scheduler behavior, preamble storage/throttling, modules, dynamic/background/static indexes, context/config providers, clang-tidy, workspace behavior, resource-dir, debounce, implicit cancellation, query-driver globs, folding, feature modules, dirty headers, preamble behavior, include style, and inactive-region publication.
- Public lifecycle/API:
  - constructor/destructor,
  - `addDocument`, `removeDocument`, `reparseOpenFilesIfNeeded`,
  - `getDraft`,
  - `fileStats`,
  - `blockUntilIdleForTest`,
  - `profile`.
- Language features:
  - completion and signature help,
  - declaration/definition/type/implementation/references,
  - source/header switching,
  - highlights, hover, symbols, folding,
  - formatting and on-type formatting,
  - prepare rename and rename,
  - code actions and tweaks,
  - type and call hierarchy,
  - inlay hints,
  - semantic ranges, document links, semantic highlights,
  - AST dump and custom AST action,
  - current-version diagnostics.
- Code action structures:
  - `TweakRef`
  - `DiagRef`
  - `CodeActionInputs`
  - `CodeActionResult`, with quick fixes, tweak refs, and rename actions.
- Private state:
  - CDB and filesystem references,
  - index ownership/merged views,
  - module manager pointer,
  - clang-tidy provider,
  - scheduler and draft store,
  - cached completion fuzzy-find requests,
  - dirty filesystem overlay.

## Control Flow

The declared API is built around tracked documents. Clients call `addDocument` to add/update a file and schedule parsing. The latest draft content is stored, then parse work proceeds asynchronously through the scheduler. Diagnostics and status come back through `Callbacks`.

Feature requests generally require an already tracked file. The method receives file/position/range options plus a callback, schedules the necessary preamble/AST/index work, and eventually invokes the callback with either a result or an error.

Workspace and hierarchy operations that are not tied to current file contents can run against the index without a tracked document, but many position-based operations require a current AST.

Configuration is injected through `ContextProvider`, commonly created by `createConfiguredContextProvider`. This lets request-specific or file-specific config be loaded into `Context::current()` before parsing or feature computation.

The private `adjustParseInputs` hook centralizes final parse-input adjustments before scheduling, currently including module/preamble behavior.

## Dependencies

The header pulls in clangd subsystems by type:

- Feature result APIs: `CodeComplete`, `Hover`, `XRefs`, `SemanticHighlighting`, `Protocol`, `Diagnostics`, `refactor/Rename`, and `refactor/Tweak`.
- Core infrastructure: `DraftStore`, `TUScheduler`, `GlobalCompilationDatabase`, `ThreadsafeFS`, `FeatureModule`, `ConfigProvider`, and `ModulesBuilder`.
- Indexing: `index/Background`, `index/FileIndex`, and `index/Index`.
- Support utilities: `Function`, `MemoryTree`, `Path`.
- Clang tooling replacements and LLVM ADTs/string utilities.

Because many parameter/result types come from these headers, changes to feature-specific structures ripple into this public server API.

## Integration Points

- `ClangdLSPServer` uses this class as its main engine and implements `Callbacks`.
- Non-LSP embedders can call the same API directly but must respect the single-threaded caller contract.
- `GlobalCompilationDatabase` supplies compile commands for newly added files and reparses.
- `ThreadsafeFS` supplies filesystem views for parsing and formatting.
- `FeatureModuleSet` allows optional modules to participate in scheduling, indexing, parse inputs, and feature behavior.
- `SymbolIndex` integration supports static, dynamic, background, and merged indexes for completion, navigation, references, hierarchy, and workspace symbols.
- `ModulesBuilder` integrates experimental module file building into parse inputs.
- Test code uses `optsForTest` and `blockUntilIdleForTest` for deterministic behavior.

## Risks

- The public API is explicitly not stable over time, so embedders must track clangd changes closely.
- Many APIs are asynchronous and callback-based. Callers must keep callback captures valid and handle cancellation/error results.
- Methods often assume files are tracked; misuse can result in errors or stale behavior.
- Options interact in subtle ways: dynamic/static/background indexes can be merged; dirty headers alter filesystem semantics; implicit cancellation changes scheduler invalidation; modules can disable preamble builds.
- Callback concurrency is limited per file for some callbacks but not globally. Embedders must guard shared state.
- `ContextProvider` runs under inherited request/background contexts; incorrect context assumptions can affect config, filesystem, or cancellation behavior.
- `CodeActionInputs::Diagnostics` relies on `DiagRef` range/message identity, which may not uniquely identify diagnostics.
- `UseDirtyHeaders` and `DirtyFS` mean parse and refactor views of files may differ from disk, which is powerful but easy to misuse.

## Test/Build Signals

- `optsForTest` is the recommended baseline for unit tests requiring predictable debounce and threading.
- `blockUntilIdleForTest` is explicitly test-only and should be used after document updates or async feature requests before asserting global state.
- Tests should verify callback delivery for diagnostics, status, semantic invalidation, inactive regions, and background index progress.
- Feature tests should cover tracked-vs-untracked files, cancellation behavior, index-enabled and index-disabled paths, and configuration-sensitive behavior.
- Build tests for this header need all included clangd feature headers and LLVM/Clang tooling dependencies, because it exposes concrete feature/result types rather than a narrow pimpl-style interface.
