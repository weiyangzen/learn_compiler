# Research: sources/llvm-project/clang/lib/AST/ComparisonCategories.cpp

Source group: `group-004826-9ba74e5a7bb1`
Grouped report: `Docs/researches/groups/group-004826-9ba74e5a7bb1_research.md`

## `sources/llvm-project/clang/lib/AST/ComparisonCategories.cpp`

Purpose: provides AST-side metadata lookup for C++20 three-way comparison category types and their well-known result objects.

Important symbols/configuration:
- `getComparisonCategoryForBuiltinCmp` maps builtin operand categories to `StrongOrdering` / `PartialOrdering` or no result.
- `ComparisonCategoryInfo::ValueInfo::hasValidIntValue` and `getIntValue` recover the integer representation of category objects via constant evaluation of the single-field STL object.
- `ComparisonCategoryInfo::lookupValueInfo` finds static member objects like `less`, `equal`, `unordered`.
- `ComparisonCategories::lookupInfo`, `lookupInfoForType`, `getInfoForType` lazily cache `std::partial_ordering`, `std::weak_ordering`, `std::strong_ordering`.
- `getCategoryString`, `getResultString`, `getPossibleResultsForType` define name and result-set mappings.

Dependencies:
- Uses AST declaration lookup in namespace `std`, constant-expression evaluation on `VarDecl`, and canonical `CXXRecordDecl` identity.
- Depends on `ASTContext` identifier tables and decl-context lookup.

Integration role:
- Central metadata service for semantic handling of `<=>` and the standard comparison category library types.
- Avoids hardcoding full type definitions beyond expected naming and one-field-object layout.

Risks:
- Assumes standard-library comparison result objects are static members of the corresponding record type and have a one-field integral/enum layout.
- Namespace/type lookup takes the first matching decl from lookup results.
- Only builtin integral, enum, floating, and object-pointer comparison categories are handled here.

Study notes:
- There are two lookup paths: by abstract category enum and by concrete `QualType`.
- The constant-evaluation path is important if studying how Clang materializes category result values.
