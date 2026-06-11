# Research: sources/llvm-project/clang/test/Index/index-suppress-refs.cpp

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/index-suppress-refs.cpp`
Reference-suppression test in C++. It includes base classes `B1`/`B2`, defines `Sub : B1, B2`, and runs with `CINDEXTEST_SUPPRESSREFS=1`; checks require the class declaration but no base-class reference events. Integration is indexer configurability through env vars.
