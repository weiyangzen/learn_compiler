# Research: sources/llvm-project/clang/test/CodeGen/ms-declspecs.cpp

Source group: `group-005771-3f8422d39942`
Grouped report: `Docs/researches/groups/group-005771-3f8422d39942_research.md`

## `sources/llvm-project/clang/test/CodeGen/ms-declspecs.cpp`
Purpose: C++ variant of `selectany` tests under different language linkages. `x1`-`x5` confirm that plain, `extern "C"`, and `extern "C++"` declarations still become weak ODR definitions with the expected mangled or unmangled names. Risk is mangling/linkage drift for MS compatibility.
