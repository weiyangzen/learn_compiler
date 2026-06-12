# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/IndexTests.cpp

## Purpose

`IndexTests.cpp` validates clangd index data structures and index-composition behavior. It covers `SymbolLocation`, `SymbolSlab`, `RelationSlab`, `SwapIndex`, `MemIndex`, `MergedIndex`, and `mergeSymbol()`. The tests establish how symbols, refs, relations, indexed-file metadata, include headers, documentation, definitions, and stale dynamic/static index data are stored, queried, merged, and filtered.

This file is lower-level than `IndexActionTests.cpp`: it mostly builds in-memory indexes or `FileIndex` instances directly, then asserts query results.

## Important APIs and Data Structures

- `SymbolLocation::Position` stores compact line/column values with overflow tracking.
- `SymbolSlab::Builder` and `SymbolSlab` store deduplicated symbols and support lookup/iteration.
- `RelationSlab::Builder` and `RelationSlab` store symbol relations such as `RelationKind::BaseOf`.
- `SwapIndex` owns a replaceable index and must release old backing data on reset.
- `MemIndex` is queried with `FuzzyFindRequest`, `LookupRequest`, `RefsRequest`, and `indexedFiles()`.
- `MergedIndex` composes a dynamic index and static index while suppressing stale static data for files covered by the dynamic index.
- `mergeSymbol()` merges declarations, definitions, reference counts, origins, documentation, type/signature fields, and include-header metadata.
- `IndexContents` records which files have symbols, references, both, or no indexed content.

Local matchers include `named`, `refRange`, `fileURI`, and `IncludeHeaderWithRef`. Test helpers from `TestIndex.h`, `TestTU.h`, and `SyncAPI.h` provide symbol generation, lookup/fuzzy-find wrappers, `FileIndex` updates, and annotated source ranges.

## Control Flow

The initial tests exercise compact position overflow, symbol slab lookup/iteration, relation lookup and duplicate elimination, and `SwapIndex` lifetime behavior.

`MemIndexTest.*` constructs symbols with helper generators and queries them using fuzzy-find and lookup requests. It covers deduplication, result limits and incomplete flags, fuzzy matching, qualified-name scope filtering, case-insensitive matching, indexed-file predicates, and display of template specialization arguments.

`MergeIndexTest.*` builds two indexes and checks lookup, fuzzy-find, refs, and indexed-file behavior through `MergedIndex`. Tests using `FileIndex` simulate stale static index data and fresher dynamic index data by updating synthetic files through `TestTU::build()` and `updateMain()`.

`MergeTest.*` directly calls `mergeSymbol()` to verify field precedence and combination rules. It checks declaration/definition preference, generated-code source preference, documentation exclusion for class-like forward declarations, and include-header reference merging under different definition scenarios.

The final include-header merge test verifies that static include-header metadata can survive through `MergedIndex` fuzzy-find and lookup when the dynamic symbol has the same definition but lacks include headers.

## Dependencies

The file depends on clangd `Annotations.h`, `SyncAPI.h`, `TestIndex.h`, `TestTU.h`, `index/FileIndex.h`, `index/Index.h`, `index/MemIndex.h`, `index/Merge.h`, and `index/Symbol.h`. It also uses Clang index symbol properties and GoogleTest/GoogleMock.

Most inputs are generated in memory. Some tests build parsed ASTs through `TestTU` to update `FileIndex`, but they remain limited to synthetic source strings.

## Integration Points

The suite anchors behavior for:

- Query APIs used by clangd features such as completion, lookup, references, and include insertion.
- Dynamic/static index merging used to combine fresh open-file data with background/static data.
- Stale-data suppression for symbols and refs when dynamic index contents supersede static indexed files.
- Symbol metadata merging for documentation, definitions, generated-file preference, origin bits, and include headers.
- Indexed-file coverage reporting through `IndexContents`.

Changes to symbol identity, fuzzy matching, scope filtering, stale-data policy, include-header metadata, or `mergeSymbol()` precedence rules are likely to require updates here.

## Risks

- Merge behavior intentionally preserves some static data even when dynamic data is newer, such as definitions from static indexes in certain cases; tests document this as generic but potentially surprising behavior.
- Stale symbol/ref suppression depends on accurate `indexedFiles()` content classification. Incorrect file coverage can leak old references or hide valid static results.
- Exact fuzzy-find result sets depend on symbol scoring, scope handling, and template-specialization display logic.
- Include-header merge semantics are nuanced: reference counts are combined, but new include headers may or may not be kept depending on definition state.
- Documentation merging treats class-like symbols specially to avoid surfacing non-documentation comments from forward declarations.

## Test and Build Signals

Relevant suites include `SymbolLocation.*`, `SymbolSlab.*`, `RelationSlab.*`, `SwapIndexTest.*`, `MemIndexTest.*`, `MergeIndexTest.*`, and `MergeTest.*`. High-signal tests are `MemIndexLimitedNumMatches`, qualified-name matching cases, `LookupRemovedDefinition`, `FuzzyFindRemovedSymbol`, `Refs`, `IndexedFiles`, `NonDocumentation`, `MergeIncludesOnDifferentDefinitions`, and `IncludeHeadersMerged`.

Build failures usually indicate API drift in index request/result types, slabs, `MemIndex`, `MergedIndex`, `FileIndex`, or symbol fields. Runtime failures identify changed lookup/fuzzy/ref behavior, stale-data policy, field precedence in symbol merging, or include-header metadata handling.
