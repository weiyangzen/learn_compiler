# Research: sources/llvm-project/clang/test/SemaOpenACC/loop-construct-gang-clause.cpp

Source group: `group-006090-fd24929bb608`
Grouped report: `Docs/researches/groups/group-006090-fd24929bb608_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/loop-construct-gang-clause.cpp`
Semantic diagnostics suite for `gang` clause legality under orphaned loops and loops associated with `parallel`, `serial`, and `kernels`, executed with `-verify`. Key rules encoded here: `num` is forbidden on orphan/`parallel`/`serial` loops, `dim` must be a constant expression in `{1,2,3}`, `static` must be integer-typed or `*`, only one `static` and one `dim` argument are allowed, and `kernels num_gangs(...)` conflicts with loop-level `gang(num:...)`; nested `gang` loops inside a `kernels` gang region are also constrained unless separated by an intervening compute construct. Templates mirror the non-template cases to ensure diagnostics survive instantiation, so this file is a policy matrix for clause validation with main risk around duplicated checks diverging across compute-construct kinds.
