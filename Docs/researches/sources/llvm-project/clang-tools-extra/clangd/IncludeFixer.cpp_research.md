# Research: sources/llvm-project/clang-tools-extra/clangd/IncludeFixer.cpp

## Purpose
This implementation suggests include insertion fixes for diagnostics caused by missing declarations or definitions. It handles incomplete-type diagnostics, unresolved names captured through Sema typo correction, and several diagnostics where clang already names the required standard header.

## Important APIs/data structures
- `IncludeFixer::fix()` dispatches on clang diagnostic IDs and returns candidate `Fix`es.
- `fixIncompleteType()` looks up the symbol for an incomplete tag/enum and suggests headers containing its definition.
- `fixUnresolvedName()` builds a scoped `FuzzyFindRequest` from the last recorded unresolved name.
- `fixesForSymbols()` ranks include headers from symbols, resolves URIs, calculates include spellings, deduplicates headers, and creates fixes.
- `insertHeader()` wraps `IncludeInserter::insert()` and formats the fix message.
- `UnresolvedNameRecorder` is an `ExternalSemaSource` that captures unresolved names during Sema typo correction without returning actual corrections.
- `fuzzyFindCached()` and `lookupCached()` limit index requests and cache slabs by request/ID.

## Control flow
During parsing, clangd can attach `unresolvedNameRecorder()` to Sema. When Sema sees a typo/unresolved name in the main file, the recorder extracts the unresolved identifier, resolved or accessible namespace scopes, and possible unresolved qualifier suffix. Later, when clang emits a matching unresolved-name diagnostic at the same location, `fix()` calls `fixUnresolvedName()`, which fuzzy-finds exact-name symbols in those scopes and converts symbol include headers into insertion fixes.

For incomplete-type diagnostics, `fix()` scans diagnostic arguments for a `QualType`, verifies it is incomplete or an enum lacking definition, looks up the symbol ID, and only suggests includes when the indexed symbol has include headers and declaration/definition URIs indicate the header provides the definition. Some standard diagnostics bypass index lookup and directly suggest headers like `<initializer_list>`, `<typeinfo>`, `<new>`, `<omp.h>`, `<coroutine>`, or `<compare>`.

## Dependencies
The implementation depends on clang diagnostics, Sema/lookup/typo correction, AST type/declaration utilities, source lexing, clangd diagnostics/source/index/header insertion helpers, LLVM JSON formatting for request cache keys, logging/tracing, and symbol include ranking from `Headers.cpp`.

## Integration points
`IncludeFixer` is used by clangd diagnostic generation to attach code actions. It shares `IncludeInserter` with other include insertion features and relies on `SymbolIndex` for mapping names/types to include headers. The external Sema source must be installed during semantic analysis so unresolved names are available when diagnostics are processed.

## Risks
Diagnostic ID coverage is broad but manually maintained; new clang diagnostics may not get include fixes. The unresolved-name association only uses the last recorded unresolved name and exact source-location matching, so multi-error or recovery cases may miss fixes. Index request limits cap work but can suppress suggestions in files with many diagnostics. Scope extraction intentionally ignores class-member scopes and some macro-body cases. Suggestions depend on accurate symbol include metadata and URI resolution.

## Test/build signals
Tests should cover incomplete types, forward-declared enums, unknown names in namespaces and unresolved qualifiers, index request caching/limits, duplicate include deduplication, import-vs-include directives, standard-header diagnostics, macro argument handling, and no suggestions for self/duplicate includes. Build signals are sensitive to clang diagnostic enum changes and Sema `ExternalSemaSource::CorrectTypo` signature changes.
