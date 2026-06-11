# Research: sources/llvm-project/clang/test/Index/complete-functor-call.cpp

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/complete-functor-call.cpp`
Purpose: overload-completion test for `operator()` on a templated functor, including templated returns and nested calls like `(*S<void *>()(S<int>()))(...)`. Risk: it stresses overload selection display in call syntax rather than member syntax, including current-parameter placement and variadic-like template cases.
