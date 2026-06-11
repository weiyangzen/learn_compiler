# Research: sources/llvm-project/clang/test/AST/ByteCode/memberpointers.cpp

Source group: `group-005013-09aa7614c4ef`
Grouped report: `Docs/researches/groups/group-005013-09aa7614c4ef_research.md`

## `sources/llvm-project/clang/test/AST/ByteCode/memberpointers.cpp`
- Purpose: stress-tests constant evaluation of data-member pointers and member-function pointers across inheritance, virtual functions, deep base adjustments, equality, nullability, template NTTP use, and erroneous casts. The `RUN` matrix spans C++14 and C++23 for both interpreters.
- Important symbols are `A`, `B`, `S`, recursive `T<n>` hierarchies, `deepm/deepn/deepk`, and later focused regressions such as `MemPtrTemporary`, `IndirectFields`, `CallExprTypeMismatch`, `Equality`, and `Errors`. Integration role is ABI-sensitive pointer-to-member evaluation coverage; key risks are unspecified comparison of virtual member pointers, dynamic-type checks on casts, and subtle base-offset adjustments that are easy to regress in the interpreter.
