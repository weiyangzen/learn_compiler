# Research: sources/llvm-project/clang/test/Index/annotate-tokens-with-default-args.h

Source group: `group-005828-5f9dc09c79ab`
Grouped report: `Docs/researches/groups/group-005828-5f9dc09c79ab_research.md`

## `sources/llvm-project/clang/test/Index/annotate-tokens-with-default-args.h`
Header declaring `struct Foo { void m(Foo *f = 0); }`, supplying the default argument used by the companion annotation test. Study note: default args live only on the declaration, not the definition.
