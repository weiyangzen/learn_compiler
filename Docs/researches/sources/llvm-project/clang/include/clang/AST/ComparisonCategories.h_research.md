# Research: sources/llvm-project/clang/include/clang/AST/ComparisonCategories.h

Source group: `group-004764-6df1596cacb2`
Grouped report: `Docs/researches/groups/group-004764-6df1596cacb2_research.md`

## `sources/llvm-project/clang/include/clang/AST/ComparisonCategories.h`
- Purpose: models C++20 three-way comparison category types and their standard-library result objects.
- Important symbols: `ComparisonCategoryType`, `ComparisonCategoryResult`, `commonComparisonType`, `getComparisonCategoryForBuiltinCmp`, `ComparisonCategoryInfo` with nested `ValueInfo`, and cache container `ComparisonCategories`.
- Dependencies: AST declarations (`ASTContext`, `CXXRecordDecl`, `VarDecl`, `QualType`, `NamespaceDecl`), LLVM `APSInt`/`DenseMap`, and STL optional/vector/array support.
- Integration role: lets AST/Sema map language comparison semantics onto stdlib category record declarations and constant result objects like `less`, `equal`, or `unordered`.
- Risks: several APIs assert on successful lookup/evaluation; cache keys use `char`-cast enum values; `commonComparisonType` relies on enum ordering to encode weakening semantics.
- Study notes: `makeWeakResult` downgrades `Equal` to `Equivalent` for non-strong categories, which is a core semantic distinction.
