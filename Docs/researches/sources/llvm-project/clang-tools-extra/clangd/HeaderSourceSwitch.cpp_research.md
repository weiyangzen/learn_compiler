# Research: sources/llvm-project/clang-tools-extra/clangd/HeaderSourceSwitch.cpp

## Purpose
This implementation supports clangd's switch-header-source feature. It can infer a counterpart file using simple extension probing, or use AST/index symbol locations to choose the best declaration/definition peer.

## Important APIs/data structures
- `getCorrespondingHeaderOrSource(PathRef, IntrusiveRefCntPtr<vfs::FileSystem>)` performs extension-based filesystem probing.
- `getCorrespondingHeaderOrSource(PathRef, ParsedAST&, const SymbolIndex*)` scores candidate files using indexed symbol declaration/definition locations.
- `getIndexableLocalDecls(ParsedAST&)` recursively extracts indexable, non-implicit local declarations from the main file.
- Candidate scoring uses `llvm::StringMap<int>` keyed by resolved target paths.

## Control flow
The filesystem-only path classifies the original extension as source or header/module-interface, swaps to each opposite extension, and returns the first existing path, also checking uppercase extensions. The AST/index path collects symbol IDs for local declarations, looks them up in the index, and awards candidate files: from headers it uses symbol definition locations, and from sources it uses canonical declaration locations. It excludes the original file, then picks the highest score with lexical tie-breaking.

`getIndexableLocalDecls()` walks local top-level declarations, filters out implicit/non-indexable declarations via `SymbolCollector::shouldCollectSymbol()`, descends into non-function declaration contexts, skips namespace declarations themselves, and returns declarations useful for symbol lookup.

## Dependencies
The file depends on `ParsedAST`, clang AST declarations, clangd AST/source/path helpers, `SymbolCollector`, `SymbolIndex`, `URI`, and LLVM algorithms/string maps.

## Integration points
The exported functions back LSP source/header switching. The AST/index overload relies on background or dynamic index availability; without an index it currently returns no AST-derived result. The extension-only overload is useful as a cheap fallback when AST/index data is unavailable.

## Risks
The extension heuristic is order-dependent and only checks same-basename peers in the same directory. The AST/index heuristic depends on index freshness and symbol coverage; if the background index is incomplete, no result is produced. Lexical tie-breaking is deterministic but may not reflect the user's intended counterpart. The code has FIXME notes for using AST-only decl/def locations and file proximity to improve scoring.

## Test/build signals
Tests should cover source-to-header and header-to-source extension swaps, uppercase extensions, unknown extensions, index-based source/header selection, lexical ties, unresolved URIs, and local declaration collection through nested records/namespaces. Build signals come from AST/index API changes and extension list maintenance.
