# Research: sources/llvm-project/clang/test/SemaCXX/matrix-types-pseudo-destructor.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/matrix-types-pseudo-destructor.cpp`
- `Purpose / integration`: Ensures matrix types behave like scalar-ish object types for pseudo-destructor syntax.
- `Key points`: Generic `f` and `f1` call `T().~T()`, `f->~T()`, and `(*f).~T()` for several matrix aliases; expected no diagnostics. Study note: this is a semantic corner case confirming matrix types integrate with core expression rules.
