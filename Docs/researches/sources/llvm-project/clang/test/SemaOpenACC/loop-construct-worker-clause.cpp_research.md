# Research: sources/llvm-project/clang/test/SemaOpenACC/loop-construct-worker-clause.cpp

Source group: `group-006090-fd24929bb608`
Grouped report: `Docs/researches/groups/group-006090-fd24929bb608_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/loop-construct-worker-clause.cpp`
Policy test for worker-clause legality. It establishes that `num` arguments are disallowed on orphaned, `parallel`, and `serial` loops, but allowed on `kernels` loops unless the enclosing `kernels` already has `num_workers(...)`; expressions must be integer-typed or convertible. It also checks nesting prohibitions for `worker` and `gang` loops inside an existing worker region, while showing `vector` remains legal and an intervening `parallel` construct resets the restriction scope. Study this with the vector/gang counterparts because the nesting rules are parallel but not identical.
