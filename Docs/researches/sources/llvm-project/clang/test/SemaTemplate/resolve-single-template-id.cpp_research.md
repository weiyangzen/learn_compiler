# Research: sources/llvm-project/clang/test/SemaTemplate/resolve-single-template-id.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/resolve-single-template-id.cpp`
Extensive overload-resolution test for single template-ids used in various value contexts. It probes unresolved overloaded function template names in plain expressions, `typeid`, `sizeof`, unary/binary operators, pointer initialization, NTTPs, member access (`x.f<int>`), and equality of overloaded function references; `GCC_PR67898` adds NTTP equality on overloaded functions. Integration role is semantic classification of template-id expressions and overload-set resolution; risk is high because many warnings/errors are context-specific.
