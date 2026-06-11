# Research: sources/llvm-project/clang/test/Analysis/ctu/Inputs/test-import-failure-import.cpp

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/ctu/Inputs/test-import-failure-import.cpp`
Stress TU for CTU import failure paths involving complicated `std`-like templates and inline namespaces. It defines `getline`, `basic_string::_M_assign`, and a small command-line object graph so the importer hits a historically problematic AST shape.
