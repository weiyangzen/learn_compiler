# Research: sources/llvm-project/clang/include/clang/Basic/CapturedStmt.h

Source group: `group-004787-1c488073c011`
Grouped report: `Docs/researches/groups/group-004787-1c488073c011_research.md`

## `sources/llvm-project/clang/include/clang/Basic/CapturedStmt.h`
Defines `CapturedRegionKind`, the small enum classifying captured statement regions: default, Objective-C `@finally`, and OpenMP. It is a minimal semantic tag used by AST/Sema/CodeGen code handling outlined or captured regions. There are no dependencies beyond namespace placement. Risk is mostly ABI/API churn if additional region kinds are added without auditing switches elsewhere.
