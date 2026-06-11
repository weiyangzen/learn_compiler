# Research: sources/llvm-project/clang/test/CodeGenCXX/crash.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/crash.cpp`
Pure “do not crash” regression file for union value-init and a lambda inside a template helper. Key functions are `f` and `PR17476::finalizeDefaultAtomValues`; there is little semantic contract beyond successful parsing/codegen of previously crashing shapes.
