# Research: sources/llvm-project/clang/lib/ASTMatchers/ASTMatchersInternal.cpp

Source group: `group-004842-ecbc9dbf6cb4`
Grouped report: `Docs/researches/groups/group-004842-ecbc9dbf6cb4_research.md`

## `sources/llvm-project/clang/lib/ASTMatchers/ASTMatchersInternal.cpp`
- Purpose: base matcher-runtime implementation. It defines dynamic matcher composition, binding, traversal-kind wrapping, name matching helpers, regex construction, and the global matcher objects exported by the AST matcher DSL.
- Important symbols:
  - `DynTypedMatcher`: type-erased matcher wrapper with `constructVariadic`, `withTraversalKind`, `matches`, `matchesNoKindCheck`, `tryBind`, and conversion helpers.
  - `BoundNodesTreeBuilder::visitMatches` / `addMatch`: aggregates alternate binding sets.
  - `VariadicMatcher<Func>`, `IdDynMatcher`, `TrueMatcherImpl`, `DynTraversalMatcherImpl`: core dynamic matcher implementations.
  - Variadic operator functions: `allOfVariadicOperator`, `anyOfVariadicOperator`, `eachOfVariadicOperator`, `optionallyVariadicOperator`, `notUnaryOperator`.
  - `HasNameMatcher` plus `PatternSet`: optimized qualified-name matching, including inline/anonymous namespace skipping.
- Dependencies:
  - Uses Clang AST traits, parent-map traversal, pretty-printing, lexer/token spelling, and LLVM regex/error utilities.
  - `ASTMatchFinder::isTraversalIgnoringImplicitNodes()` is defined here against `ParentMapContext` traversal kind.
- Integration role:
  - Supplies the runtime semantics used by `ASTMatchFinder.cpp`; notably `DynTypedMatcher::matches()` enforces traversal-state gates and clears bindings on failure.
  - Publishes a very large set of matcher singleton objects (`decl`, `stmt`, `cxxRecordDecl`, `has`, `hasDescendant`, `unless`, `mapAnyOf`, etc.) consumed by static and dynamic matcher APIs.
  - `getExpansionLocOfMacro` and `createAndVerifyRegex` support higher-level matchers that inspect macros and regex-based names/selectors.
- Risks:
  - Binding cleanup on failed matches is essential; incorrect reuse of a `BoundNodesTreeBuilder` would leak bindings across branches.
  - `HasNameMatcher::matchesNode` asserts fast and slow implementations agree; changes here can silently perturb name semantics if the assert coverage is insufficient in release builds.
  - `notUnaryOperator` intentionally discards inner bindings; this is correct but easy to misread when debugging missing binds.
- Study notes:
  - The most important control point is `DynTypedMatcher::matches()`: it rewrites the node with `traverseIgnored()`, applies traversal-kind scope, and only then delegates to the matcher implementation.
  - The long tail of exported matcher globals is mostly registration surface; the algorithmic parts are concentrated near the top of the file.
