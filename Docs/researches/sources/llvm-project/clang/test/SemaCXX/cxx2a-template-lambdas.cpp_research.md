# Research: sources/llvm-project/clang/test/SemaCXX/cxx2a-template-lambdas.cpp

Source group: `group-006069-2f5f4099b636`
Grouped report: `Docs/researches/groups/group-006069-2f5f4099b636_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx2a-template-lambdas.cpp`
Purpose: exercises C++20 explicit template parameter lists on lambdas, including older-mode extension behavior. Important symbols are generic and NTTP lambda templates, shadowing checks, default template arguments using locals/globals, requires/noexcept on lambda templates, and GH regressions about lambdas as default template args. Integration role is parser/template instantiation coverage; risk is capture handling for template parameter defaults and extension-mode diagnostics.
