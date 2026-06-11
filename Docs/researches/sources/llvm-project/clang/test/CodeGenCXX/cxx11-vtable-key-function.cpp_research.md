# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx11-vtable-key-function.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx11-vtable-key-function.cpp`
Verifies vtable emission when the key function is an out-of-line defaulted destructor, a normal virtual method, or when the destructor is deleted and another virtual becomes key. Namespaces `Test1`, `Test2`, and `Test3` are the matrix; the risk is wrong vtable ownership under C++11 defaulted/deleted function rules.
