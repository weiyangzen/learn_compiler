# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-call.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-call.cpp`
Purpose: exercises unqualified call lookup and ADL timing in templates, distinguishing definitions visible at template definition time from later declarations. Key symbols are `N2::call_f0`, `N3::call_f0`, `N4::call_f0`, and global/namespace `f0`; integration is classic two-phase lookup and ADL behavior, with risk in incorrectly accepting late declarations.
