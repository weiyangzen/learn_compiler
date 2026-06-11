# Research: sources/llvm-project/clang/test/CodeGen/ms_mangler_templatearg_opte.cpp

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/ms_mangler_templatearg_opte.cpp`
Purpose: tests MSVC mangling of C++20 non-type template arguments that are aggregate objects containing pointer expressions. `tfn<A{ints + ...}>` and `tfn<A{&one_int + 1}>` must produce stable mangled names. Integration role is ABI mangler support for modern NTTPs; risk is mangled-name incompatibility.
