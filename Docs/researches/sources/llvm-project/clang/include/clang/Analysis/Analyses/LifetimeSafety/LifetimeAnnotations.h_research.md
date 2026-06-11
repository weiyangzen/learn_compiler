# Research: sources/llvm-project/clang/include/clang/Analysis/Analyses/LifetimeSafety/LifetimeAnnotations.h

Source group: `group-004777-cfc9cd97ed61`
Grouped report: `Docs/researches/groups/group-004777-cfc9cd97ed61_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/LifetimeSafety/LifetimeAnnotations.h`
- Purpose: helper predicates for explicit and inferred lifetime annotations, especially for STL/GSL-like pointer semantics.
- Important symbols:
  - Namespace-scoped helpers such as `isInStlNamespace`, `isPointerLikeType`, `isGslPointerType`, `isGslOwnerType`.
  - Redeclaration-aware attribute lookup: `getDeclWithMergedLifetimeBoundAttrs` overloads, `getDirectImplicitObjectLifetimeBoundAttr`, `getImplicitObjectParamLifetimeBoundAttr`.
  - Policy predicates: `isNormalAssignmentOperator`, `isAssignmentOperatorLifetimeBound`, `implicitObjectParamIsLifetimeBound`, `shouldTrackImplicitObjectArg`, `shouldTrackFirstArgument`, `shouldTrackSecondArgument`, `isUniquePtrRelease`, `isInvalidationMethod`, `destructsFirstArg`, `isStdCallableWrapperType`.
- Dependencies: `Attr.h`, `DeclCXX.h`.
- Integration role: central policy layer shared by fact generation and lifetime-safety inference, especially for standard-library behavior that is not represented directly in core AST types.
- Risks / subtle points:
  - Some helpers encode library-specific conventions rather than purely attribute-driven behavior, so they are a likely source of portability/version-sensitivity.
  - Redeclaration-merging helpers show that annotation visibility across declarations is important; using the wrong declaration would miss attributes.
- Study notes: this is effectively the rules table for what the lifetime analysis considers borrow-propagating, invalidating, or lifetimebound.
