# Research: sources/llvm-project/clang/test/AST/ByteCode/libcxx/make_unique.cpp

Source group: `group-005012-7bdeffaf028c`
Grouped report: `Docs/researches/groups/group-005012-7bdeffaf028c_research.md`

## `sources/llvm-project/clang/test/AST/ByteCode/libcxx/make_unique.cpp`
Regression for heap-allocated incomplete-array value initialization in a libc++-style `make_unique`. Minimal `unique_ptr<T[]>` plus `make_unique` allocate `new int[__n]()` and then `p1[0]`; the file guards correct handling of implicit value-init for dynamic arrays and proper array-element access in constexpr.
