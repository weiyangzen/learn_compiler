# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx0x-delegating-ctors.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx0x-delegating-ctors.cpp`
Delegating-ctor EH regression: delegated subconstruction, destructor cleanup when the delegating body throws, avoiding spurious terminate in non-throwing delegation, zero-init via private delegating ctor, and virtual-base delegation paths. Key symbols are `delegator`, `PR12890::X`, and `PR14588::Foo`; the risk is duplicated or skipped cleanup around delegation boundaries.
