# Research: sources/llvm-project/clang-tools-extra/clang-tidy/utils/DesignatedInitializers.h

## Purpose
Declares a utility for recovering designator labels for elements of a syntactic initializer list.

## Important APIs/Data Structures
Exports `llvm::DenseMap<SourceLocation, std::string> getUnwrittenDesignators(const InitListExpr *Syn);`.

## Control Flow
The header documents expected behavior: direct aggregate fields produce `.field` labels, nested record fields can produce compound labels, and explicitly written nested lists are not expanded by this helper.

## Dependencies
Includes Clang `Expr` and `SourceLocation`, plus LLVM `DenseMap`.

## Integration Points
Part of `clangTidyUtils`; used by checks that need to associate initializer expressions with fields or array elements.

## Risks
The API keys by source location, so callers must handle duplicate/invalid locations carefully. The function returns only available designators, not a guarantee for every initializer.

## Test/Build Signals
Compilation validates API availability. Behavior is expected to be covered by checks that use the designator map.
