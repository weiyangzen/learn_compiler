# Research: sources/llvm-project/clang/test/CodeGenSYCL/address-space-deduction.cpp

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/CodeGenSYCL/address-space-deduction.cpp`
- Purpose: Tests default SYCL address-space deduction for local variables, arrays, strings, conditional expressions, and pointer arithmetic.
- Important symbols/config: `test()` with stack variables cast into AS4, array decay, string literals from AS1 cast to AS4, phi/select results on pointers.
- Dependencies/integration/risk: Focuses on expression-level AS inference rather than overloads. Study note: compare how literals, array decay, and conditional operators all converge on AS4 generic pointers.
