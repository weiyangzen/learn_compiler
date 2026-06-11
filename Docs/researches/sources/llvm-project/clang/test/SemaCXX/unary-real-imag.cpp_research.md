# Research: sources/llvm-project/clang/test/SemaCXX/unary-real-imag.cpp

Source group: `group-006080-1283b40a7db3`
Grouped report: `Docs/researches/groups/group-006080-1283b40a7db3_research.md`

## `sources/llvm-project/clang/test/SemaCXX/unary-real-imag.cpp`
- Purpose: minimal negative test for GNU unary `__real__` / `__imag__` on invalid C++ class operands.
- Important symbols/config: `struct A {}; int i = __real__ A(); int j = __imag__ A();`
- Dependencies/integration: hits expression semantic checking for GNU extensions in C++ mode.
- Risks/study notes: tiny but useful as a guard against accidental acceptance of class prvalues for scalar-only GNU operators.
