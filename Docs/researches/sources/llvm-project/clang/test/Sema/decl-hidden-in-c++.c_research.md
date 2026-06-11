# Research: sources/llvm-project/clang/test/Sema/decl-hidden-in-c++.c

Source group: `group-006052-0bfafcec37e7`
Grouped report: `Docs/researches/groups/group-006052-0bfafcec37e7_research.md`

## `sources/llvm-project/clang/test/Sema/decl-hidden-in-c++.c`
Purpose: C/C++ compatibility test warning that types declared inside structs/unions are not visible at file scope in C++. It also checks actual C++ mode errors from using those hidden declarations.
Important symbols/config: nested types `A::B`, `A::E`, `C::D::F`, plus global uses `struct B b;`, `enum E e;`, `struct F f;`, and local/field uses in `other_func` and `struct X`. Integration role: enforces `-Wc++-hidden-decl` / `-Wc++-compat` diagnostics while confirming C still accepts the code. Risks/study notes: the test compares C warning-only behavior against C++ hard errors, so language mode is the essential axis.
