# Research: sources/llvm-project/clang/test/OpenMP/crash-skipped-bodies-template-inst.cpp

Source group: `group-005846-0c612ad62ca0`
Grouped report: `Docs/researches/groups/group-005846-0c612ad62ca0_research.md`

## `sources/llvm-project/clang/test/OpenMP/crash-skipped-bodies-template-inst.cpp`
Purpose: code-completion/crash regression for skipped function bodies inside template instantiation with OpenMP inside the skipped body. Important symbols are `make_func<T>()`, nested `impl::func()`, the assignment-in-condition warning sites, and the code-completion marker inside a lambda in `foo()`. Dependencies are Clang code completion, delayed template parsing/instantiation behavior, and OpenMP directive parsing in skipped bodies. Integration role: ensures completion on `m` suggests `make_func` and that diagnostics are emitted only for the non-skipped body, not the skipped nested `impl::func`. Study note: this is primarily a frontend stability test; OpenMP is present to reproduce the skipped-body path.
