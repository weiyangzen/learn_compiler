# Research: sources/llvm-project/clang/test/Analysis/copypaste/catch.cpp

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/copypaste/catch.cpp`
Verifies that catch clause type/spelling differences prevent clone matches. `catch(int)`, `catch(...)`, and `catch(long)` should be treated as semantically distinct by the clone checker.
