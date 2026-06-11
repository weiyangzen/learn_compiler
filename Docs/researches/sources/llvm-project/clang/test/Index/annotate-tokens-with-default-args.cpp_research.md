# Research: sources/llvm-project/clang/test/Index/annotate-tokens-with-default-args.cpp

Source group: `group-005828-5f9dc09c79ab`
Grouped report: `Docs/researches/groups/group-005828-5f9dc09c79ab_research.md`

## `sources/llvm-project/clang/test/Index/annotate-tokens-with-default-args.cpp`
Definition-side token annotation test for `Foo::m(Foo *f)` when the declaration in the header has a default argument. It checks that the out-of-line definition annotates types/parameters normally without default-arg confusion.
