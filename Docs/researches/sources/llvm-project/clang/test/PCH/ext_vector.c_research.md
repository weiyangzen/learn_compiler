# Research: sources/llvm-project/clang/test/PCH/ext_vector.c

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/ext_vector.c`
Purpose: consumer for ext-vector PCH fixture, checking swizzle result typing. Important symbol is `return f4.xy;` expecting `float2` type error. Dependencies/integration: ext-vector type serialization. Risk/study note: mirrors chained variant without the chain complexity.
