# Research: sources/llvm-project/clang/test/CodeGenCXX/2012-03-16-StoreAlign.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/2012-03-16-StoreAlign.cpp`
Alignment-sensitive static local initialization test for a `Length` object with `float` storage. It verifies the guardless static `legalWidth` global is aligned and stored with `align 4`, so the integration role is constant-init storage alignment.
