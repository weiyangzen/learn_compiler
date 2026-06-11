# Research: sources/llvm-project/clang/test/SemaCXX/type-dependent-exprs.cpp

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/type-dependent-exprs.cpp`
Purpose: checks that various expressions remain type-dependent within templates and that ordinary nondependent errors still diagnose. Important symbols: template `f(T x)` with arithmetic/casts/calls on `x`, undeclared `h(x)` as a dependent call, and `rdar8520617<N>()` infinite-loop regression. Dependencies/integration: template instantiation behavior and dependent-name lookup only. Risks/study notes: the comment on `h(x)` is the key point: unqualified calls with dependent arguments can defer lookup/erroring.
