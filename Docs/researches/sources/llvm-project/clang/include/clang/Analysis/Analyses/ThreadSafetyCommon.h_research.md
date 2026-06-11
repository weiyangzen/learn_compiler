# Research: sources/llvm-project/clang/include/clang/Analysis/Analyses/ThreadSafetyCommon.h

Source group: `group-004778-9df78a290a8f`
Grouped report: `Docs/researches/groups/group-004778-9df78a290a8f_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/Analyses/ThreadSafetyCommon.h`
- Purpose: shared infrastructure for thread-safety analysis, especially CFG walking, capability-expression handling, and lowering Clang AST/CFG into TIL/SSA form.
- Important symbols: `sx::*` wraps `til::SExpr` equality/matching/stringification; `CFGVisitor`/`CFGWalker` define a templated CFG traversal protocol with explicit back-edge handling; `CapabilityExpr` packs a TIL expression plus negative/reentrant flags; `SExprBuilder` translates AST nodes, substitutes call contexts, and constructs a `til::SCFG` with SSA maps and phi handling.
- Dependencies/integration: depends on `PostOrderCFGView`, `CFG`, `AnalysisDeclContext`, and the full TIL/traversal/util stack; `CFGWalker::init` obtains CFG and analysis views from `AnalysisDeclContext`.
- Risks/study notes: this file is marked “UNDER CONSTRUCTION”; it relies on arena allocation and many raw pointers; `CapabilityExprMode` is a documented accuracy hack; recursive local-variable lookup is guarded manually by `VarsBeingTranslated`, which is a hotspot for subtle translation bugs.
