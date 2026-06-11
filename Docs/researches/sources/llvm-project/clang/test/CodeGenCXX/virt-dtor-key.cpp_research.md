# Research: sources/llvm-project/clang/test/CodeGenCXX/virt-dtor-key.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/virt-dtor-key.cpp`
This file checks whether RTTI for a class with an out-of-line virtual destructor is emitted as strong `constant` or `linkonce_odr`, depending on GNU/Linux versus MinGW/Cygwin triples. `foo::~foo()` is the key function driving emission policy. Risk is platform-specific key-function handling drift.
