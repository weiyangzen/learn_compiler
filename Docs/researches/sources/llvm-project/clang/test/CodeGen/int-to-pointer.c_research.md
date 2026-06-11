# Research: sources/llvm-project/clang/test/CodeGen/int-to-pointer.c

Source group: `group-005768-7765d6e6a3cd`
Grouped report: `Docs/researches/groups/group-005768-7765d6e6a3cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/int-to-pointer.c`
Purpose: minimal smoke test that integer-to-pointer cast CodeGen succeeds. `test` returns `(void *)i` on an `int`. Dependency is only `-emit-llvm`. Integration role: basic cast lowering sanity check. Risk/study note: no assertions are present; this mostly guards against crashes.
