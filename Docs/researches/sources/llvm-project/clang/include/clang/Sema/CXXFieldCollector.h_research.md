# Research: sources/llvm-project/clang/include/clang/Sema/CXXFieldCollector.h

Source group: `group-004808-4349ccab312c`
Grouped report: `Docs/researches/groups/group-004808-4349ccab312c_research.md`

## `sources/llvm-project/clang/include/clang/Sema/CXXFieldCollector.h`
- Purpose: tracks field declarations during nested C++ class parsing.
- Important symbols: `CXXFieldCollector`, `Fields`, `FieldCount`, `StartClass`, `Add`, `getCurNumFields`, `getCurFields`, `FinishClass`.
- Dependencies/integration/risk: simple stack discipline mirrors nested class entry/exit; misuse of `StartClass`/`FinishClass` pairing would corrupt parent/child field views.
