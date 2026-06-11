# Research: sources/llvm-project/clang/test/Analysis/null-deref-path-notes.cpp

Source group: `group-005043-00b9b1edf079`
Grouped report: `Docs/researches/groups/group-005043-00b9b1edf079_research.md`

## `sources/llvm-project/clang/test/Analysis/null-deref-path-notes.cpp`
Purpose: C++ path-note regression for nulls propagated through constructor-initialized fields and branch visitors. Important symbols are nested class `B::d`, recursive call `f(h, b)`, plus global/thread-local booleans gating a final `*p = 4`; integration role is diagnostic provenance across recursion, fields, and static/thread-local branches. Risk/study note: `GH124975` is specifically about not crashing in bug-report visitors.
