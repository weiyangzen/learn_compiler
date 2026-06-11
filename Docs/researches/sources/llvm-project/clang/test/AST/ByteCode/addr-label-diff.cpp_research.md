# Research: sources/llvm-project/clang/test/AST/ByteCode/addr-label-diff.cpp

Source group: `group-005010-3feb20662402`
Grouped report: `Docs/researches/groups/group-005010-3feb20662402_research.md`

## `sources/llvm-project/clang/test/AST/ByteCode/addr-label-diff.cpp`
- Purpose: C++ counterpart checking when address-label differences must remain zero/unfolded versus when they can fold.
- Important symbols/config: IR checks for `UnfoldableAddrLabelDiff`, `UnfoldableAddrLabelDiff2`, `FoldableAddrLabelDiff`; extra `foo1` pointer-expression case.
- Dependencies/integration: same constant-evaluation/codegen path, but with C++ types and width constraints.
- Risks/study notes: width/truncation drives foldability here (`__int128_t` and `short` stay zero).
