# Research: sources/llvm-project/clang/test/PCH/working-directory.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/working-directory.cpp`
Purpose: checks that paths recorded in diagnostics and template instantiations still resolve correctly when the PCH was built with `-working-directory`. The use phase instantiates `A<char>` from `working-directory.h` and expects any warning machinery to locate the original header path correctly. Risk is stored relative-path context becoming invalid after deserialization.
