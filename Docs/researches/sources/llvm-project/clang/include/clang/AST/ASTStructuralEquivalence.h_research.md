# Research: sources/llvm-project/clang/include/clang/AST/ASTStructuralEquivalence.h

Source group: `group-004763-300ff5a1ead8`
Grouped report: `Docs/researches/groups/group-004763-300ff5a1ead8_research.md`

## `sources/llvm-project/clang/include/clang/AST/ASTStructuralEquivalence.h`
Purpose: declares `StructuralEquivalenceContext`, the engine for checking type/decl/stmt structural equivalence across AST contexts. Important symbols are the queued decl-pair worklist (`DeclsToCheck`), visited-pair set, shared `NonEquivalentDecls`, policy flags (`EqKind`, `StrictTypeSpelling`, `ErrorOnTagTypeMismatch`, `IgnoreTemplateParmDepth`), and `AttrScopedAttrEquivalenceContext`. Integration role: `ASTImporter` relies on this to decide whether two declarations/types can be merged safely. Risks/study notes: the header explicitly warns that implementation helpers must not recursively call the public `IsEquivalent` overloads because they mutate shared worklist state; that warning is a core invariant, not documentation fluff.
