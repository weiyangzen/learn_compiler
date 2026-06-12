# Research: sources/llvm-project/clang-tools-extra/clang-tidy/utils/Matchers.h

## Purpose
`Matchers.h` declares reusable AST matchers for clang-tidy checks, covering operator categories, type traits, unevaluated contexts, statement identity, and name/type regex matching.

## Important APIs/data structures
- Inline matchers include `isRelationalOperator`, `isEqualityOperator`, `isExpensiveToCopy`, `isTriviallyDefaultConstructible`, `isTriviallyDestructible`, `isSimpleChar`, and `hasUnevaluatedContext`.
- Matcher functions include `isReferenceToConst()` and `isPointerToConst()`.
- `MatchesAnyListedRegexNameMatcher` matches named declarations by unqualified, qualified, or fully qualified regex mode.
- `NotIdenticalStatementsPredicate` supports `isStatementIdenticalToBoundNode`.
- `MatchesAnyListedTypeNameMatcher` matches formatted `QualType` names.

## Control flow
Most matchers run inline during AST matcher evaluation. Regex-name matching selects the target string based on whether the regex contains or starts with namespace separators. Statement identity uses `BoundNodesTreeBuilder::removeBindings()` with a predicate implemented in the `.cpp` file.

## Dependencies
The header depends on `TypeTraits.h`, Clang AST matchers, concepts expressions, `ASTContext`, LLVM regex, and optional state.

## Integration points
Many clang-tidy checks include this header to express common matcher predicates. The range-conversion base check uses statement identity to pair `begin()` and `end()` arguments.

## Risks
Textual regex matching can be sensitive to declaration names and printing policy. `isExpensiveToCopy` ignores unknown dependent or incomplete types because the underlying trait returns `std::nullopt`.

## Test/build signals
Matcher unit tests should cover each predicate, regex mode, anonymous or unnamed declarations, unevaluated contexts, and type-trait edge cases.
