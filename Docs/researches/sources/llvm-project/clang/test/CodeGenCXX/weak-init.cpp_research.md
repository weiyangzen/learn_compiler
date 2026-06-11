# Research: sources/llvm-project/clang/test/CodeGenCXX/weak-init.cpp

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/weak-init.cpp`
Purpose: verify initialization of globals from strong vs weak `const int` definitions, including under the new constant interpreter. Important symbols are weak `W`, strong `S`, and globals `C1`/`C2`. Dependencies are constant evaluation and global initializer emission. Study note: `C1` folds, but `C2` must load from `W`, showing weak definitions are not treated as compile-time constants for initialization.
