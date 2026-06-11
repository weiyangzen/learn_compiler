# Research: sources/llvm-project/clang/tools/libclang/CursorVisitor.h

Source group: `group-006102-cbdfef6f0c7f`
Grouped report: `Docs/researches/groups/group-006102-cbdfef6f0c7f_research.md`

## `sources/llvm-project/clang/tools/libclang/CursorVisitor.h`
- Purpose: declares libclang’s AST cursor traversal engine, including declaration/type visitors and an explicit worklist for statement recursion.
- Important symbols/config: `VisitorJob` encodes deferred traversal work kinds; `CursorVisitor` stores TU, ASTUnit, parent/statement-parent cursors, client visitor callbacks, region-of-interest filtering, preprocessor visitation policy, and cached worklists; many `Visit*` overloads cover Clang declaration, type-location, template, and concepts nodes.
- Dependencies/integration/risk: depends on `CXCursor`, `CXTranslationUnit`, `Index_Internal.h`, AST visitors, and optional concepts support; this is the core of `clang_visitChildren`-style APIs. Risks are traversal completeness, parent-state correctness via `SetParentRAII`, and complexity around ROI filtering and mixed AST/preprocessor visitation.
