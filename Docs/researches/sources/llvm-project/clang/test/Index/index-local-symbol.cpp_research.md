# Research: sources/llvm-project/clang/test/Index/index-local-symbol.cpp

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/index-local-symbol.cpp`
Local-symbol indexing toggle test. `ff` contains a local `struct Foo {}`, and the run sets `CINDEXTEST_INDEXLOCALSYMBOLS=1` so the local type must be emitted. Integration is environment-controlled inclusion of local declarations.
