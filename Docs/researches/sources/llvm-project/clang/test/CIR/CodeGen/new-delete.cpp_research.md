# Research: sources/llvm-project/clang/test/CIR/CodeGen/new-delete.cpp

Source group: `group-005059-cbbde0b53228`
Grouped report: `Docs/researches/groups/group-005059-cbbde0b53228_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/new-delete.cpp`
- Purpose: general coverage for scalar `new` with constructors that may throw, including global versus class-specific allocation functions and conditional new/delete cleanup.
- Important symbols/configuration: functions `a`, `b`, `c`, plus conditional cases for `C` and `D`; CIR distinguishes builtin global `_Znwm`/`_ZdlPv` from class-specific `B::operator new/delete`, and tracks saved ptr/size/tag for conditional-expression EH cleanup.
- Dependencies/integration: core C++ allocation ABI and EH lowering; includes placement delete, sized delete, and array delete selection in conditional branches.
- Risks/study notes: this is a dense regression file. The important seam is choosing the correct delete function and arguments on exceptional construction paths, especially when the `new` appears inside a ternary.
