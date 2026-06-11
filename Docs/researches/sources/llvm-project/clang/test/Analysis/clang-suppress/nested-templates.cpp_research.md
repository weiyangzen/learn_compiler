# Research: sources/llvm-project/clang/test/Analysis/clang-suppress/nested-templates.cpp

Source group: `group-005038-4366cf538ddb`
Grouped report: `Docs/researches/groups/group-005038-4366cf538ddb_research.md`

## `sources/llvm-project/clang/test/Analysis/clang-suppress/nested-templates.cpp`
Large matrix for suppression propagation through nested template classes and nested methods. Important families are `TwoLevel_*`, `ThreeLevel_*`, mixed template/non-template nesting, multi-instantiation, and regression `gh_182659`; inline members inherit suppression from their lexical template class, but out-of-line definitions do not. Risk: instantiation-chain walking must not over-suppress unrelated warnings, which is exactly what the final regression guards.
