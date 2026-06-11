# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/aix-tls-model.cpp

Source group: `group-005169-5f6076d474d1`
Grouped report: `Docs/researches/groups/group-005169-5f6076d474d1_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/aix-tls-model.cpp`
Purpose: verifies IR TLS model selection on AIX; important symbols are globals `z1/z2`, thread-local `x`, local static TLS `y` inside `f()`, and command-line variants `-ftls-model=global-dynamic/local-dynamic/initial-exec/local-exec`; integration role is mapping frontend TLS-model options onto `thread_local(...)` IR qualifiers for both external and internal TLS; risk/study note: only global-variable annotations are checked, not emitted access sequences.
