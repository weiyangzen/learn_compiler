# Research: sources/llvm-project/clang/test/CodeGen/ms-inline-asm.cpp

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/ms-inline-asm.cpp`
Purpose: C++-specific MS asm suite. It exercises static member lookup (`Foo::ptr`), `offset`, `LENGTH/TYPE/SIZE` on class members, method-local `this`, template function calls, local labels, and type aliases in field designators. Integration role is C++ name lookup and mangled-symbol operand emission in asm; risk is mismatch between normal semantic lookup and asm-specific parsing.
