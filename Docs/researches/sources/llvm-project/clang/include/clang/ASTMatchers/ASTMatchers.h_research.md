# Research: sources/llvm-project/clang/include/clang/ASTMatchers/ASTMatchers.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/clang/include/clang/ASTMatchers/ASTMatchers.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/clang/include/clang/ASTMatchers/ASTMatchers.h/chunk-8b79e36612ce-00001-of-00002_research.md` |
| 2 | 262144-272578 | `Docs/researches/chunks/sources/llvm-project/clang/include/clang/ASTMatchers/ASTMatchers.h/chunk-8b79e36612ce-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-8b79e36612ce-00001-of-00002`

## `sources/llvm-project/clang/include/clang/ASTMatchers/ASTMatchers.h`

**Purpose:**  
This header defines Clang’s public AST matcher DSL: composable C++ matcher factory functions used with `MatchFinder` to query declarations, statements, expressions, types, type locations, attributes, Objective-C nodes, template constructs, and C++ language features. The chunk is a partial view of the file and ends mid-definition in `cxxNewExpr(hasArraySize(...))`.

**Important symbols/configuration:**  
- `clang::ast_matchers::BoundNodes`: public wrapper over `internal::BoundNodesMap`, used by callbacks to retrieve `.bind("id")` results via `getNodeAs<T>()`.
- Top-level matcher aliases:
  - `DeclarationMatcher`, `StatementMatcher`, `TypeMatcher`, `TypeLocMatcher`, `AttrMatcher`, etc.
- Core matcher constructors:
  - `anything()`, `decl()`, `stmt()`, `expr()`, `qualType()`, `type()`, `typeLoc()`, `attr()`.
- Node-specific matchers:
  - Declaration matchers such as `functionDecl`, `varDecl`, `cxxRecordDecl`, `fieldDecl`, `namespaceDecl`, `enumDecl`, `objcMethodDecl`.
  - Statement/expression matchers such as `callExpr`, `cxxConstructExpr`, `ifStmt`, `forStmt`, `binaryOperator`, `unaryOperator`, `cxxNewExpr`, `lambdaExpr`.
  - Type matchers such as `builtinType`, `recordType`, `pointerType`, `referenceType`, `templateSpecializationType`, `autoType`.
  - TypeLoc matchers such as `pointerTypeLoc`, `referenceTypeLoc`, `templateSpecializationTypeLoc`.
- Traversal/control combinators:
  - `traverse(...)`, `has`, `hasDescendant`, `forEach`, `forEachDescendant`, `findAll`, `hasParent`, `hasAncestor`, `unless`, `anyOf`, `allOf`, `eachOf`, `optionally`.
- Binding/filter helpers:
  - `equalsBoundNode`, `declaresSameEntityAsBoundNode`, `equalsNode`.
- Matcher macros heavily define the API surface:
  - `AST_MATCHER`, `AST_MATCHER_P`, `AST_MATCHER_P2`
  - `AST_POLYMORPHIC_MATCHER`, overload variants
  - `AST_MATCHER_FUNCTION`, `AST_TYPE_TRAVERSE_MATCHER`, `AST_TYPELOC_TRAVERSE_MATCHER_DECL`
- Traversal behavior is explicitly affected by `Finder->isTraversalIgnoringImplicitNodes()`, especially for implicit constructors, default arguments, captures, constructor initializers, and defaulted bodies.

**Dependencies:**  
This header depends broadly on Clang AST headers: declarations, expressions, statements, types, type locations, Objective-C AST nodes, templates, OpenMP clauses, source management, attributes, and AST matcher internals. It also depends on LLVM support utilities including `ArrayRef`, `SmallVector`, `StringRef`, casting helpers, regex, and error handling.

Key internal dependencies include:
- `ASTMatchersInternal.h`
- `ASTMatchersMacros.h`
- `LowLevelHelpers.h`
- `internal::Matcher`
- `internal::BindableMatcher`
- `internal::DynTypedMatcher`
- `internal::VariadicDynCastAllOfMatcher`
- `internal::BoundNodesTreeBuilder`

**Integration role:**  
This is a central public API header for tools such as clang-query, clang-tidy checks, refactoring tools, static analysis utilities, and custom Clang tooling. Most functions return matcher objects that are consumed by `MatchFinder`, which traverses ASTs and invokes user callbacks with `BoundNodes`.

The header bridges high-level DSL calls like:

```cpp
functionDecl(hasName("main"), returns(asString("int")))
```

to low-level AST operations such as `FunctionDecl::getReturnType()`, `Decl::getDeclContext()`, `Expr::IgnoreParenImpCasts()`, `CXXRecordDecl::bases()`, and `SourceManager` location checks.

**Risks / sharp edges visible in chunk:**  
- Many matchers rely on pointer identity or AST ownership assumptions, e.g. `equalsNode`, `equalsBoundNode`.
- Traversal mode changes matcher behavior. Ignoring implicit nodes can suppress default arguments, implicit captures, implicit initializers, defaulted bodies, and implicit methods.
- Some matchers explicitly strip parentheses/casts while others do not, so choosing between `on`, `onImplicitObjectArgument`, `ignoringImpCasts`, `ignoringParenCasts`, and `ignoringParenImpCasts` matters.
- Template matchers distinguish written template arguments from canonical specialization arguments; `hasAnyTemplateArgumentLoc` and `hasAnyTemplateArgument` are not interchangeable.
- `hasDeclaration` on types may match sugared declarations unless desugaring matchers are used.
- `forEachDescendant` can generate many matches and the comments warn about combinatorial blow-up.
- The visible chunk includes unreachable-looking code after a `return false;` in `hasAnyTemplateArgumentLoc`; likely harmless but notable in this partial view.
- The chunk ends mid-expression in `hasArraySize`, so the final matcher implementation cannot be assessed from this prompt.

**Study notes:**  
Read this file as the user-facing DSL layer over Clang AST APIs. Most matchers are thin adapters: inspect one property on a node, run an inner matcher, and propagate bindings through `BoundNodesTreeBuilder`.

Important concepts to track:
- “Node kind” matchers narrow from base AST classes to concrete AST classes.
- “Property” matchers inspect fields or derived semantic properties.
- “Traversal” matchers walk child, descendant, parent, or ancestor relationships.
- “Polymorphic” matchers intentionally support multiple AST node types with shared semantics.
- Binding behavior is central: matchers that iterate, such as `forEach*`, may produce multiple result sets, while `has*` generally stops at the first match.

### Chunk 2: `chunk-8b79e36612ce-00002-of-00002`

## `sources/llvm-project/clang/include/clang/ASTMatchers/ASTMatchers.h`

This chunk defines late-file Clang AST matcher APIs for C++ declarations/expressions and OpenMP AST nodes. It is part of the public matcher DSL used by LibASTMatchers, clang-query, clang-tidy checks, and other tools that inspect Clang ASTs declaratively.

Purpose:
- Adds matchers for C++ declaration properties: `hasDefinition`, `isScoped`, `hasTrailingReturn`.
- Adds `ignoringElidableConstructorCall(...)`, a portability matcher that hides AST shape differences around elidable copy construction between C++14-and-earlier and C++17+.
- Declares and defines OpenMP-related matchers for executable directives and clauses.

Important symbols:
- `AST_MATCHER(CXXRecordDecl, hasDefinition)`: true when a class/struct/union declaration has a definition.
- `AST_MATCHER(EnumDecl, isScoped)`: true for scoped enums such as `enum class`.
- `AST_MATCHER(FunctionDecl, hasTrailingReturn)`: checks `FunctionProtoType::hasTrailingReturn()`.
- `AST_MATCHER_P(Expr, ignoringElidableConstructorCall, internal::Matcher<Expr>, InnerMatcher)`: unwraps selected `ExprWithCleanups`, `CXXConstructExpr`, and `MaterializeTemporaryExpr` nodes when the constructor call is elidable.
- `ompExecutableDirective`: dyn-cast matcher from `Stmt` to `OMPExecutableDirective`.
- `isStandaloneDirective`: checks `OMPExecutableDirective::isStandaloneDirective()`.
- `hasStructuredBlock(...)`: matches `Node.getStructuredBlock()` for non-standalone directives.
- `hasAnyClause(...)`: scans `Node.clauses()` for a matching `OMPClause`.
- `ompTargetUpdateDirective`, `ompSplitDirective`: OpenMP directive dyn-cast matchers.
- `ompCountsClause`, `ompDefaultClause`, `ompFromClause`, `ompToClause`: OpenMP clause dyn-cast matchers.
- `isNoneKind`, `isSharedKind`, `isPrivateKind`, `isFirstPrivateKind`: classify `OMPDefaultClause` via `Node.getDefaultKind()`.
- `isAllowedToContainClauseKind(OpenMPClauseKind)`: checks directive/clause validity using `llvm::omp::isAllowedClauseForDirective(...)` and the AST context OpenMP language option.

Dependencies:
- Clang AST node types: `CXXRecordDecl`, `EnumDecl`, `FunctionDecl`, `Expr`, `ExprWithCleanups`, `CXXConstructExpr`, `MaterializeTemporaryExpr`, `Stmt`, `OMPExecutableDirective`, OpenMP directive/clause subclasses.
- Clang matcher internals: `AST_MATCHER`, `AST_MATCHER_P`, `internal::Matcher`, `internal::VariadicDynCastAllOfMatcher`, `matchesFirstInPointerRange`.
- LLVM OpenMP enums/helpers: `llvm::omp::OMP_DEFAULT_*`, `llvm::omp::isAllowedClauseForDirective`.
- `Finder->getASTContext().getLangOpts().OpenMP` is used to make OpenMP clause legality version-sensitive.

Integration role:
- These matchers extend the public AST matcher vocabulary exposed by this header.
- The OpenMP matchers allow tools to inspect pragma directives and clauses without manually downcasting AST nodes.
- `ignoringElidableConstructorCall` provides cross-language-version matcher stability, especially for checks that need to match the semantic initializer expression instead of C++ standard-specific AST bookkeeping.

Risks:
- `ignoringElidableConstructorCall` only unwraps a specific outer `ExprWithCleanups` shape and explicitly notes incomplete coverage for all cleanup placements.
- `hasStructuredBlock` dereferences `Node.getStructuredBlock()` after only checking `isStandaloneDirective()`, so its correctness depends on non-standalone directives always having a structured block.
- `hasAnyClause` returns only whether any clause matches; it does not bind or expose all matching clauses unless the matcher infrastructure handles binding internally.
- OpenMP clause-kind behavior is dependent on the configured OpenMP language version in `LangOpts`.

Study notes:
- `AST_MATCHER` defines boolean predicates over one node type; `AST_MATCHER_P` adds a parameter, commonly another matcher.
- `VariadicDynCastAllOfMatcher<Base, Derived>` is the standard pattern for public matchers that both downcast and apply nested constraints.
- The examples in comments are part of the API documentation and show intended clang-query-style usage.
- This chunk ends the `clang::ast_matchers` namespace and the include guard, so it is the tail of the header.
