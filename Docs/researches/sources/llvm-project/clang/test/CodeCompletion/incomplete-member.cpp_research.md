# Research: sources/llvm-project/clang/test/CodeCompletion/incomplete-member.cpp

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/incomplete-member.cpp`
Negative test for member completion on a pointer to an incomplete type. Completion after `f->` should yield nothing and not crash, which documents strictness around incomplete record members.
