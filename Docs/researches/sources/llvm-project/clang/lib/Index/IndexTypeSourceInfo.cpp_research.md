# Research: sources/llvm-project/clang/lib/Index/IndexTypeSourceInfo.cpp

Source group: `group-004944-d5deee9bf92f`
Grouped report: `Docs/researches/groups/group-004944-d5deee9bf92f_research.md`

## `sources/llvm-project/clang/lib/Index/IndexTypeSourceInfo.cpp`
- Purpose: walks `TypeLoc` / `TypeSourceInfo` syntax and emits symbol references and relations for types appearing in declarations, base lists, qualifiers, template arguments, Objective-C protocols, and dependent names.
- Important symbols/configuration: `TypeIndexer` is a `RecursiveASTVisitor` with custom visitors for `TypedefTypeLoc`, `TagTypeLoc`, `TemplateSpecializationTypeLoc`, `DeducedTemplateSpecializationTypeLoc`, `DependentNameTypeLoc`, `ObjC*TypeLoc`, and nested-name specifiers. `Relations` is mutated to attach `RelationBaseOf` or `RelationIBTypeOf`, and cleared for template arguments so parent relations do not leak into argument references.
- Dependencies: `IndexingContext`, `RecursiveASTVisitor`, `HeuristicResolver`, Clang `TypeLoc` hierarchy, and LLVM `scope_exit`.
- Integration role: this is the type-side companion to declaration indexing; `IndexingContext` calls it when indexing bases, fields, parameters, and other type-bearing syntax.
- Risks/study notes: dependent-name resolution is heuristic and only emits when exactly one symbol resolves, so templates may under-index by design. `TraverseStmt` delegates bodies to `IndexCtx.indexBody`, and default-argument visitation is specially suppressed to avoid double visits, which is noted as incomplete for some free-function definitions.
