# Research: sources/llvm-project/clang/test/CodeGenCXX/2005-02-19-BitfieldStructCrash.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/2005-02-19-BitfieldStructCrash.cpp`
Crash regression for a class containing a bitfield followed by a non-trivial member (`QChar`). The global `Command X` and `bar()` exercise initialization and field access.
