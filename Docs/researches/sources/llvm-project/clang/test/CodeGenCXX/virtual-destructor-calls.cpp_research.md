# Research: sources/llvm-project/clang/test/CodeGenCXX/virtual-destructor-calls.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/virtual-destructor-calls.cpp`
This test checks destructor aliasing and call chains for classes `A`, `B`, and `C`, including member destruction and qualified base-destructor calls in a template (`PR12798`). `B`’s complete dtor aliases its base dtor, deleting dtors call `operator delete`, and `p->A::~A()` must not dispatch virtually. Risk is conflating qualified destructor calls with virtual destruction.
