# Research: sources/llvm-project/clang/include/clang/AST/ASTConcept.h

Source group: `group-004762-91e7f7fbcf50`
Grouped report: `Docs/researches/groups/group-004762-91e7f7fbcf50_research.md`

## `sources/llvm-project/clang/include/clang/AST/ASTConcept.h`
- Purpose: AST-side data structures for C++ concepts, concept references, type constraints, and stored constraint satisfaction results.
- Important symbols: `ConstraintSubstitutionDiagnostic`, `UnsatisfiedConstraintRecord`, `ConstraintSatisfaction`, `ASTConstraintSatisfaction`, `ConceptReference`, `TypeConstraint`.
- Dependencies: declaration names, nested name specifiers, template arguments, source locations, LLVM `FoldingSet`, `PointerUnion`, `SmallVector`, and `TrailingObjects`.
- Integration role: represents concept syntax as written (`ConceptReference`), semantic satisfaction/diagnostic details (`ConstraintSatisfaction`), and AST-storable compact copies (`ASTConstraintSatisfaction`).
- Visible risks:
  - `UnsatisfiedConstraintRecord` is a tagged union over pointers to disparate node/diagnostic types, so consumers must branch carefully.
  - `ConstraintSatisfaction` is not AST-stable by comment; only `ASTConstraintSatisfaction` is safe to persist in AST nodes.
- Study notes: `TypeConstraint` is mostly a thin wrapper around `ConceptReference` plus the synthesized “immediately-declared constraint”; many callers should prefer operating on `ConceptReference` directly.
