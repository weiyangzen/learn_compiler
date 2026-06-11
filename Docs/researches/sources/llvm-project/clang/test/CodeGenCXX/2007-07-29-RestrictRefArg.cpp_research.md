# Research: sources/llvm-project/clang/test/CodeGenCXX/2007-07-29-RestrictRefArg.cpp

Source group: `group-005777-dde1bc09357f`
Grouped report: `Docs/researches/groups/group-005777-dde1bc09357f_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/2007-07-29-RestrictRefArg.cpp`
Reference-version of the prior test, ensuring `__restrict` on a reference also yields `noalias`. Useful study note: Clang models restricted references similarly to restricted pointers in IR.
