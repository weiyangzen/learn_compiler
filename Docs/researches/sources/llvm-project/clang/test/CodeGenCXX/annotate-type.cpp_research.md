# Research: sources/llvm-project/clang/test/CodeGenCXX/annotate-type.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/annotate-type.cpp`
- Purpose: Confirms `[[clang::annotate_type]]` affects type annotations but not symbol mangling.
- Key points: both function `f` and template instantiation `g(S<int*>)` must mangle as if the annotations were absent. Study note: this is a pure name-stability test.
