# Research: sources/llvm-project/clang/test/SemaCXX/dllimport-constexpr.cpp

Source group: `group-006071-97f307cbe60b`
Grouped report: `Docs/researches/groups/group-006071-97f307cbe60b_research.md`

## `sources/llvm-project/clang/test/SemaCXX/dllimport-constexpr.cpp`
Purpose: tests that imported symbols can be used as NTTPs and member pointers, but not for `constexpr` initialization because their addresses are not constant expressions. Symbols are `imported_func`, `imported_int`, `Foo::imported_method`, templates `Template*`, and `StaticConstexpr`. Integration role: guards the distinction between template-argument acceptability and constant-expression rules for `dllimport`; risk is misclassifying imported addresses as constexpr-capable.
