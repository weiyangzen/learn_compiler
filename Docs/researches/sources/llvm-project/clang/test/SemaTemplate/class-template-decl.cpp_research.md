# Research: sources/llvm-project/clang/test/SemaTemplate/class-template-decl.cpp

Source group: `group-006092-20ff56c6bfdc`
Grouped report: `Docs/researches/groups/group-006092-20ff56c6bfdc_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/class-template-decl.cpp`
Large declaration-syntax/regression file for class templates, linkage, redeclarations, scope rules, and out-of-line definitions. It covers invalid `extern "C"` templates, parameter-kind mismatches, namespace/class-scope restrictions, symbol-kind conflicts, friend/template redeclarations, abstract dependent classes, and qualified out-of-line member definitions. Integration role is front-end declaration checking; study note: many cases are intentionally “surprising but current” behavior, such as an explicit instantiation inside `extern "C"` being accepted.
