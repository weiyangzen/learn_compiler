# Research: sources/llvm-project/clang/test/CodeGenCXX/address-of-fntemplate.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/address-of-fntemplate.cpp`
- Purpose: Tests template function address resolution and emission when taking addresses of overloaded function templates.
- Key points: `test()` distinguishes `void (*p)(int) = &f;` from `void (*p2)() = f<int>;`, forcing emission of both `_Z1fIiEvT_` and `_Z1fIiEvv`; `PR6973` checks taking `&g<int>` through member call `xf.f(&g<int>)`. Study note: the file is about overload/template selection and mangling, not runtime behavior.
