# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx11-special-members.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx11-special-members.cpp`
Ensures defaulted move ctor/assignment of `B` use `A`’s copy operations instead of `memcpy`, and that trivial default ctors are not spuriously expected from explicit instantiation contexts. Key symbols are `A`, `B`, `C<0>`, `D`, and `f1/f2/f3`; the risk is treating non-movable subobjects as trivially movable.
