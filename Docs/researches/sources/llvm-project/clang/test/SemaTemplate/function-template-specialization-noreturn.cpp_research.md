# Research: sources/llvm-project/clang/test/SemaTemplate/function-template-specialization-noreturn.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/function-template-specialization-noreturn.cpp`
Purpose: verifies that explicit specializations inherit/are checked against `[[noreturn]]` / GNU `noreturn` expectations and get return warnings when violated. Key symbols are `f3<1>` and `PR21942::A<0>::foo`; integration is attribute propagation to specializations, with risk in analysis-based warning enablement.
