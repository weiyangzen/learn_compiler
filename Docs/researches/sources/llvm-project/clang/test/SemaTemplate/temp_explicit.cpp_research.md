# Research: sources/llvm-project/clang/test/SemaTemplate/temp_explicit.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/temp_explicit.cpp`
Purpose: verifies explicit instantiation syntax, duplicate detection, namespace-placement rules, and that instantiations force member/template definitions. Key coverage areas are `X0`..`X9`, member-class instantiations in `N2`, and invalid explicit specialization syntax. Risks/study: interaction with prior declarations/specializations, when explicit instantiation has “no effect”, and pre-C++11 warning-vs-error differences.
