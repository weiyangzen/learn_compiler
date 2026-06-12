# Research: sources/llvm-project/clang-tools-extra/clangd/ClangdServer.cpp

## Purpose

`ClangdServer.cpp` implements the embeddable clangd language-feature engine. It owns draft tracking, translation-unit scheduling, dynamic/background index wiring, parse input construction, and asynchronous execution of language features such as completion, hover, navigation, references, code actions, rename, formatting, semantic highlighting, diagnostics, and AST inspection.

Unlike `ClangdLSPServer.cpp`, this file is protocol-agnostic in most places. It works with clangd-native types and callbacks, leaving JSON/LSP adaptation to callers.

## Important APIs/Data Structures

- `ClangdServer::Options::operator TUScheduler::Options`: converts server options into scheduler options.
- `ClangdServer::optsForTest`: provides deterministic low-latency test defaults.
- `ClangdServer` constructor/destructor: builds indexes, scheduler callbacks, optional background index, optional async index tasks, feature modules, and shutdown order.
- `UpdateIndexCallbacks`: `ParsingCallbacks` implementation that:
  - updates dynamic file indexes from preamble and main ASTs,
  - indexes the standard library on demand,
  - forwards diagnostics/status/inactive-regions/semantic-change callbacks to `ClangdServer::Callbacks`.
- `DraftStoreFS`: overlays dirty open buffers over the base filesystem when `UseDirtyHeaders` or dirty-edit-aware operations need it.
- `DraftMgr`: stores current contents and versions of open files.
- `WorkScheduler`: `TUScheduler` instance that owns parsing, preamble/AST caching, request queues, and async action execution.
- Index members:
  - `DynamicIdx`
  - `BackgroundIdx`
  - `MergedIdx`
  - `Index`
- `Transient`: request invalidation policy used for latency-sensitive actions that can be canceled if a newer file version arrives.

## Control Flow

Construction wires the core system:

1. Create optional dynamic file index.
2. Create optional async task runner for index tasks.
3. Instantiate `TUScheduler` with `UpdateIndexCallbacks`.
4. Build the index stack by merging static, background, and dynamic indexes in priority order.
5. Optionally create `BackgroundIndex` with progress callback support.
6. Initialize feature modules with scheduler, index, and filesystem facilities.

Destruction first resets `WorkScheduler`, stopping request threads before other members are torn down. Feature modules are then stopped and blocked until idle.

`addDocument` is the main update path. It stores a draft/version, builds `ParseInputs`, attaches the header filesystem, current index, clang-tidy provider, feature modules, module manager, and parse options, calls `adjustParseInputs`, and schedules an update through `WorkScheduler->update`. New files can boost related files in the background index.

`removeDocument` removes the draft and asks the scheduler to release file resources. `reparseOpenFilesIfNeeded` iterates active drafts and resubmits selected files with existing content and version.

Feature methods generally follow one of four scheduler patterns:

- `runWithPreamble`: used for code completion and signature help.
- `runWithAST`: used for AST-dependent features such as rename, hover, references, semantic ranges, symbols, and diagnostics.
- `runQuick`: used for fast operations such as formatting and folding ranges.
- `run`: used for workspace/index-only operations such as workspace symbols, type hierarchy supertypes/subtypes, and call hierarchy index queries.

Code completion is latency optimized. It can run with stale or absent preambles, uses speculative fuzzy-find requests, appends a trailing newline workaround when needed, applies current config completion options, calls `clangd::codeComplete`, replies before waiting for speculative index work to finish, and updates the cached fuzzy-find request.

Code actions gather quick fixes from diagnostics and tweak refs from ambiguous selections. The implementation filters by requested action kind, deduplicates tweaks across selection alternatives, records availability metrics, and converts certain clang-tidy identifier-naming fixes into rename actions.

Rename and apply-tweak paths use the AST and may read dirty-buffer overlays. Rename can format all produced edits when requested. Tweak application tries ambiguous selections until one prepares successfully and centrally formats edits when the tweak requests formatting.

`blockUntilIdleForTest` waits for scheduler work, index tasks, compilation database work, background indexing, and feature modules. It repeats some checks to account for components that can trigger each other.

`adjustParseInputs` currently handles module-related preamble skipping: it disables preamble build when global skip is set or when required modules exist for the file.

## Dependencies

This file depends on most clangd feature implementations:

- `CodeComplete`, `FindSymbols`, `Format`, `HeaderSourceSwitch`, `Hover`, `InlayHints`, `SemanticHighlighting`, `SemanticSelection`, `XRefs`, `DumpAST`, `Diagnostics`, `ParsedAST`, `Preamble`, and rename/tweak refactoring APIs.
- `TUScheduler`, `DraftStore`, `GlobalCompilationDatabase`, `ThreadsafeFS`, and `Context` for the core scheduling/runtime model.
- `index/FileIndex`, `index/Merge`, `index/Background`, and `index/StdLib` for symbol indexing.
- `clang-include-cleaner/Record`, clang format/tooling/preprocessor/compiler APIs, and LLVM support libraries.

The implementation uses clangd configuration from `Config::current()` in request contexts to tune completion, header insertion, macro filtering, and other behavior.

## Integration Points

- `ClangdLSPServer` is the main external client, but the API is embeddable and not LSP-specific.
- `GlobalCompilationDatabase` supplies compile commands to `TUScheduler`.
- `TUScheduler` calls `UpdateIndexCallbacks`, which update indexes and forward callbacks to embedders.
- `FeatureModuleSet` integrates extension modules at construction, request parsing, and shutdown.
- `ThreadsafeFS` and `DraftStoreFS` determine whether operations see on-disk headers or dirty open buffers.
- `BackgroundIndex` integrates with compile-command project info and reports progress through callbacks.
- `ConfigProvider` integration is provided through `createConfiguredContextProvider`, which loads config and emits config diagnostics through the same callback channel as source diagnostics.

## Risks

- The class is documented as single-threaded from the caller perspective, while many callbacks and actions run asynchronously. Future changes must preserve scheduler/thread ownership assumptions.
- Dynamic index updates capture AST context and callback state into async tasks. Lifetime ordering is carefully arranged; changing member declaration/order or destruction sequence can introduce use-after-free risks.
- Completion intentionally uses stale preambles and can operate in fallback mode, trading completeness for latency.
- Several features assume the file is tracked and return LSP-style invalid-param errors for non-added documents.
- Dirty-buffer overlay behavior differs by option and operation. Rename/tweaks may see dirty files through `DirtyFS`, while many parse paths use `getHeaderFS()`.
- `onFileEvent` is currently a stub, so file-change invalidation is incomplete at this layer.
- Standard library indexing tasks are rare but not controlled by the usual semaphore, so unexpected frequency could affect resource use.
- `blockUntilIdleForTest` is approximate and explicitly accounts for components that may schedule work in response to each other.
- `adjustParseInputs` skips preamble build for module scenarios due to instability around PCH/modules interactions; module support remains a risk area.

## Test/Build Signals

- `optsForTest` signals the intended test configuration: zero debounce, in-memory preambles, and four async threads.
- `blockUntilIdleForTest` is the primary synchronization hook for tests that need all scheduler, index, CDB, background-index, and feature-module work to finish.
- Tests should exercise:
  - add/update/remove document scheduling and diagnostic callback publication,
  - dynamic index updates from preamble/main AST,
  - completion fallback and speculative fuzzy-find behavior,
  - formatting and range conversion errors,
  - rename with and without formatting,
  - code actions with quick fixes, tweaks, ambiguous selections, and clang-tidy rename conversion,
  - inactive region publication,
  - dirty-header behavior,
  - background index progress and related-file boosting.
- Build coverage requires linking against clangd feature libraries, clang tooling/format/preprocessor APIs, and LLVM support.
