# Research: sources/llvm-project/clang/test/CodeGenCXX/constructor-alias.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/constructor-alias.cpp`
Checks `-mconstructor-aliases` option precedence by verifying whether `B::C1` aliases `B::C2` after conflicting flags on MIPS. The file is about alias generation only; the risk is command-line flag order or alias bookkeeping producing the wrong constructor symbol set.
