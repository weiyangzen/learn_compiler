# Research: sources/llvm-project/clang/include/clang/AST/TemplateArgumentVisitor.h

Source group: `group-004775-11775e36ed06`
Grouped report: `Docs/researches/groups/group-004775-11775e36ed06_research.md`

## `sources/llvm-project/clang/include/clang/AST/TemplateArgumentVisitor.h`
Purpose: lightweight CRTP visitor for `TemplateArgument` by `ArgKind`.

Important symbols/configuration:
- `templateargumentvisitor::Base<Ref, ImplClass, RetTy, ParamTys...>` provides `Visit(REF(TemplateArgument) TA, ...)`.
- Dispatch covers all current `TemplateArgument::ArgKind` values: `Null`, `Type`, `Declaration`, `NullPtr`, `Integral`, `StructuralValue`, `Template`, `TemplateExpansion`, `Expression`, `Pack`.
- Default `VisitXTemplateArgument` methods fall back to `VisitTemplateArgument`.

Dependencies:
- Only includes `TemplateBase.h`; it relies on `TemplateArgument::getKind()` and LLVM `llvm_unreachable`.

Integration role:
- Shared utility for AST utilities that need kind-based handling without hand-written switches.
- `ConstTemplateArgumentVisitor` is used by dumpers like `TextNodeDumper`.

Risks:
- Exhaustiveness is manual; adding a new `ArgKind` requires updating this switch or it becomes a hard failure.
- It visits the `TemplateArgument` object only; location/source-form handling is separate (`TemplateArgumentLoc`).

Study notes:
- This mirrors `StmtVisitor` but is much simpler: no hierarchy fallback beyond the single `VisitTemplateArgument` base case.
- Useful for understanding how dumpers or serializers keep template-argument handling centralized.
