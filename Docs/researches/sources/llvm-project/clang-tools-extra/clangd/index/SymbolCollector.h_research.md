# Research: sources/llvm-project/clang-tools-extra/clangd/index/SymbolCollector.h

## Purpose
This header declares `SymbolCollector`, the `index::IndexDataConsumer` implementation clangd uses to collect symbols, references, and relations from AST and preprocessor indexing callbacks.

## Important APIs/Data Structures
`SymbolCollector::Options` controls fallback paths, include-path collection, pragma includes, reference counting/filtering, header refs, origin, macro collection, main-file symbol/ref policy, reserved-name filtering, documentation storage, and per-file filtering. Public methods include `shouldCollectSymbol()`, `getRefContainer()`, indexing callbacks, `handleMacros()`, `takeSymbols()`, `takeRefs()`, `takeRelations()`, `shouldIndexFile()`, and `finish()`.

## Control Flow
Callers configure options, construct the collector, attach a preprocessor, run Clang indexing, call `finish()`, and then take immutable slabs. During callbacks the collector accumulates symbol builders, ref builders, relation builders, include-provider state, referenced-symbol counts, and ID caches.

## Dependencies
It depends on macro collection, include-cleaner records/types, `Ref`, `Relation`, `Symbol`, `SymbolID`, `SymbolLocation`, `SymbolOrigin`, Clang AST/source/index/code-completion types, and LLVM containers.

## Integration Points
`FileIndex` uses it for dynamic main-file and preamble indexing. `IndexAction` uses it for static indexing. The collector is the producer for all index data consumed by `MemIndex`, `Dex`, serialization, and merge layers.

## Risks
Options interact in subtle ways: enabling refs without `RefsInHeaders`, disabling main-file symbols, or changing include collection can alter downstream query behavior. The collector owns several caches whose lifetime is tied to one AST/indexing run.

## Test/Build Signals
Tests should instantiate collectors with different option combinations and verify resulting slabs. Build signals often surface when Clang `IndexDataConsumer`, code-completion, or include-cleaner APIs change.
