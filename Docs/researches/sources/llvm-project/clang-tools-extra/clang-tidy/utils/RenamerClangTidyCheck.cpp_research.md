# Research: sources/llvm-project/clang-tools-extra/clang-tidy/utils/RenamerClangTidyCheck.cpp

## Purpose
`RenamerClangTidyCheck.cpp` implements a base clang-tidy check that finds declaration and macro naming violations, aggregates all usages, and emits diagnostics with coordinated rename fix-its.

## Important APIs/data structures
- `DenseMapInfo<NamingCheckId>` allows `(SourceLocation, StringRef)` keys in LLVM dense maps.
- `NameLookup` represents none, one, or multiple dependent-base lookup results.
- `RenamerClangTidyVisitor` walks declarations, references, type locations, member expressions, constructor initializers, using declarations, nested-name specifiers, and designated initializers.
- `RenamerClangTidyCheckPPCallbacks` records macro definitions and expansions.
- `NamingCheckFailures` maps each canonical failure to failure info, fix status, and usage locations.

## Control flow
The check registers a translation-unit matcher and preprocessor callbacks. AST traversal forwards every relevant spelling to `addUsage()`, which canonicalizes declarations, asks derived hooks for failure info, validates fixability, and records unique spelling locations. Macro callbacks use the macro definition location as the failure key and expansions as usages. At end of translation unit, the check emits one diagnostic per failure and adds replacement fix-its for all recorded usages if safe.

## Dependencies
The implementation depends on Clang AST visitors, matchers, inheritance APIs, preprocessor callbacks, identifier tables, source-manager fixability checks from local `ASTUtils`, and LLVM dense containers.

## Integration points
Derived checks implement `getDeclFailureInfo()`, `getMacroFailureInfo()`, and `getDiagInfo()` while relying on this base for traversal and fix-it aggregation. The `AggressiveDependentMemberLookup` option controls lookup through dependent base classes.

## Risks
Rename fix-its are suppressed inside macros, system headers, scratch space, invalid ranges, keyword conflicts, macro-definition conflicts, and invalid ASCII identifiers. Dependent member resolution can be ambiguous; aggressive lookup may find template-base names but can also increase false positives. Diagnostics are delayed until TU end, so state correctness is critical.

## Test/build signals
Tests should cover redeclarations, overridden methods, templates, constructor/destructor names, using declarations, macros and expansions, dependent bases, invalid fixups, keyword/macro conflicts, and multi-usage replacement sets.
