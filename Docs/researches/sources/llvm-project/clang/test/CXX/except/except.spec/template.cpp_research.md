# Research: sources/llvm-project/clang/test/CXX/except/except.spec/template.cpp

Source group: `group-005096-fd7471c722b4`
Grouped report: `Docs/researches/groups/group-005096-fd7471c722b4_research.md`

## `sources/llvm-project/clang/test/CXX/except/except.spec/template.cpp`
- Tiny instantiation test using pointer compatibility to force evaluation of template exception specs. `f1<N>` uses old dynamic syntax, `f2<N>` uses dependent `noexcept(N > 1)`.
- `t1`–`t4` are the observable checks. Integration is simple but useful: exception-spec instantiation can be tested without ever calling the template.
