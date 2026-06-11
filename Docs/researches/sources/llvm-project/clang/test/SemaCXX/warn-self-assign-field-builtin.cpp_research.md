# Research: sources/llvm-project/clang/test/SemaCXX/warn-self-assign-field-builtin.cpp

Source group: `group-006082-5406baa9b008`
Grouped report: `Docs/researches/groups/group-006082-5406baa9b008_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-self-assign-field-builtin.cpp`
Purpose: field-focused builtin variant under `-Wself-assign-field`. It checks direct and `this->` forms, compound ops, template instantiation, unevaluated contexts, and volatile exclusions; integration is member-expression identity tracking rather than plain variable tracking.
