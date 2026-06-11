# Research: sources/llvm-project/clang/test/CodeGenCXX/deferred-global-init.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/deferred-global-init.cpp`
Purpose: tests deferred dynamic initialization of a local-linkage global initialized from an external symbol. Important symbols are `foo`, static `a`, `bar()`, `__cxx_global_var_init`, and `_GLOBAL__sub_I...`; checks confirm `a` starts as `null` and is filled in global init code. Integration role: global-init scheduling smoke test.
