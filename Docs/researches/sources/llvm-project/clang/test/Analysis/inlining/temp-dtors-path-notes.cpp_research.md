# Research: sources/llvm-project/clang/test/Analysis/inlining/temp-dtors-path-notes.cpp

Source group: `group-005041-5a5a3e3c43a4`
Grouped report: `Docs/researches/groups/group-005041-5a5a3e3c43a4_research.md`

## `sources/llvm-project/clang/test/Analysis/inlining/temp-dtors-path-notes.cpp`
Purpose: checks path notes and bug reporting when temporary destructors are represented in the CFG and inlined. Important symbols are three namespaces covering immediate temporaries, lifetime-extended temporaries, and post-destructor effects on globals, all centered on class `C` destructors dividing by zero or mutating `glob`. Dependencies are `cfg-temporary-dtors=true` and `c++-temp-dtor-inlining=true`. Study note: destructor timing is the whole point; these tests pin down whether the analyzer attaches the final bug to the destructor call site users actually wrote.
