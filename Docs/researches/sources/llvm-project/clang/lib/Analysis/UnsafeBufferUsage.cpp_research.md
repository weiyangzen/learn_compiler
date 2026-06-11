# Research: sources/llvm-project/clang/lib/Analysis/UnsafeBufferUsage.cpp

Source group: `group-004850-8a4d83f79201`
Grouped report: `Docs/researches/groups/group-004850-8a4d83f79201_research.md`

## `sources/llvm-project/clang/lib/Analysis/UnsafeBufferUsage.cpp`
Core implementation of Clang’s unsafe-buffer analysis and fix-it synthesis. It walks AST bodies/initializers, classifies unsafe pointer/buffer operations, groups related variables, and optionally emits replacement suggestions.

Important symbols:
- `FastMatcher`, `MatchDescendantVisitor`, `forEachDescendant*`: lightweight AST traversal/matching layer used instead of higher-level ASTMatchers for performance.
- Safety helpers such as `isPtrBufferSafe`, `isSafeSpanTwoParamConstruct`, `isSafeArraySubscript`, `isNullTermPointer`, and libc-format parsing helpers encode the analysis’ accepted “safe” patterns.
- `Gadget` hierarchy splits patterns into `WarningGadget` and `FixableGadget`; concrete gadgets cover pointer arithmetic, dereference, array subscripting, `std::span` construction, libc calls, annotated functions, etc.
- `DeclUseTracker`, variable grouping logic, and `FixitStrategy` plumbing determine whether all uses of a variable are understood well enough to rewrite it.
- Entry points are `clang::checkUnsafeBufferUsage(...)` and `clang::matchUnsafePointers(...)`.

Dependencies/integration:
- Deeply tied to Clang AST, source-location, lexer, format-string, and attribute infrastructure.
- Uses generated gadget lists via `UnsafeBufferUsageGadgets.def`.
- Delegates policy and diagnostics to `UnsafeBufferUsageHandler`, including opt-out regions and formatting of inserted attributes.

Risks:
- Heuristic-heavy; safe/unsafe recognition is intentionally incomplete and can yield false positives/false negatives.
- Fix-its are source-text based and fragile around macros, unusual declarators, attributes/specifiers, overloads, and unsupported declarations.
- Suggestion generation is mostly limited to locals/parameters and specific rewrite strategies (`std::span`, `std::array`).
- Large file with many special cases; regressions are likely when extending gadget coverage.

Study notes:
- The main pipeline is `populateStmtsForFindingGadgets` -> `findGadgets` -> `applyGadgets`.
- Warning discovery and fixable-use discovery are separated; fixes are only attempted when all relevant uses are “claimed”.
- Function-parameter rewrites may synthesize overload shims to preserve old raw-pointer entry points.
