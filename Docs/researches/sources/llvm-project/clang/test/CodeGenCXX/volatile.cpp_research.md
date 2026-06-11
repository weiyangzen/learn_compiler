# Research: sources/llvm-project/clang/test/CodeGenCXX/volatile.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/volatile.cpp`
This smaller volatile test focuses on avoiding bogus lvalue-to-rvalue conversion on volatile reference results and on the C++98 vs C++11 rule change for plain volatile glvalue expressions. `test0::A::operator=` and `test1::test()`/`PR40642::S<T>::foo()` are the key symbols. Integration role is semantic correctness for volatile references and array indexing through volatile-qualified pointers.
