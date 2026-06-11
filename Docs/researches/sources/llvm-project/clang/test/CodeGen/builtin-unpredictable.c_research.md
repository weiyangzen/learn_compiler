# Research: sources/llvm-project/clang/test/CodeGen/builtin-unpredictable.c

Source group: `group-005755-5755130cbe7c`
Grouped report: `Docs/researches/groups/group-005755-5755130cbe7c_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtin-unpredictable.c`
Optimization-sensitive test for `__builtin_unpredictable` in branches and switches. At `-O1` the builtin must disappear and reappear only as `!unpredictable` metadata, while at `-O0` no metadata should be emitted; the study point is that this builtin is advisory metadata, not a runtime operation.
