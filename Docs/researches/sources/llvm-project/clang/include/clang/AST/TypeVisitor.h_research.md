# Research: sources/llvm-project/clang/include/clang/AST/TypeVisitor.h

Source group: `group-004776-e6b49aed1020`
Grouped report: `Docs/researches/groups/group-004776-e6b49aed1020_research.md`

## `sources/llvm-project/clang/include/clang/AST/TypeVisitor.h`
Purpose: CRTP visitor for semantic `Type` subclasses.

Important symbols/configuration:
- `TypeVisitor<ImplClass, RetTy>::Visit(const Type *)` switches on `Type::TypeClass`.
- Generated per-type methods fall back to the parent class handler via `TypeNodes.inc`, ending at `VisitType(const Type*)`.

Dependencies/integration:
- Depends only on `Type.h`.
- Core utility for AST analyses that care about semantic type hierarchy, without source-location detail.

Risks:
- Requires non-null, valid `Type*`; unmatched enum cases end in `llvm_unreachable`.
- Like `TypeLocVisitor`, coverage depends on keeping `TypeNodes.inc` synchronized with the hierarchy.

Study notes:
- Compare with `TypeLocVisitor.h`: same dispatch pattern, different abstraction layer.
