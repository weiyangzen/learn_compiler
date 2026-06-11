# Research: sources/llvm-project/clang/test/Analysis/copypaste/clone-begin-end-different-file.cpp

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/copypaste/clone-begin-end-different-file.cpp`
Regression for clone detection when a matched range crosses file boundaries via `#include` and macros. Functions `f_end`, `f_begin`, `f1m`, and `f2m` pair with the `.inc` fragments to ensure diagnostic source ranges are robust and do not crash when start/end locations live in different files.
