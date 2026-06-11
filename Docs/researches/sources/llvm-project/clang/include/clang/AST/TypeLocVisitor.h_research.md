# Research: sources/llvm-project/clang/include/clang/AST/TypeLocVisitor.h

Source group: `group-004776-e6b49aed1020`
Grouped report: `Docs/researches/groups/group-004776-e6b49aed1020_research.md`

## `sources/llvm-project/clang/include/clang/AST/TypeLocVisitor.h`
Purpose: CRTP visitor for `TypeLoc` subclasses.

Important symbols/configuration:
- `TypeLocVisitor<ImplClass, RetTy>` exposes `Visit(TypeLoc)` and `Visit(UnqualTypeLoc)`.
- Dispatch is generated from `TypeLocNodes.def`; per-node fallback methods call the parent visitor method, ultimately bottoming out at `VisitTypeLoc`.

Dependencies/integration:
- Depends on `TypeLoc.h` and `llvm_unreachable`.
- Used by clients that need source-spelling-aware traversal rather than pure `Type` traversal.

Risks:
- `Visit(UnqualTypeLoc)` must never see `QualifiedTypeLoc`; callers need to respect that separation.
- Switch coverage depends entirely on `TypeLocNodes.def` staying current.

Study notes:
- This is parallel to `TypeVisitor.h` but dispatches on source-info wrappers, not semantic type nodes.
