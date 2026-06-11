# Research: sources/llvm-project/clang/include/clang/ASTMatchers/ASTMatchersInternal.h

Source group: `group-004777-cfc9cd97ed61`
Grouped report: `Docs/researches/groups/group-004777-cfc9cd97ed61_research.md`

## `sources/llvm-project/clang/include/clang/ASTMatchers/ASTMatchersInternal.h`
- Purpose: core internal substrate for Clang AST matchers. It defines matcher type erasure (`DynTypedMatcher`), typed wrappers (`Matcher<T>`, `BindableMatcher<T>`), traversal hooks (`ASTMatchFinder`), binding storage (`BoundNodesMap`, `BoundNodesTreeBuilder`), and a large set of reusable matcher adapters/helpers.
- Important symbols:
  - Metaprogramming/type plumbing: `TypeList`, `TypeListContainsSuperOf`, `ExtractFunctionArgMeta`, `GetClade`, `new_from_tuple`.
  - Matcher runtime: `DynMatcherInterface`, `MatcherInterface<T>`, `SingleNodeMatcherInterface<T>`, `DynTypedMatcher`, `Matcher<T>`, `TrueMatcher`.
  - Traversal/composition: `makeAllOfComposite`, `Variadic(AllOf|DynCastAllOf)Matcher`, `VariadicOperatorMatcher`, `ArgumentAdaptingMatcherFunc`, `TraversalMatcher`, `TraversalWrapper`.
  - Binding/result transport: `BoundNodesMap`, `BoundNodesTreeBuilder`, `NotEqualsBoundNodePredicate`.
  - Concrete internal matchers/helpers: `HasNameMatcher`, `HasDeclarationMatcher`, `HasOverloadedOperatorNameMatcher`, `HasAnyOperatorNameMatcher`, `Has/ForEach/HasDescendant/HasParent/HasAncestor` matchers, `ValueEqualsMatcher`, `LocMatcher`, `TypeTraverseMatcher`, `TypeLocTraverseMatcher`.
- Dependencies: heavy dependence on Clang AST node APIs (`Decl`, `Stmt`, `Type`, `TypeLoc`, `NestedNameSpecifier`, Objective-C nodes, templates) plus LLVM support types (`ArrayRef`, `SmallVector`, `Regex`, `ManagedStatic`, intrusive refcounting). It also expects dynamic node support from `ASTTypeTraits`.
- Integration role: this is the internal contract used by public matcher definitions in `ASTMatchers.h` and by macro-generated matchers in `ASTMatchersMacros.h`. Dynamic parser/registry layers also rely on `DynTypedMatcher` and matcher conversion rules defined here.
- Risks / subtle points:
  - `DynTypedMatcher::getID()` uses `reinterpret_cast<uint64_t>(Implementation.get())`; identity depends on object address stability and documented assumptions about not allocating replacement implementations during matching.
  - Many conversions are intentionally permissive/contravariant; incorrect `ASTNodeKind` restrictions can produce matchers that compile but never match.
  - `BoundNodesMap::isComparable()` gates memoization/comparison on node memoization data; not all `DynTypedNode`s support that.
  - Operator-equivalence helpers map overloaded operators into builtin operator enums; correctness depends on arity and `DirectCallee` parameter count for pre/post inc/dec.
- Study notes: read this in layers: `MatcherInterface<T>` -> `DynTypedMatcher` -> `Matcher<T>` conversions -> traversal via `ASTMatchFinder` -> adapter/polymorphic helpers. The dense middle section is mostly matcher-construction machinery, not policy.
