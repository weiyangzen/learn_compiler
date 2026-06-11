# Research: sources/llvm-project/clang/test/CodeGen/windows-seh-arg-capture-crash.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGen/windows-seh-arg-capture-crash.cpp`
Crash/regression test for capturing by-value function arguments into SEH filter helpers using `llvm.localescape/localrecover`, with two ABI shapes (`span_a` coerced in-register, `span_b` indirect). Integration role is frame recovery for filter expressions; the study point is how parameter ABI decides whether the filter reconstructs a value or loads a spilled pointer.
