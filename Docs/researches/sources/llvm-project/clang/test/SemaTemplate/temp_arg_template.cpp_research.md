# Research: sources/llvm-project/clang/test/SemaTemplate/temp_arg_template.cpp

Source group: `group-006095-e9ada5562426`
Grouped report: `Docs/researches/groups/group-006095-e9ada5562426_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/temp_arg_template.cpp`
Template-template argument validation across type/non-type parameter mismatches, digraph parsing hazards, variadic TT parameters, dependent non-type parameter types, and C++17 `template<auto>` interactions. Symbols include primary templates `A/B/C`, candidate templates `X/Y/Ylong/Yref/Z/TooMany`, operator template `N::operator<<`, `template_tuple`, and `CheckDependentNonTypeParamTypes`. Integration role is TT-parameter matching and diagnostics; risks are parser ambiguity (`<::`) and dependent NTTP narrowing behavior.
