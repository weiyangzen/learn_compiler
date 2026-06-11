# Research: sources/llvm-project/clang/test/Sema/builtins-x86.cpp

Source group: `group-006051-906907c1e9a5`
Grouped report: `Docs/researches/groups/group-006051-906907c1e9a5_research.md`

## `sources/llvm-project/clang/test/Sema/builtins-x86.cpp`
Purpose: C++ template-instantiation regression test ensuring dead branches with invalid immediates do not eagerly diagnose when a template computes the valid value. The single `test<Imm>` template wraps `__builtin_ia32_pshuflw` in a compile-time branch and explicitly instantiates `Imm` from 0 to 7. Integration role: protects constant-evaluation and deferred-diagnostic behavior in templated builtin calls. Study note: there is no negative expectation here; the absence of diagnostics is the regression target.
