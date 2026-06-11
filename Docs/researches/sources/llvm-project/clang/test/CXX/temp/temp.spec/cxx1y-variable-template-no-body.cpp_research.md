# Research: sources/llvm-project/clang/test/CXX/temp/temp.spec/cxx1y-variable-template-no-body.cpp

Source group: `group-005099-ac3769052d48`
Grouped report: `Docs/researches/groups/group-005099-ac3769052d48_research.md`

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/cxx1y-variable-template-no-body.cpp`
Purpose: syntax and recovery for explicit instantiation / specialization declarations of variable templates. `pi`, `pi0`, and `pi1` check too-few template arguments, mistaking a normal variable definition for an instantiation, and explicit-instantiation declarations that really look like explicit specializations; study note: the file is explicitly about diagnostic recovery, not template semantics.
