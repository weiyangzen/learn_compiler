# Research: sources/llvm-project/clang/test/SemaTemplate/dependent-typos-recovery.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/dependent-typos-recovery.cpp`
Purpose: ensures typo correction on a base object (`bilder` vs `builder`) does not cascade into bogus “missing `template`” errors, and checks dependent template argument deduction in `PR48339`. Key symbols are `B::f`, `builder`, `S::g`, and `S::f`; integration is diagnostic quality, with risk in typo recovery poisoning later template parsing.
