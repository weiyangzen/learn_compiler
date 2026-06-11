# Research: sources/llvm-project/clang/test/CodeGenCXX/copy-in-cplus-object.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/copy-in-cplus-object.cpp`
Checks block capture/copy of a C++ object with a copy constructor that itself has defaulted parameters and a temporary `S`. Key symbols are `TestObject`, `S`, block `V`, and `testRoutine`; the risk is block helper generation missing C++ lifetime semantics.
