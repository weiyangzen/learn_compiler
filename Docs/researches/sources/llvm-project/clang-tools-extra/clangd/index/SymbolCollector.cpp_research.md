# Research: sources/llvm-project/clang-tools-extra/clangd/index/SymbolCollector.cpp

## Purpose
This file implements clangd's AST/indexing consumer that turns Clang declarations, macro occurrences, references, and symbol relations into `SymbolSlab`, `RefSlab`, and `RelationSlab` data.

## Important APIs/Data Structures
Major pieces include declaration filters such as `shouldCollectSymbol()`, `HeaderFileURICache`, `handleDeclOccurrence()`, `handleMacroOccurrence()`, `handleMacros()`, `processRelations()`, `finish()`, `addDeclaration()`, `addDefinition()`, `addRef()`, and cached symbol-ID helpers. The private `SymbolRef` struct carries occurrence data until converted into a `Ref`.

## Control Flow
`initialize()` sets up AST context, header URI caching, and completion allocators. Declaration occurrences are normalized for friend/ObjC cases, assigned IDs, optionally counted as references, filtered, converted into refs/relations, and then used to add or update declarations/definitions. Macro handling skips builtin/command-line macros, records macro refs, builds completion data, and later removes include guards. `finish()` increments reference counts, drops header guards, resolves include providers into `Symbol::IncludeHeaders`, clears temporary state, and leaves builders ready for `take*()`.

## Dependencies
It depends on clangd AST/source/completion helpers, include-cleaner analysis and spelling, canonical include mapping, `Ref`, `Relation`, `Symbol`, `SymbolID`, Clang AST/index/preprocessor APIs, and LLVM containers/path utilities.

## Integration Points
`FileIndex` and `IndexAction` configure and run `SymbolCollector` for dynamic and static indexing. Its slabs flow into serialization, in-memory indexes, merge logic, completion, xrefs, call hierarchy, and hierarchy features.

## Risks
Filtering rules are dense and encode policy: anonymous namespaces in headers, function-local symbols, protobuf generated internals, reserved system symbols, main-file-only symbols, and ObjC/framework include behavior. Include selection is delayed and depends on preprocessor/header-search state. Ref containers must correspond to indexed symbols, otherwise call hierarchy data weakens.

## Test/Build Signals
Important tests should cover symbol filtering, preferred canonical declarations, friend and ObjC declarations, macro symbols/refs/header guards, include-header selection including IWYU/system/framework cases, reference kinds and containers, indirect constructor refs, relation extraction, and documentation/completion fields.
