# Research: sources/llvm-project/clang/test/SemaCXX/attr-no-specializations.cpp

Source group: `group-006063-8554e8880875`
Grouped report: `Docs/researches/groups/group-006063-8554e8880875_research.md`

## `sources/llvm-project/clang/test/SemaCXX/attr-no-specializations.cpp`
Purpose: validate `[[clang::no_specializations]]` on class, variable, and function templates, including optional custom error text and rejection on aliases/non-templates. Integration role is template-specialization gating in Sema; risk centers on explicit and partial specializations still being formed after the attribute is seen.
