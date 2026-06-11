# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-explicitly-after-fatal.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-explicitly-after-fatal.cpp`
Purpose: ensures explicit instantiation declarations/definitions do not trigger crashes or extra work after a fatal parse/type error. Key symbols are `Bar<int>` and the initial `unknown_type` declaration; integration is fatal-error handling.
