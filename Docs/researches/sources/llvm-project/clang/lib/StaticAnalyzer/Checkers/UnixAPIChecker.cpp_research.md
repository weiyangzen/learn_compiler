# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/UnixAPIChecker.cpp

Source group: `group-004998-b6f4d288c8c0`
Grouped report: `Docs/researches/groups/group-004998-b6f4d288c8c0_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/UnixAPIChecker.cpp`
- Purpose: two Unix API checkers: misuse checking for selected APIs (`open`, `openat`, `getdelim`/`getline`, `pthread_once`) and portability checking for zero-byte allocations (`malloc`, `calloc`, `realloc`, `alloca`, `valloc`, etc.).
- Important symbols/configuration: `OpenVariant`, fallback macro expansion for `O_CREAT`, `UnixAPIMisuseChecker`, `UnixAPIPortabilityChecker`, bug types per API family, `EnsurePtrNotNull`, `EnsureGetdelimBufferAndSizeCorrect`, `BasicAllocationCheck`.
- Dependencies: target info + preprocessor macro expansion, dynamic extent queries, pointer/null constraints, function-name matching outside namespaces.
- Integration role: `PreCall` handles API contract checks; `PreStmt<CallExpr>` handles allocation-size portability warnings. Registration instantiates misuse checker with AST/preprocessor context.
- Risks: function recognition is name-based and ignores namespace-qualified lookalikes only at the namespace level. `O_CREAT` checking depends on macro extraction/fallbacks. `getdelim` buffer-size reasoning only works when relevant pointee/dynamic extent info is available.
- Study notes: the file is really two independent checkers sharing the same translation unit.
