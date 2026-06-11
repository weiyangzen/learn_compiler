# Research: sources/llvm-project/clang/lib/AST/DeclOpenMP.cpp

Source group: `group-004829-80c9a0577506`
Grouped report: `Docs/researches/groups/group-004829-80c9a0577506_research.md`

## `sources/llvm-project/clang/lib/AST/DeclOpenMP.cpp`
- Purpose: implements AST declaration nodes for OpenMP declarative directives and a few OpenMP-specific decl forms.
- Important symbols: directive factories for `OMPThreadPrivateDecl`, `OMPGroupPrivateDecl`, `OMPAllocateDecl`, `OMPRequiresDecl`; `setVars` methods that populate preallocated trailing storage; `OMPDeclareReductionDecl` and `OMPDeclareMapperDecl` scope-chain accessors; `OMPCapturedExprDecl::getSourceRange`.
- Dependencies/configuration: relies on `OMPDeclarativeDirective::createDirective/createEmptyDirective` for storage layout, `Expr` arrays for var lists, `OMPClause` arrays for clauses, and `ExternalASTSource` for lazy `PrevDeclInScope` resolution.
- Integration role: these decls let pragmas like `threadprivate`, `allocate`, `requires`, `declare reduction`, and `declare mapper` live in the normal declaration AST and participate in serialization/printing.
- Risks: `setVars` assumes the trailing buffer was preallocated to the exact child count; several declarations are mostly storage wrappers, so invariants are enforced by callers and constructors rather than local logic.
- Study notes: the recurring pattern is “allocate trailing storage, then fill it”; `OMPDeclareReductionDecl` is the most stateful node here because it tracks combiner/initializer and previous in-scope declarations.
