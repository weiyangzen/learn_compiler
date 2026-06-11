# Research: sources/llvm-project/clang/test/Analysis/ctu/Inputs/import.c

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/ctu/Inputs/import.c`
Imported C TU used to exercise CTU with an internal implicit type (`__NSConstantString`) inside a reachable function. `foobar` and `testStaticImplicit` are the exported entry points; the integration risk is AST import robustness for implicit/system-defined constructs.
