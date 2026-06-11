# Research: sources/llvm-project/clang/test/CodeGen/RISCV/riscv-vector-callingconv.cpp

Source group: `group-005179-75f2a54e8a08`
Grouped report: `Docs/researches/groups/group-005179-75f2a54e8a08_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/riscv-vector-callingconv.cpp`
- Purpose: C++ diagnostics for the same vector/VLS calling-convention attributes, with extra class/lambda placement cases.
- Important symbols/config: tests attributes on variables, member functions, lambdas with `auto`, invalid arguments, and redeclaration mismatches.
- Dependencies: C++ mode with `+v`; `-verify` only.
- Integration role: ensures attribute applicability rules extend correctly to C++ constructs beyond plain free functions.
- Risks: relies on attribute spellings in diagnostics and on how lambdas are typed during parsing.
- Study notes: member function declarations are accepted; lambda variable declarations with these attributes warn because the attribute applies to the variable type, not the lambda call operator.
