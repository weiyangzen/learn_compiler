# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/IndexActionTests.cpp

## Purpose

`IndexActionTests.cpp` validates clangd's static indexing frontend action. It checks that `createStaticIndexingAction()` collects include graphs, source digests, symbols, references, and include-header metadata correctly when run through a Clang `ToolInvocation` over an in-memory filesystem.

The file focuses on behavior at the indexing-action boundary rather than lower-level index data structures.

## Important APIs and Data Structures

- `createStaticIndexingAction(Opts, Callback)` is the production entry point under test. The callback receives an `IndexFileIn`.
- `IndexFileIn` contains indexed `Symbols`, `Refs`, and `Sources`.
- `IncludeGraph` and `IncludeGraphNode` model files, direct includes, source flags such as `IsTU`, content digests, URI keys, and include edges.
- `SymbolCollector::Options` controls indexing behavior, especially `FileFilter`.
- `URI::create()`, `digest()`, and test path helpers provide stable URI and digest expectations.
- `tooling::ToolInvocation`, `FileManager`, `PCHContainerOperations`, and `llvm::vfs::InMemoryFileSystem` run the indexing action without touching real project files.

Local helpers include `toUri()`, matchers for translation-unit nodes, digests, symbol names, URI equality, include headers, and direct include sets, plus `checkNodesAreInitialized()` and `toMap()` for validating include graph structure.

## Control Flow

The `IndexActionTest` fixture owns an in-memory filesystem and a list of file paths added to it. `addFile()` registers files and records their paths. `runIndexingAction()` constructs a `FileManager`, creates the static indexing action, builds Clang command-line arguments, runs `tooling::ToolInvocation`, verifies that source graph nodes were initialized, and returns the collected `IndexFileIn`.

Include-graph tests add a main file and headers, run indexing, convert `IndexFile.Sources` to a map, and assert exact URI-to-node relationships. Covered cases include simple transitive includes, self-inclusion under include guards, skipped files included from multiple locations, and macro/dynamic includes that can produce multiple direct edges.

Symbol-oriented tests verify that warnings do not abort indexing, file filters exclude symbols and refs from skipped files, deeply nested local symbols are skipped, definitions in `.cc` files keep include-header information from declarations in headers, and forward declarations are not preferred over full definitions for include-header metadata.

## Dependencies

The file depends on clangd `Headers.h`, `TestFS.h`, `URI.h`, `index/IndexAction.h`, and `index/Serialization.h`. It also uses Clang source-location/source-manager APIs, Clang tooling, LLVM's in-memory VFS, and GoogleTest/GoogleMock.

It creates all files in memory with paths under `testRoot()`/`testPath()`. No full-project scan is involved.

## Integration Points

This suite integrates:

- The clangd static indexing action with Clang tooling invocation.
- `SymbolCollector::Options` with source-manager file filtering.
- Include graph construction with URI serialization and file content digests.
- Symbol collection with include-header inference from declarations and definitions.
- Reference collection with file filters.
- Diagnostic policy in the indexing action, especially suppression of warnings that would otherwise become fatal under `-Werror`.

Changes to indexing command construction, include graph serialization, URI normalization, file-filter semantics, or symbol include-header heuristics can affect these tests.

## Risks

- Include graph expectations are exact and depend on how Clang reports dynamic includes, skipped guarded files, and self-includes.
- URI and path normalization must remain consistent with `URI::create()` and the in-memory test paths.
- The `FileFilter` tests rely on source-manager file identity and may fail if filtered files still contribute required symbols or refs differently.
- Warning suppression is important: if indexing starts honoring warning-as-error diagnostics, `NoWarnings` can fail by producing incomplete results.
- Include-header selection between forward declarations and full definitions is heuristic and can regress when symbol collection changes.

## Test and Build Signals

The relevant tests are `IndexActionTest.*`. High-signal cases are `CollectIncludeGraph`, `IncludeGraphSkippedFile`, `IncludeGraphDynamicInclude`, `NoWarnings`, `SkipFiles`, `SymbolFromCC`, and `IncludeHeaderForwardDecls`.

Build failures generally indicate API changes in `IndexAction`, `IndexFileIn`, `IncludeGraphNode`, `SymbolCollector::Options`, or Clang tooling setup. Runtime failures indicate changed include graph edges/digests, symbol filtering, reference filtering, diagnostic suppression, or include-header inference.
