# Research: sources/llvm-project/clang/lib/Sema/CheckExprLifetime.h

Source group: `group-004960-3304d3d994b2`
Grouped report: `Docs/researches/groups/group-004960-3304d3d994b2_research.md`

## `sources/llvm-project/clang/lib/Sema/CheckExprLifetime.h`
- Purpose: public Sema-local interface for the lifetime checker implemented in `CheckExprLifetime.cpp`.
- Important symbols:
  - `AssignedEntity`: models assignment targets with `Expr *LHS` and optional `CXXMethodDecl *AssignmentOperator`.
  - `CapturingEntity`: models lifetime capture targets; `Entity == nullptr` means global/unknown capture destination.
  - Entry points: `checkInitLifetime`, `checkAssignmentLifetime`, `checkCaptureByLifetime`, `checkExprLifetimeMustTailArg`.
- Dependencies and integration role:
  - Includes AST expressions plus `Initialization.h` and `Sema.h`, so callers can invoke these checks during semantic initialization / assignment handling.
  - Acts as the narrow contract between general Sema code and the large implementation in `CheckExprLifetime.cpp`.
- Risks / maintenance points:
  - The structs are small but semantically loaded; callers must populate them correctly or diagnostics will be misattributed.
  - Header comments say “statement-local lifetime analysis”, which is a useful scope constraint when extending behavior.
- Study notes:
  - This header is the quickest map of supported lifetime-check entry modes.
  - Use it to locate call sites elsewhere in Sema when tracing how dangling diagnostics are triggered.
