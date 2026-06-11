# Research: sources/llvm-project/clang/test/Analysis/inlining/eager-reclamation-path-notes.cpp

Source group: `group-005041-5a5a3e3c43a4`
Grouped report: `Docs/researches/groups/group-005041-5a5a3e3c43a4_research.md`

## `sources/llvm-project/clang/test/Analysis/inlining/eager-reclamation-path-notes.cpp`
Purpose: C++ variant of the reclamation/path-note problem, focused on member-call base expressions after reclamation. Important symbols are `IntWrapper`, `getNullWrapper`, and `memberCallBaseDisappears`, where a null-return path is established, then extra nodes are consumed before `ptr->getValue()`. Dependencies mirror the C test, with `suppress-null-return-paths=false`. Study note: negative-style regression; even if the exact reclaimed node changes, diagnostics should still reconstruct the null-base story.
