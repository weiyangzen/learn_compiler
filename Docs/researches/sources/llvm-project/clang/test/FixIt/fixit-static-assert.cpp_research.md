# Research: sources/llvm-project/clang/test/FixIt/fixit-static-assert.cpp

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/FixIt/fixit-static-assert.cpp`
Purpose: tests C++14-to-C++17 static-assert message fix-its. Symbols/config: string-literal and no-message forms, raw strings, intentionally unsupported transformation comments. Deps/integration: semantic extension warning + fixit recompile. Risks/study: distinguishes safe syntactic rewrites from semantically trickier reordered expressions.
